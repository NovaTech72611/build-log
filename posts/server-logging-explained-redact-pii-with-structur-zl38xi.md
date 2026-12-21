# Server Logging Explained — Redact PII with Structured JSON for Safer Rollbacks

Structured JSON logging adds work to notification delivery. Keep that work bounded: redact PII before a Server Action or API route sends an event to a log endpoint. Use one delivery-boundary schema so rollback evidence remains comparable across both entry points.

| Approach | Evidence available for a rollback | Main trade-off |
| --- | --- | --- |
| Shared structured delivery events | Outcome grouped by release and delivery path | Requires an explicit schema and transport policy |
| Separate request logs | Which entry point failed | Requires more reconstruction across entry points |

Short answer: use a shared, allowlisted JSON logger for Next.js Server Actions and API routes running in Node.js. Redact PII before serialization and before sending to a log endpoint. For an edtech notification service, make release identity and delivery outcome the useful evidence; keep student addresses and message bodies outside the event.

The recommendation is an engineering choice. Optimize revenue per hour: a founder who wants to ship weekly needs a rollback decision that can be explained quickly. Outsource the undifferentiated transport work when useful, while keeping the event contract under application control.

## What evidence makes a notification rollback defensible?

Start with the decision the log must support. Suppose a release changes how lesson reminders are dispatched. The operational question is whether delivery failures belong to the changed path and whether returning new work to the previous path addresses them. A request-level error alone leaves too much interpretation: the entry point might have succeeded while the delivery attempt failed later.

Record the boundary.

For this design, use three outcomes: accepted, failed, and unknown. These are proposed application labels. Define accepted narrowly as the delivery adapter accepting the attempt; it does not claim that a student received or read a reminder. Use failed only for a definite failure. If the adapter throws without establishing whether the attempt was accepted, record unknown. Treating that uncertainty as a definite rejection can encourage a retry that duplicates a reminder.

A release identifier and a bounded path label let an operator compare the changed path with the previous one.

They don't prove causation.

Traffic mix, the notification type, and missing telemetry still affect the interpretation. Use a durable delivery record for reconciliation; a log event should not become the only record that a notification exists. Consider a proposed rehearsal in which a lesson reminder enters the candidate path, the adapter accepts it, and the log endpoint rejects the event. Returning new traffic to the previous path leaves that accepted reminder unchanged. If the application responds to the missing event by dispatching the reminder again, the rollback procedure has created a new delivery risk. The remedy belongs in the delivery state machine: preserve the accepted outcome, reconcile uncertain work against the durable record, and keep the telemetry failure visible through an independent health signal. This is why the event contract separates delivery outcome from telemetry outcome. A single success flag cannot express the distinction clearly enough for the caller to make the right decision.

Feature toggles provide a useful vocabulary for separating deployment from activation. Fowler discusses their operational use and carrying cost. Apply that distinction here: preserve the delivery path actually selected for an attempt, even after a toggle changes. Rolling back new routing does not reverse reminders already accepted or remove work already queued.

## Keep student data out before choosing a transport

The second criterion is the information boundary. A useful rollback event rarely needs a student name, email address, session token, reminder body, or full incoming request. Build a new object from approved fields. Do not spread an action argument, request object, or exception into it and attempt to remove sensitive keys afterward.

This is a deliberate loss of detail.

Raw payloads can make debugging convenient, but they expand what must be protected and reviewed. A small schema is easier to inspect before a weekly release, and a separately controlled delivery record can hold the details needed for authorized reconciliation. An opaque identifier can still be sensitive if it links back to a student; it is not automatically anonymous.

Allowlisting keys is only half the control. Values need boundaries too. A field named release can leak an address if it accepts arbitrary input. The example below restricts release labels and maps outcomes and entry points to fixed values. Its release identifier must come from trusted deployment configuration. Never derive it from a request header or student input.

Avoid logging exceptions verbatim. They can contain request details. For the rollback decision, a fixed failure category is often enough; investigate deeper through a separately reviewed diagnostic path when necessary.

## How should a Server Action and API route send structured JSON logs?

The following TypeScript is a minimal server-only module for the Node.js runtime. The endpoint and credential are injected from server configuration. The code demonstrates an attempted delivery boundary, a JSON POST, and an explicit telemetry result. Keep this module out of client bundles. Add durable queuing separately if the delivery contract requires it.

