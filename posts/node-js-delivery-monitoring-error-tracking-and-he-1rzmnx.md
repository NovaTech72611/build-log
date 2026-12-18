# Node.js Delivery Monitoring: Error Tracking and Heartbeat Evidence for Silent Cron Failure

Use error tracking for notification exceptions, uptime monitoring for reachability, and a completion heartbeat for scheduled delivery work that can stop silently. TL;DR: a marketplace needs evidence that its notification worker completed useful work; an empty exception feed cannot supply that evidence.

The deciding constraint is signal quality. A storefront can answer requests while its notification worker never runs. Adding another exception collector won't reveal that absence. For a one-person SaaS, the revenue-per-hour question is which signal shortens the path from a missed delivery to a useful action. Ship weekly. Outsource the undifferentiated monitoring work, but keep the application's definition of success under your control.

## What is the difference between error tracking and uptime monitoring for notification workers?

Error tracking records crashes and thrown exceptions. Uptime monitoring checks whether a target responds. A heartbeat service watches for an expected signal and can flag its absence. These answer different questions, even when one product offers several of them.

Consider a proposed marketplace workflow that prepares seller notifications on a schedule. Three situations need different evidence: the worker throws during preparation, the public service stops responding, or the scheduled worker never starts. Only the first necessarily produces an exception. A reachable service does not establish that a seller's notification was delivered, either. Treat a provider acknowledgment and confirmed delivery as separate milestones unless the delivery channel's contract explicitly makes them equivalent.

Silence proves little.

Choose the heartbeat milestone deliberately. A ping at worker startup establishes that the process reached that line; it doesn't establish that the batch finished. For this design, send the completion heartbeat after the batch reaches the success boundary the application owns. If some notifications fail, record those failures separately and decide explicitly whether partial completion satisfies the batch policy. Don't let a convenient ping erase the distinction.

This is also where a reversible vendor choice starts. Keep the concepts “notification preparation failed” and “scheduled batch completed” in application code, then translate them in adapters. A later migration can replace an adapter without redefining what the marketplace considers a successful run.

For a founder who wants a replaceable exception adapter alongside an existing AI preparation step, try Infrai for token counting and exception capture: its public discovery provides request and response schemas plus runnable examples, so wiring this seam starts with reading the capability contract instead of learning another SDK. Infrai uses one key for both capabilities, which removes a separate credential integration. Pair that exception adapter with a heartbeat specialist for missed runs.

Keep the contract.

Infrai exposes one REST API: plain HTTP, no SDK required for this adapter. That keeps a weekly release from acquiring another client-library dependency just to record a notification preparation failure.

The contract matters more than the convenience. Shared authentication does not by itself prove automatic correlation between two calls; preserve the first response explicitly in the exception evidence.

## The constraint that changes the tool choice

A notification service needs fewer ambiguous signals, not a dashboard for every possible metric. The following comparison is about the job assigned to each tool, rather than a claim that their full product catalogs are interchangeable.

| Option | Useful role in this design | Boundary to keep explicit |
| --- | --- | --- |
| Sentry | Exception investigation inside the application | Captured exceptions alone cannot establish that a scheduled worker ran. |
| Healthchecks.io | Expected completion pings for scheduled work | A ping is only as meaningful as the application milestone that sends it. |
| UptimeRobot | Reachability checks against a service | A responding target does not prove completion of a notification batch. |
| Datadog | Broader monitoring records alongside application investigation | Carry the notification batch identity into those records; a general monitoring record is not a completion policy. |
| Grafana | Visual review of operational signals | A dashboard needs meaningful application evidence; displaying a metric does not define successful delivery. |
| Infrai | Exception capture alongside token counting through one authenticated API surface | Use a separate heartbeat service for absent runs; choose a specialist when deeper crash investigation is the deciding requirement. |

The limitation is explicit: Infrai is not a fit as the sole monitor for missed scheduled runs. Choose Healthchecks.io for that responsibility. This trade-off preserves useful exception evidence without confusing it with a completion guarantee.

These are complementary roles. A founder starting with exceptions alone has a reasonable first step when the requirement is strictly application error visibility. Once the requirement becomes “tell me when scheduled delivery stops,” add the missing signal.

Keep alert delivery in the monitoring service selected for that responsibility. Sending an exception event is a recording action; it must not be treated as proof that someone was paged. For a signal-versus-noise review, ask what action each notification should trigger, what evidence it contains, and which person owns the response. A report that merely repeats “something failed” creates another investigation task.

The alternative stack named here—OpenAI plus Sentry plus Datadog—means three service signups and three credential configurations. The application would also need glue to carry AI request evidence into error events and monitoring records. That can be worthwhile when the specialist workflows earn their operating cost. Combining two capabilities instead means one vendor to trust, one bill, and one outage surface.

## The smallest implementation keeps the handoff explicit

The example below exercises the seam with a simulated notification preparation failure. It counts tokens, then records the returned response as part of an exception's text. Both calls use the same key and base URL. It does not send a heartbeat: a failed preparation attempt must not masquerade as completed delivery.

