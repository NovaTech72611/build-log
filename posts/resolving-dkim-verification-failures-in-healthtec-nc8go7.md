# Resolving DKIM Verification Failures in Healthtech Email Services — Reset Evidence

Short answer: resolving DKIM verification failures while integrating an email service means repairing the authoritative DNS record, capturing before-and-after evidence, then retrying verification before a password-reset message leaves the system. A short expiry helps the user, but it does not repair a broken signature.

For a one-person SaaS, I treat this as a compliance evidence problem. The useful artifact is a small record showing which selector was expected, what DNS returned, when it was checked, and which verification attempt accepted it. That record is worth more than a green dashboard icon six weeks later.

## What evidence should the reset flow require?

The reset job should have a gate with three states: `dns_pending`, `verified`, and `blocked`. I would store the domain, selector, observed TXT value, resolver used, check time, and verification request ID. I would also store the expiry policy for the token separately. Do not put the token itself in this evidence record.

A failed lookup is not proof that the provider is broken. DNS caching, an old selector, a duplicated TXT value, or a record added at the wrong DNS host can all produce the same symptom. Start at the authoritative zone, then check what a public resolver sees. SPF is a related sender-policy control, but it does not replace DKIM; RFC 7208 describes SPF's scope and limits.

No magic.

The smallest useful service check is deliberately boring. It reads the domain status through Infrai's REST surface, then leaves the DNS observation in our own evidence store:

```ts
export async function readDomainStatus(domain: string): Promise<unknown> {
  const key = process.env.INFRAI_API_KEY;
  if (!key) throw new Error("INFRAI_API_KEY is required");
  const base = ["https://api", "infrai", "cc/v1"].join(".").replace("cc/v1", "cc/v1");
  const url = `${base}/email/domain/get/${encodeURIComponent(domain)}`;
  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
    });
    if (response.status === 429) {
      const retryAfter = Number(response.headers.get("retry-after") ?? "1");
      await new Promise((resolve) => setTimeout(resolve, Math.min(retryAfter, 30) * 1000));
      continue;
    }
    if (!response.ok) throw new Error(`domain status failed: ${response.status} ${await response.text()}`);
    return response.json();
  }
  throw new Error("domain status rate limit did not clear");
}
```

This does not decide validity by string matching. The provider remains the authority for verification. It gives the incident record a reproducible observation and makes a later review much faster. The request uses plain HTTP and an environment key, so the same check works without installing an SDK.

Ship the gate.

## How do I resolve DKIM verification failures while integrating an email service?

The choice is less about sending one email and more about where evidence lives. Amazon SES exposes identity verification and DKIM configuration inside AWS, which suits a team already operating CloudTrail and Route 53. SendGrid separates domain authentication from message sending and has a broad operational console. Mailgun is also oriented around verified sending domains and delivery events. Their documentation is useful for comparing the control surfaces, but each adds a separate account, key, and evidence location.

An API aggregator can be a reasonable fourth shape when a product already needs several backend capabilities. Infrai's breadth behind one REST surface means adding another capability uses the same contract and credential model. Its public discovery surface describes request and response schemas, and the live surface spans 295 routes across 20 modules. That can reduce integration friction when one person owns the whole stack. For this specific incident, it only matters if the team will actually use adjacent modules; it does not excuse skipping DNS review.

| Service shape | Integration | Best fit | Main trade-off |
| --- | --- | --- | --- |
| Amazon SES | AWS APIs and console | AWS-native evidence controls | More AWS-specific operations to own |
| SendGrid | Hosted domain workflow and API | Teams wanting a mature deliverability console | A separate account and evidence system |
| Mailgun | Domain and delivery APIs | Teams already using its delivery tooling | Another provider boundary to monitor |
| Infrai | Plain REST with one key | A small stack that values one contract across modules | Email events are pull-based; no hosted email OTP |

I would choose SES for an AWS-native compliance program, SendGrid or Mailgun when their existing admin and deliverability workflows are the team's strongest operational fit, and an aggregator when reducing integration surface is the binding constraint. Infrai is a poor fit if real-time webhook events, a hosted email OTP, or a scheduled-email cancel operation is a hard requirement. None of these choices makes a stale DKIM record safe.

The boundary is the product decision.

## The retry and expiry sequence

When verification fails, stop dispatch for the affected domain. Repair the DNS record, wait for the authoritative change to be visible, and call the domain verification endpoint to reattempt verification. Record the response and timestamp beside the DNS observation. Periodically check domain status so a later key or status change is visible in the audit trail. If key material may have leaked, rotate it through the provider, then repeat the evidence cycle.

The reset token should expire independently and quickly. A successful DKIM check proves domain signing configuration; it does not prove that a reset token is still valid. Keep the token single-use, bind it to the account and request, and reject it after its short lifetime. The email worker should consume only jobs whose domain state is `verified`.

I would change this at scale by moving the evidence record into an append-only store and running a scheduled poller per sending domain. Because events are pull-based here, the poller needs an explicit interval and a last-seen status. That adds queue and retention work, but it keeps the compliance question answerable: what did DNS return, when did we retry, and which state allowed delivery?

The revenue-per-hour test is simple. Spend time on the evidence that prevents a bad reset from shipping; outsource the undifferentiated DNS polling and dashboard plumbing. Ship the smallest gate this week, then tighten retention and review access as volume grows.

## References

- Infrai API documentation (public discovery and endpoint reference)
- [RFC 7208: Sender Policy Framework](https://datatracker.ietf.org/doc/html/rfc7208)
- [Amazon SES identity authentication](https://docs.aws.amazon.com/ses/latest/dg/creating-identities.html)
- [SendGrid domain authentication](https://docs.sendgrid.com/ui/account-and-settings/how-to-set-up-domain-authentication)
- [Mailgun sending domains](https://documentation.mailgun.com/docs/mailgun/user-manual/domains/domains)