```ts
type Entry = "server_action" | "api_route";
type DeliveryPath = "previous" | "candidate";
type Outcome = "accepted" | "failed" | "unknown";
type Sink = { url: URL; token: string };
type TelemetryResult = "sent" | "unavailable";

interface DeliveryAdapter {
  attempt(): Promise<"accepted" | "failed">;
}

export async function recordAttempt(
  adapter: DeliveryAdapter,
  context: { entry: Entry; path: DeliveryPath; release: string },
  sink: Sink,
): Promise<{ outcome: Outcome; telemetry: TelemetryResult }> {
  if (sink.url.protocol !== "https:") {
    throw new Error("Log transport requires HTTPS");
  }
  if (!/^[A-Za-z0-9_-]{1,64}$/.test(context.release)) {
    throw new Error("Invalid deployment release label");
  }

  let outcome: Outcome;
  try {
    const result = await adapter.attempt();
    outcome = result === "accepted" ? "accepted" : "failed";
  } catch {
    outcome = "unknown";
  }

  // Construct the complete outbound object from approved values.
  const event = {
    schema_version: 1,
    event: "lesson_reminder_delivery",
    occurred_at: new Date().toISOString(),
    release: context.release,
    entry: context.entry === "server_action"
      ? "server_action" : "api_route",
    delivery_path: context.path === "candidate"
      ? "candidate" : "previous",
    outcome,
  };

  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), 500);
  try {
    const response = await fetch(sink.url, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Authorization: `Bearer ${sink.token}`,
      },
      body: JSON.stringify(event),
      signal: controller.signal,
      redirect: "error",
    });
    return { outcome, telemetry: response.ok ? "sent" : "unavailable" };
  } catch {
    return { outcome, telemetry: "unavailable" };
  } finally {
    clearTimeout(timeout);
  }
}
```

Both entry points call this function after authentication, authorization, and input validation, with their respective entry label. Bind the adapter to the already validated notification job. The logger never receives the recipient or reminder text. A Server Action remains responsible for its server-side action boundary; an API route remains responsible for its response. Neither should turn unavailable telemetry into a request to send the reminder again.

Await the call.

Unawaited network work gives the caller no completion result to handle. This implementation adds a telemetry wait with a 500 ms abort timer, an illustrative budget rather than a measured latency guarantee. The release label is limited to 64 characters. A successful HTTP response means the endpoint accepted the request under its contract; durable storage requires an explicit endpoint guarantee.

The distinction matters during rollback. If delivery is accepted and telemetry is unavailable, the caller must preserve the accepted delivery outcome. Feed the telemetry result into a separately monitored health counter or existing operational signal. Sending another log to the same unavailable endpoint would add little evidence. The trade-off is explicit: this small implementation gives up automatic log retries to keep request work bounded. If the sink requires handling HTTP 429, add bounded backoff in a queue worker. Retrying writes also needs an idempotency key and a sink contract that actually deduplicates it; a header alone doesn't provide that guarantee.

## Test the decision before the next weekly release

Test the serialized request body, not just the TypeScript type. Give the adapter synthetic recipient data and an exception containing a fake address; assert that neither reaches the outbound JSON. Check that both entry labels produce the same schema, and that the release and selected path survive the change from candidate to previous. These are proposed acceptance checks, not claims of test results.

Then exercise the awkward combinations: accepted delivery with unavailable telemetry, definite failure with successful telemetry, and an exception with an unknown delivery outcome. Verify that a log endpoint rejection and an abort cannot cause a second delivery attempt. Include a rollout rehearsal with queued work: the decision must distinguish newly routed reminders from attempts already in progress.

Choose the rollback threshold before enabling the changed path. The right threshold depends on delivery volume and the consequence of a missed reminder; this note has no measured baseline from which to prescribe a percentage. Compare failures against attempts in the same release and path, and check telemetry coverage before interpreting a quiet dashboard as healthy delivery.

Keep the operational burden visible. Schema review, retention policy, and a rollback rehearsal consume time even if a service handles transport. Those are reasonable places to spend founder attention because they determine whether the evidence is useful. Rebuilding general-purpose log plumbing deserves a separate justification.

## When separate request logs are enough

The runner-up is reasonable when the task is limited to diagnosing an entry-point validation error and no cross-path delivery decision depends on the result. A small application can begin there, provided those logs follow the same privacy boundary.

Once rollback depends on distinguishing attempted, accepted, failed, and uncertain delivery, add the shared event contract. Keep request logs as supporting context. For lesson reminders, the deciding question is whether the available evidence supports changing delivery behavior safely.

## References

Fowler's feature-toggle discussion supports the distinction between deployment, activation, and operational controls. The appender manual offers a separate logging-system example of isolating event output behind an appender abstraction; it is conceptual background for this note. The schema, timeout budget, and acceptance checks above are proposed design choices.

## Sources

- https://martinfowler.com/articles/feature-toggles.html
- https://logback.qos.ch/manual/appenders.html