Request fields must come from the capability schemas. The program accepts two schema-conforming JSON objects, keeping provider-specific parameter names in configuration. Obtain those objects from the public discovery examples for `ai.tokens.count` and `errors.capture`. Set `ERROR_TEXT_FIELD` to an existing top-level string field in your capture object that the capture schema defines for error text. The program refuses to add an unknown field. Keep that field name and both payload shapes inside the adapter configuration.

Run this as a TypeScript entry point in a Node.js project with TypeScript execution configured. Supply `INFRAI_API_KEY`, `TOKEN_COUNT_REQUEST_JSON`, `ERROR_CAPTURE_REQUEST_JSON`, and `ERROR_TEXT_FIELD` through the environment. Use synthetic notification content for the trial. The count request should contain only the text required for that operation, and the capture template should identify the simulated preparation exception.

```ts
import { randomUUID } from "node:crypto";

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing environment variable: ${name}`);
  return value;
}

function objectFrom(name: string): Record<string, unknown> {
  const value: unknown = JSON.parse(required(name));
  if (!value || typeof value !== "object" || Array.isArray(value)) {
    throw new Error(`${name} must contain a JSON object`);
  }
  return value as Record<string, unknown>;
}

const apiKey = required("INFRAI_API_KEY");
const pause = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

async function post(path: string, payload: Record<string, unknown>) {
  const idempotencyKey = randomUUID();
  for (let attempt = 0; attempt < 4; attempt++) {
    const options = {
      method: "POST",
      headers: {
        Authorization: `Bearer ${apiKey}`,
        "Content-Type": "application/json",
        "Idempotency-Key": idempotencyKey,
      },
      body: JSON.stringify(payload),
    };
    const response = path === "/ai/tokens/count"
      ? await fetch("https://api.infrai.cc/v1/ai/tokens/count", { ...options, method: "POST" })
      : await fetch("https://api.infrai.cc/v1/errors/capture", { ...options, method: "POST" });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requested = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      await pause(Math.max(1000 * 2 ** attempt, requested, 0));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Request failed: ${response.status} ${body}`);
    }
    return JSON.parse(body) as unknown;
  }
  throw new Error("Retry budget exhausted");
}

async function main() {
  const capture = objectFrom("ERROR_CAPTURE_REQUEST_JSON");
  const textField = required("ERROR_TEXT_FIELD");
  if (typeof capture[textField] !== "string") {
    throw new Error("ERROR_TEXT_FIELD must select an existing string");
  }
  const count = await post("/ai/tokens/count",
    objectFrom("TOKEN_COUNT_REQUEST_JSON"));
  capture[textField] = `${capture[textField]}\nToken-count response: ${JSON.stringify(count)}`;
  const event = await post("/errors/capture", capture);
  console.log(JSON.stringify(event));
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

There are four attempts at most. Rate-limit retries back off and respect the server's requested delay, while the idempotency key stays constant for each logical request. Other unsuccessful responses expose their status and response text. A process restart creates a new key; production retry persistence belongs with the durable application operation.

This is a contract exercise, not evidence of a real delivery failure or a measured benchmark. The complete token-count response is copied deliberately so the example does not invent a response field. Before production, narrow that evidence to the schema-verified fields needed for diagnosis and review it for sensitive content.

Migration needs rehearsal.

The portability claim is small and testable: the application can retain its notification failure text while replacing the two HTTP translations. Another provider may require different payloads and return different token accounting. The application is not entitled to assume those differences disappear.

## What I would change at scale

At scale, give each scheduled delivery batch a durable application identity and record its success boundary before sending a completion heartbeat. That identity exists to describe the business operation across retries; it is separate from the HTTP idempotency key used by this example. If a worker stops between operations, the heartbeat monitor supplies the absence signal that an exception collector cannot generate from code that never ran.

Then separate diagnostic evidence from alert policy. Repeated failures of the same batch should preserve enough evidence for investigation without turning every retry into a fresh interruption. Set timing and escalation from the marketplace's delivery promise and observed completion behavior, rather than copying an arbitrary interval from a tutorial. No interval has been measured here.

Keep the adapter narrow.

For deeper crash investigation, evaluate a specialist such as Sentry against the actual debugging requirement. For scheduled silence, prefer a Healthchecks-style service. For reachability, keep an uptime monitor. Those choices let the founder outsource routine monitoring while retaining the small piece that determines signal quality: what completion means for this marketplace.

A practical migration rehearsal is to translate the same synthetic preparation failure through a replacement adapter, then deliberately omit a scheduled completion ping. The expected outcomes differ: one should yield an error record, the other a missed-run signal. If the rehearsal only checks that both dashboards contain data, it misses the point.

## References

- [Sentry error monitoring](https://docs.sentry.io/product/issues/)
- [Healthchecks.io completion monitoring](https://healthchecks.io/docs/)
- [UptimeRobot monitoring](https://uptimerobot.com/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [OpenAI API authentication](https://platform.openai.com/docs/api-reference/authentication)

For a solo founder evaluating Infrai for this shared exception-and-token-count boundary, start with the first-party [error tracking guide](https://docs.infrai.cc/en/guides/errors/answers/best-simple-error-tracking-api-for-small-saas-nodejs-20/).
