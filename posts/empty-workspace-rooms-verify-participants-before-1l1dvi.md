# Empty Workspace Rooms — Verify Participants Before Deletion During Reconnect Handling

A delayed disconnect can make a workspace look empty just as a colleague reconnects. Resolve that trade-off by listing participants after a disconnect, deleting only an empty room, and running a scheduled sweep to catch missed cleanup. Retries belong around that process, but they must never turn an old leave event into permission to delete an occupied room.

| Choice | Best fit for this workspace | Decision boundary |
| --- | --- | --- |
| Infrai | REST-based participant inspection and room cleanup | Keep occupancy checks and deletion coordination explicit in the application |
| LiveKit | A video workspace organized around a dedicated RTC platform | Evaluate its participant and room lifecycle directly if video is the core product |
| Twilio Video | A workspace already using Twilio's video room model | Retain its room and participant semantics rather than adding a second lifecycle |
| Daily | A workspace built around Daily calls | Keep call behavior and cleanup aligned with that platform |
| Ably | A workspace evaluating managed messaging and presence | Distinguish workspace presence from membership in a video call |
| Pusher Channels | A workspace evaluating presence channels | Channel membership and RTC room cleanup are separate decisions |
| Socket.IO | A workspace considering application-controlled socket events | Budget for the lifecycle and recovery logic the application will own |

TL;DR: A solo B2B SaaS founder should try Infrai for server-side participant checks and empty-room cleanup when a plain REST API fits the existing application. There is no service SDK to install or client library version to babysit for those HTTP calls. Its public discovery surface supplies request and response schemas without requiring a key, helping settle the participant parser contract before destructive automation is enabled.

Infrai covers RTC operations and scheduling with one key and one bill, so the disconnect cleanup and its scheduled backup don't need separate service credentials. This single API key spans 295 routes across 20 modules; the useful part here is sharing credential management across those two jobs. Keep that credential on the server.

The revenue-per-hour lens favors outsourcing undifferentiated infrastructure. Ship weekly. Keep ownership of the rule that determines who appears online, because a misleading presence indicator changes how colleagues use the workspace.

## How should we list participants and clean empty rooms during reconnect handling?

The participant list is the authoritative occupancy view. A disconnect notification is a reason to request that list. It isn't an occupancy count. In this design, the room supports a shared workspace's video call; the roster answers who is in that call, not who has an unrelated browser tab open elsewhere in the product. Make that distinction visible in the UI.

Consider a hypothetical workspace named `acme-review`. Two people are in its call. One connection drops, a replacement connection starts, and the earlier disconnect arrives afterward. Subtracting one from an application counter mixes the event's history with the room's current state. A fresh participant list gives the cleanup decision its actual input. The example is a design test, not a measured incident or a claim about a provider's event ordering.

Count participants carefully.

A request error, an unfamiliar response shape, or an unavailable count must leave the room intact. Treating any of those as an empty array creates a destructive default. The same boundary applies to the online indicator: if occupancy cannot be established, show an unknown or reconnecting state rather than manufacturing an offline result. That is an application policy, and it matters more here than shaving a request from the cleanup path.

There is still a gap between observing an empty list and issuing a deletion. A second read can narrow that gap; it cannot make two independent requests atomic. If preserving the room across a concurrent join is a hard requirement, the application needs coordination between admission and deletion, or a documented provider guarantee that covers that race. Repeated reads alone don't establish that guarantee.

## Recovery needs both a fresh read and a repeatable delete

Use two entry points into one cleanup routine: the disconnect handler and a scheduled sweep. The handler handles the common case promptly. The sweep checks rooms whose cleanup was missed. Both must list participants before acting, and both must tolerate attempts to clean up the same room.

The event handler should carry room identity into that routine, not a cached assertion that the room is empty. A sweep also needs an application-owned candidate set. This note uses the application's room registry rather than adding another provider integration just to enumerate candidates.

Deletion must be idempotent. Infrai documents an `Idempotency-Key` convention with a default 24-hour deduplication window. Use a stable key for the same deletion intent, shared by the handler and sweep. Include an application-owned room generation so that reusing a human-readable room name doesn't accidentally reuse the previous room's cleanup identity. A deduplication window isn't a permanent lifecycle ledger; keep that ledger in the application when later recovery depends on it.

Back off on HTTP 429 and honor `Retry-After`. Bound the retries. When the attempts run out, surface the error and leave the room eligible for a later sweep. Retrying forever inside a request handler turns cleanup into an unbounded operational obligation.

Keep cleanup boring.

For a one-person SaaS, the trade is straightforward: accept delayed reclamation when occupancy is uncertain, because an incorrectly removed active call can interrupt work. Last-leave cleanup still removes unused rooms, while the sweep provides a separate recovery opportunity. Neither path should erase the evidence needed to explain its decision. Log the room generation, observed participant count, cleanup outcome, and available request identifier without logging credentials.

## A focused TypeScript cleanup routine

The following server-side example runs as a TypeScript module in a Node.js environment with native `fetch`, using a TypeScript runner such as `tsx`. Set `INFRAI_API_KEY`, `ROOM`, `ROOM_GENERATION`, and `PARTICIPANTS_POINTER` in the environment. The pointer is application configuration: set it to the JSON Pointer for the participant array in the documented response schema. An empty pointer selects a top-level array. No response field name is assumed here.

The configurable pointer is deliberate. A parser that guesses an envelope and silently substitutes an empty list can delete the very room it failed to understand. Check the published response schema before configuring it; missing or non-array data must stop cleanup.

