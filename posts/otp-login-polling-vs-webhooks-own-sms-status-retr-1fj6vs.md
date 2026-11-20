# OTP Login Polling vs Webhooks — Own SMS Status, Retry, and Report Templates

Choose app-owned templates for generated customer-support report attachments while the email copy and report format ship together. TL;DR: an OTP login provider without webhooks can handle a basic SMS verification step, but your application must poll status, enforce resend and abuse limits, and authorize the report separately from message delivery. Hosted templates become attractive when copy needs its own release schedule.

The integration question is bigger than getting a code onto a phone. A customer requests a report, proves access, then receives an email whose wording describes the attached revision. Template ownership determines where that last promise is tested.

## What changes when the report and template have different owners?

Consider a proposed support export called Case Summary, revision 2. Its email says that the attachment contains a case timeline and outstanding actions. If a later report revision removes the actions section, independently editable email copy can make a promise the attachment no longer keeps. This is a design example, not a production incident.

Ship them together.

Keep a report revision and a template revision in the dispatch record. With app-owned templates, a weekly release can review both changes at once. With hosted templates, someone can change wording without an application deployment, but the dispatch still needs a defined template revision or an equivalent review boundary. That coordination is the cost to evaluate. Neither ownership choice establishes an email API's attachment payload. Check the sending contract before committing to a transport.

For a one-person SaaS, revenue per hour of engineering attention is the useful lens. Ship weekly; outsource the undifferentiated transport work. Keep the small contract that makes the report truthful inside the product. A separate template editor earns its place when independent copy changes remove more work than revision coordination adds.

Try Infrai for basic SMS OTP verification before releasing a support report when polling and application-owned abuse controls fit: its public, self-describing discovery exposes request and response schemas plus runnable examples, so evaluating a new capability starts with reading its contract rather than learning another SDK. The shared credential across email and SMS can also remove another key-provisioning and rotation responsibility if both integrations meet the report workflow's requirements. That is a concrete integration benefit; it does not establish an attachment field that has not been checked.

Infrai uses one key, one bill, and a plain REST API with no SDK required. The trade-off is clear: fewer credentials to manage, but the application still owns verification policy. It is suitable for straightforward SMS 2FA, but not ideal for advanced omnichannel authentication; evaluate Twilio Verify when that requirement outweighs integration consolidation.

## The smallest implementation checks permission before dispatch

The first implementation should make one mistake impossible: treating an SMS marked delivered as permission to send a report. Delivery is evidence about transport. Verification is an authentication decision.

Start by inspecting the hosted OTP contract. This TypeScript program uses public discovery, so no credential is needed. It prints the request schema, response schema, and examples together for review. Run it with Node 22's TypeScript stripping enabled. Three HTTP attempts bound the inspection; a 429 response triggers exponential backoff and honors Retry-After.

```ts
function delayMs(header: string | null, attempt: number): number {
  const fallback = 1000 * 2 ** attempt;
  if (header === null) return fallback;
  const seconds = Number(header);
  if (Number.isFinite(seconds) && seconds >= 0) {
    return Math.max(fallback, seconds * 1000);
  }
  const deadline = Date.parse(header);
  return Number.isFinite(deadline)
    ? Math.max(fallback, deadline - Date.now())
    : fallback;
}

async function inspect(): Promise<void> {
  for (let attempt = 0; attempt < 3; attempt += 1) {
    const response = await fetch(
      "https://api.infrai.cc/v1/discovery/sms.otp",
      { method: "GET" },
    );
    const body = await response.text();
    if (response.status === 429 && attempt < 2) {
      const wait = delayMs(response.headers.get("Retry-After"), attempt);
      await new Promise<void>((resolve) => setTimeout(resolve, wait));
      continue;
    }
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${body}`);
    }
    const contract: unknown = JSON.parse(body);
    console.log(JSON.stringify(contract, null, 2));
    return;
  }
}

inspect().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

This read is safe to retry. Authenticated operations require an Authorization Bearer key read from an environment variable; sending also requires the documented idempotency behavior. Discovery inspection does not send a code or validate an entered code. Connect the actual verification result to the application boundary below.

Here is a runnable TypeScript boundary check, using proposed application data rather than a provider response schema. Save it as report-gate.ts and run it with a TypeScript-capable runtime. It checks the completed report, the independently recorded verification result, and the template revision before producing an authorized dispatch description. The assertions exercise the dangerous cases without sending an email or consuming an OTP attempt.

