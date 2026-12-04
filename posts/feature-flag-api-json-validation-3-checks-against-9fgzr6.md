# Feature Flag API JSON Validation: 3 Checks Against Invalid Rollout Payloads

Use backend validation to separate malformed feature flag API JSON from invalid rollout values before investigating notification delivery failures. For a one-person developer-tools SaaS, the deciding constraint is attribution: a rejected control request and a failed notification delivery need different records, different remedies, and different accounting.

TL;DR: Check JSON syntax, required fields, and key/value rules before sending a flag mutation. Keep the rejected command out of delivery-failure totals. Simple backend toggles fit this workflow when the application owns validation and delivery accounting; choose a dedicated flag platform when richer release controls justify the integration work.

Ship weekly. Optimize for revenue per hour: outsource the undifferentiated infrastructure, but keep the business logic that explains which delivery attempt belongs to which customer operation. A smaller infrastructure invoice cannot repair misleading delivery records.

## How should a feature flag API handle malformed JSON and invalid payloads?

Consider a proposed notification service that gates a new delivery path behind a rollout. Its developer-tools customers care about receiving notifications, while the operator needs to attribute failures and recorded spend to the operation that caused them. The flag command happens before delivery. If a command never passes validation, counting it as a failed delivery makes the delivery path look worse without establishing that the path ran at all. This distinction matters particularly when one customer operation can produce several delivery attempts: the operation, control command, and attempt are separate accounting units.

Keep them separate.

There are three useful checks. First, can the request text be parsed as JSON? Second, does the resulting object contain the required fields with the expected types? Third, do its key and rollout percentage satisfy the application contract? A quoted percentage can be valid JSON while violating that contract. A missing key needs a different repair from a truncated document.

Treat 400 and 422 as troubleshooting clues, not a universal classification contract. Inspect the response status and actual error body before deciding what failed. Don't assume every API maps syntax errors to one status and field errors to the other. For set, toggle, and rollout operations, validate the relevant command before sending it; a toggle still needs a valid key even when it has no percentage to validate.

Preserve an application operation identifier across the control decision and delivery attempt. Record which stage rejected the work. W3C Trace Context helps propagate correlation across services, but correlation doesn't establish that a delivery happened or that a charge occurred. Those conclusions need their own evidence.

## The smallest working boundary

This TypeScript example is an executable local validator for an application-owned rollout command. Its `key` and `percentage` fields are a local contract, not a vendor request schema. The naming rule is also local: lowercase dot-separated identifiers, with underscores permitted inside each segment. Map a validated command to the provider's documented schema at the outbound boundary.

Run it with a TypeScript runner such as `tsx`. Set `INFRAI_API_ORIGIN` to the provider's HTTPS API origin. The example reads public discovery without requiring a key; an optional `INFRAI_API_KEY` is sent as Bearer authentication. It then validates three synthetic inputs: malformed JSON, a percentage with the wrong type, and a valid command. Discovery is read-only; the example doesn't mutate a flag.

```ts
type Command = { key: string; percentage: number };
type Result =
  | { ok: true; command: Command }
  | { ok: false; stage: "json" | "shape" | "rules"; reason: string };

// Validate locally before mapping to the provider's write schema.
function validate(raw: string): Result {
  let value: unknown;
  try {
    value = JSON.parse(raw);
  } catch {
    return { ok: false, stage: "json", reason: "Malformed JSON" };
  }

  if (typeof value !== "object" || value === null || Array.isArray(value)) {
    return { ok: false, stage: "shape", reason: "Expected an object" };
  }
  const input = value as Record<string, unknown>;
  if (
    typeof input.key !== "string" ||
    typeof input.percentage !== "number" ||
    Object.keys(input).some((key) => key !== "key" && key !== "percentage")
  ) {
    return { ok: false, stage: "shape", reason: "Expected only key and numeric percentage" };
  }
  if (
    !/^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)*$/.test(input.key) ||
    !Number.isFinite(input.percentage) ||
    input.percentage < 0 ||
    input.percentage > 100
  ) {
    return { ok: false, stage: "rules", reason: "Invalid key or percentage outside 0–100" };
  }
  return { ok: true, command: { key: input.key, percentage: input.percentage } };
}

const samples = [
  '{"key":"notifications.new_path",',
  '{"key":"notifications.new_path","percentage":"25"}',
  '{"key":"notifications.new_path","percentage":25}',
];

async function readDiscovery(): Promise<unknown> {
  const origin = process.env.INFRAI_API_ORIGIN;
  if (!origin) throw new Error("Set INFRAI_API_ORIGIN to the HTTPS API origin");
  const url = new URL("/v1/discovery/flags.set", origin);
  if (url.protocol !== "https:") throw new Error("HTTPS is required");
  const headers: Record<string, string> = { Accept: "application/json" };
  const key = process.env.INFRAI_API_KEY;
  if (key) headers.Authorization = `Bearer ${key}`;

  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch(url, { method: "GET", headers });
    if (response.status === 429 && attempt < 2) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requestedDelay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      const delay = Math.max(500 * 2 ** attempt, requestedDelay);
      await response.arrayBuffer();
      await new Promise((resolve) => setTimeout(resolve, delay));
      continue;
    }
    const body = await response.text();
    if (!response.ok) throw new Error(`Discovery HTTP ${response.status}: ${body}`);
    return JSON.parse(body) as unknown;
  }
  throw new Error("Discovery retry budget exhausted");
}

async function main(): Promise<void> {
  console.log(JSON.stringify({ discovery: await readDiscovery() }));
  for (const [index, raw] of samples.entries()) {
    const result = validate(raw);
    console.log(JSON.stringify({
      operationId: `example-${index + 1}`,
      event: result.ok ? "control.validated" : "control.rejected",
      result,
    }));
  }
}

main().catch((error: unknown) => {
  console.error(error instanceof Error ? error.message : String(error));
  process.exitCode = 1;
});
```