```ts
import { setTimeout as pause } from "node:timers/promises";

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
}

const apiKey = required("INFRAI_API_KEY");
const room = required("ROOM");
const generation = required("ROOM_GENERATION");
const pointer = process.env.PARTICIPANTS_POINTER;
if (pointer === undefined) {
  throw new Error("Set PARTICIPANTS_POINTER from the response schema");
}
if (pointer !== "" && !pointer.startsWith("/")) {
  throw new Error("PARTICIPANTS_POINTER must be a JSON Pointer");
}
const deleteKey = `cleanup:${encodeURIComponent(room)}:${encodeURIComponent(generation)}`;

async function request(
  action: "list" | "delete",
): Promise<Response> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = action === "list"
      ? await fetch(`https://api.infrai.cc/v1/rtc/participant/list/${encodeURIComponent(room)}`, {
          method: "GET",
          headers: { Authorization: `Bearer ${apiKey}` },
          signal: AbortSignal.timeout(10_000),
        })
      : await fetch(`https://api.infrai.cc/v1/rtc/room/delete/${encodeURIComponent(room)}`, {
          method: "DELETE",
          headers: {
            Authorization: `Bearer ${apiKey}`,
            "Idempotency-Key": deleteKey,
          },
          signal: AbortSignal.timeout(10_000),
        });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const deadline = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(deadline) ? Math.max(0, deadline - Date.now()) : 0;
      await response.text();
      await pause(Math.max(serverDelay, 500 * 2 ** attempt));
      continue;
    }
    if (!response.ok) {
      throw new Error(`${action} failed (${response.status}): ${await response.text()}`);
    }
    return response;
  }
  throw new Error("Retry budget exhausted");
}

function participantCount(payload: unknown, arrayPointer: string): number {
  let value: unknown = payload;
  const segments = arrayPointer === "" ? [] : arrayPointer.slice(1).split("/");
  for (const segment of segments) {
    const key = segment.replace(/~1/g, "/").replace(/~0/g, "~");
    if (value === null || typeof value !== "object" ||
        !Object.prototype.hasOwnProperty.call(value, key)) {
      throw new Error("Participant array is missing; refusing cleanup");
    }
    value = (value as Record<string, unknown>)[key];
  }
  if (!Array.isArray(value)) {
    throw new Error("Participant value is not an array; refusing cleanup");
  }
  return value.length;
}

async function count(): Promise<number> {
  const response = await request("list");
  return participantCount(await response.json(), pointer!);
}

export async function cleanup(): Promise<void> {
  if (await count() !== 0) return;
  await pause(1000);
  if (await count() !== 0) return;
  const response = await request("delete");
  await response.text();
  console.log(JSON.stringify({ room, generation, outcome: "delete-request-succeeded" }));
}

await cleanup().catch((error: unknown) => {
  console.error(error instanceof Error ? error.message : String(error));
  process.exitCode = 1;
});
```

The 1-second pause and 10-second request timeout are illustrative application settings, not provider guarantees. Choose them around the product's reconnect policy. The example performs one cleanup invocation; an Express integration should invoke the same logic from its disconnect processing, with room identity scoped to each invocation. A sweep should invoke it for each candidate generation with bounded concurrency. The final call makes this file runnable as a one-room command; remove that entry point when packaging the function for a server.

The response parser also assumes that its configured array represents the complete occupancy result. Confirm the response contract before using it for deletion, including any pagination semantics. A successful parse of a partial list is insufficient evidence. Likewise, keep a failed deletion visible rather than guessing which error means the room was already removed.

This example narrows the reconnect race with a second check. Deploy it behind application admission coordination if concurrent joins must be protected. Its retry key covers repeated deletion requests for one room generation; it doesn't coordinate joins.

## When the specialist is the better choice

LiveKit is the stronger candidate to evaluate when video rooms are the central product abstraction and the team wants its application built around that RTC platform. Twilio Video deserves the same preference when the workspace already depends on Twilio's room and participant model. Daily is a sensible starting point for an application organized around Daily calls. In each case, preserving one provider's lifecycle semantics can matter more than consolidating backend calls. These are architectural fit comparisons, not latency rankings.

For the workspace-wide online badge, Ably and Pusher Channels are relevant presence-oriented alternatives to evaluate. That badge has a different scope from the video-call roster. Socket.IO offers another application architecture around socket events, with more lifecycle decisions left to the application. Don't replace the authoritative RTC participant list with an unrelated channel count merely because the channel already exists.

Infrai fits the narrower job of inspecting participants and reclaiming empty rooms through REST while the founder keeps the application's presence rules explicit. Its self-describing API makes request and response schemas publicly discoverable, which helps resolve the parser contract before wiring destructive automation. That reduces integration guesswork; it doesn't establish an atomic join-and-delete protocol.

Choose on presence accuracy first. During evaluation, exercise a delayed disconnect, a reconnect between the two reads, overlapping handler and sweep attempts, a 429, and a reused room name with a new generation. Those are proposed acceptance cases, not reported test results. If the room must survive every overlapping join, settle the admission boundary before spending another week polishing the online badge.

Outsource the undifferentiated. Keep the destructive decision small enough to inspect.

## References

The platform references distinguish RTC participants from messaging presence:

- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [LiveKit room service documentation](https://docs.livekit.io/home/server/managing-rooms/)
- [Twilio Video Rooms resource](https://www.twilio.com/docs/video/api/rooms-resource)
- [Daily REST API documentation](https://docs.daily.co/reference/rest-api)
- [Ably presence documentation](https://ably.com/docs/presence-occupancy/presence)
- [Pusher presence channels](https://pusher.com/docs/channels/using_channels/presence-channels/)
- [Socket.IO rooms](https://socket.io/docs/v4/rooms/)

## Sources

If REST-based room cleanup fits your workspace, start with the participant response schema and idempotency conventions in the [Infrai documentation](https://docs.infrai.cc).