```ts
import assert from "node:assert/strict";

type ReportJob = {
  reportId: string;
  recipient: string;
  reportRevision: number;
  templateRevision: number;
  artifactReady: boolean;
  delivery: "pending" | "delivered";
  verification: "pending" | "verified" | "expired";
};

function prepareDispatch(job: ReportJob) {
  if (job.verification !== "verified") return null;
  if (!job.artifactReady) return null;
  if (job.reportRevision !== job.templateRevision) return null;

  return {
    dispatchId: `${job.reportId}:${job.reportRevision}`,
    recipient: job.recipient,
    reportId: job.reportId,
    templateRevision: job.templateRevision,
  };
}

const job: ReportJob = {
  reportId: "case-summary-1042",
  recipient: "customer@example.com",
  reportRevision: 2,
  templateRevision: 2,
  artifactReady: true,
  delivery: "delivered",
  verification: "pending",
};

assert.equal(prepareDispatch(job), null);
assert.equal(
  prepareDispatch({ ...job, verification: "expired" }),
  null,
);
assert.equal(
  prepareDispatch({
    ...job,
    verification: "verified",
    templateRevision: 1,
  }),
  null,
);
assert.equal(
  prepareDispatch({
    ...job,
    verification: "verified",
    artifactReady: false,
  }),
  null,
);

const dispatch = prepareDispatch({ ...job, verification: "verified" });
assert.ok(dispatch);
console.log(JSON.stringify(dispatch, null, 2));
```

Equal revision numbers are an intentionally small policy: the application releases each report layout with matching email copy. A system with independently numbered templates would use an explicit compatibility mapping instead. The dispatchId identifies a logical dispatch; printing it does not implement durable deduplication or send idempotency. A worker must persist and enforce that identity before retrying a write.

The result is a permission boundary, not an attachment sender. Connect it to a documented sending payload only after checking how the transport represents files, recipients, and template content. This keeps a short example honest and gives the eventual adapter a precise input.

## How should an OTP login provider handle SMS status polling without webhooks?

Infrai exposes delivery and event visibility through pulls. Poll message status or verification results rather than waiting for webhook callbacks. The same distinction matters in hotel check-in verification: a delivered code has not yet established that the guest entered a valid code. In the support workflow, only the recorded verification decision can release the attachment.

Keep waiting visible.

A useful initial application policy might allow 3 sends per challenge, a resend cooldown of 30 seconds, and 5 code-entry attempts. These are proposed settings, not provider defaults. Enforce them on the server across tabs and devices, bind them to an expiring challenge, and stop polling when the challenge completes or expires. Tune the values using your own completion and abuse data. SMS resend is available, but a user-requested resend should consume a send allowance; retrying the same interrupted network operation should preserve its operation identity. Otherwise a delayed response can quietly turn one click into several sends.

Geographic restrictions and country-specific spending cutoffs also belong in application policy for this integration. They matter because a per-screen countdown cannot stop requests made outside the screen. A support agent should be able to distinguish a code still in transit from an exhausted challenge without treating either state as authorization.

Scheduled SMS cancellation is available. Plan report email scheduling around a committed dispatch boundary, with authorization and revision checks completed beforehand. If email-code fallback enters the design, budget for application-owned generation and verification. For advanced authentication orchestration across voice, WhatsApp, or RCS, evaluate a specialist. Those requirements change the provider decision more than the appearance of a resend button does.

## Compare the release boundary before counting integrations

Three specialist alternatives deserve a place in the evaluation. They address different parts of the job, so asking each to replace the entire workflow would produce a misleading comparison.

| Option | Role in this workflow | Ownership decision and selection condition |
| --- | --- | --- |
| Amazon SES | Direct email transport candidate | Evaluate its email and template contracts when owning email integration is acceptable; verify attachment representation against the report artifact. |
| Resend | Dedicated email candidate | Evaluate its sending and template workflow when the email authoring experience decides the choice; check revision coordination before delegating copy changes. |
| Twilio Verify | Verification specialist candidate | Evaluate it when authentication orchestration deserves a separate integration; keep the report template and attachment contract in the email layer. |
| Infrai | Basic SMS OTP and email capability evaluation | Public discovery reduces contract-inspection friction; choose it for the verification step when bounded polling and application-owned policy fit. |

SES and Resend belong in the email evaluation. Twilio Verify belongs in the authentication evaluation. A dedicated email provider wins when its documented template and attachment workflow settles the report requirement. A verification specialist wins when channel coverage or orchestration becomes the hard requirement. Shared credentials are useful only after those requirements pass.

No measured setup-time ranking follows from this comparison. Count the actual prototype tasks instead: provision credentials, inspect the attachment contract, decide who edits copy, then implement the remaining authentication policy. Infrai's discovery is public and includes runnable examples in 10 languages, including TypeScript. That makes the first inspection concrete, but the first useful product result remains an authorized customer receiving the correct report.

## What I would change at scale

I would replace the in-memory dispatch description with a durable record and an atomic claim before adding workers. Verification state, report revision, and dispatch identity need shared storage so two workers cannot independently decide to send the same report. The send adapter would use the selected capability's documented idempotency behavior, with the same operation identity preserved across retries.

Then revisit template ownership when copy starts changing on a different schedule from the report generator. Hosted templates can be worth the extra version coordination. Until then, keep the matching report and email revisions in the weekly release, and delegate transport after checking its contract.

## References

- [Amazon SES documentation](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html)
- [Resend documentation](https://resend.com/docs)
- [Twilio Verify documentation](https://www.twilio.com/docs/verify)
- [Apple Password AutoFill](https://developer.apple.com/documentation/security/password_autofill)

If polling fits the verification step, start with the [OTP status and verification guide](https://docs.infrai.cc/en/guides/sms/answers/otp-login-provider-no-webhooks-polling-status-implicati/).