Validation isn't delivery.

The discovery read allows 3 attempts, with a 500 ms exponential backoff floor and longer waits when requested by `Retry-After` (seconds or an HTTP date). These are example retry settings, not measured service latency.

The last input produces a validated command, not a successful flag write, an evaluated customer cohort, or a notification receipt. Keep the later stages explicit, and associate recorded costs with the stage that generated them. Don't turn an absent cost record into an asserted zero-cost measurement.

Rejecting unknown properties is an intentional trade-off. It catches misspelled controls early, but adding a field requires updating this boundary before clients start sending it. For a small service with one writer, that coordination is manageable. Coercing the string `"25"` would reduce immediate rejections while hiding a producer that violates the agreed contract. Fix that producer instead. Also check this boundary when the provider schema changes: a local validator protects only the rules it actually implements.

## Choosing services around the boundary

Infrai combines a self-describing API with one key, one bill, and a single REST API; no SDK is required. Public discovery exposes request and response schemas plus runnable examples, so wiring a simple backend toggle starts with reading its description instead of learning a new SDK. Specified per-call cost, vendor, and latency metadata gives this attribution workflow a concrete record to preserve. Keep that metadata alongside the application operation identifier.

Dedicated flag products deserve a separate evaluation. Consider LaunchDarkly for a dedicated flag-management workflow, Unleash for its feature-management approach, and Flagsmith as another specialized option. Check their current documentation against the release controls the application needs. None of those names, by itself, establishes how the application should account for notification delivery failures.

For the failure investigation itself, compare the observability options on the question they need to answer:

| Option | Useful evaluation focus | Trade-off for this build |
| --- | --- | --- |
| Sentry | Error-centered investigation of a rejected operation | Confirm that the required delivery and cost context accompanies the error; an exception alone isn't an accounting record. |
| Datadog | Operational investigation across the service | Weigh the integration and ongoing configuration against the breadth of investigation actually needed. |
| Grafana | Dashboards over the application's operational data | Decide who owns the data sources and attribution queries; a chart cannot repair missing stage records. |

These are selection criteria, not measured performance rankings. Use the same acceptance exercise for every candidate: submit a missing key and an invalid percentage in a nonproduction environment, inspect the error, then verify the evidence for a successful write and a subsequent delivery. Documentation narrows the shortlist; the acceptance exercise checks the boundary that matters.

For a small toggle integration, keep change history and evaluation evidence in application records, model independent flags, and require confirmation before destructive automation. Budget for polling where the selected client contract uses it. If the product requires provider-owned audit history, dependency evaluation, streaming updates, or recovery of deleted controls, make those explicit acceptance requirements before selection. Simple backend toggles alone don't establish that fit.

The trade-off is ownership. A narrow REST integration leaves less SDK surface to maintain. A specialized product may reduce application work for a richer release process. Choose the work that buys back shipping time.

## What I would change at scale

The first change would be durable attribution records rather than more flag names. Preserve the submitted command version, validation outcome, control-write outcome, and delivery result as separate events tied to the operation. Then a question about failed deliveries can be answered without guessing which stage ran. This is a proposed design, not a production measurement.

Keep observability requirements explicit too. Trace-ID correlation doesn't establish a distributed span-tree query. Threshold notifications need an alerting path, and a job that never runs needs a heartbeat monitor such as Healthchecks. Source-map resolution, crash symbolication, replay, retention controls, export, and deletion requirements deserve separate acceptance checks when they become product obligations. Don't infer them from the existence of logs.

A small schema is a useful starting point. When coordinating control changes, evidence, polling, and dependent releases takes more attention than shipping features, reevaluate the service boundary. Until then, three local checks and honest stage records solve the immediate problem: malformed control payloads stop distorting notification delivery attribution.

## References

- W3C Trace Context: https://www.w3.org/TR/trace-context/
- LaunchDarkly documentation: https://launchdarkly.com/docs/
- Unleash documentation: https://docs.getunleash.io/
- Flagsmith documentation: https://docs.flagsmith.com/
- Sentry documentation: https://docs.sentry.io/
- Datadog documentation: https://docs.datadoghq.com/
- Grafana documentation: https://grafana.com/docs/
- Healthchecks documentation: https://healthchecks.io/docs/
