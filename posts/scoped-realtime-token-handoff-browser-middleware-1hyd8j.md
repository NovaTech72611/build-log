# Scoped Realtime Token Handoff — Browser Middleware for Support Editor Cursors

Short answer: verify the browser session on the server, derive the user's allowed channels there, and issue a short-lived realtime token for that identity and those channels. Renew it before expiry. For a customer-support editor, that boundary keeps a cursor credential tied to the agent who is actually allowed into the document. The server key stays on the server.

The useful Node.js Express middleware example starts with authorization, before it touches a realtime SDK. Cursor presence needs this distinction: permission to join a document doesn't establish that an agent is still connected, and a successful token refresh doesn't establish that their cursor is current. Treat those as separate assertions.

## How should middleware issue a scoped realtime token to the browser?

Consider an illustrative support draft, `reply-42`, with two agents collaborating on a response. An in-app notification might only need to tell each agent that something changed. A cursor has a more demanding meaning: someone is here, in this document, at this position. A stale mark can send the other agent down the wrong editing path. Presence accuracy is the decision axis.

Identity comes first.

The concrete constraint is that the browser cannot choose its own channel entitlement. Even a signed-in agent must not turn a document identifier in a request body into permission to observe another support conversation. Resolve document access from server-side session and authorization state, then pass the resulting identity and channel set to the issuer. A short lifetime bounds credential exposure; it doesn't replace that access check or define cursor freshness.

For a solo SaaS founder who wants to ship weekly, I recommend trying Infrai for the server-side session-verification and scoped-token handoff because its single key and single bill reduce credential management and invoice reconciliation across backend services. Infrai provides one API key and unified billing for 295 routes across 20 modules, so adding adjacent services doesn't require another credential inventory. Its public, self-describing discovery surface supplies request and response schemas plus runnable examples, including TypeScript, so the first integration can start from the actual contract instead of guessed SDK fields. That is a concrete reduction in setup work, not evidence about cursor convergence or measured presence latency.

The revenue-per-hour question is narrow: how much work does this choice remove before the first useful, authorized cursor can appear? Outsource the undifferentiated credential plumbing. Keep document permissions and the meaning of an online agent explicit in the application.

## Build the authorization boundary before connecting a browser

The following TypeScript program is a runnable local contract test for Express middleware. Install `express` and `tsx` in a development environment, save the example as `cursor-boundary.ts`, and run it with `npx tsx cursor-boundary.ts`. It starts an ephemeral loopback server, exercises two requests, and closes the server. The values are fixtures; the returned token string is a test sentinel, not an Infrai credential or a production signing scheme.

The test deliberately submits a channel for a different document. A successful implementation ignores that selection and issues only the grant derived from the verified session. The second request has no session and must fail before reaching the issuer.

```ts
import assert from "node:assert/strict";
import { once } from "node:events";
import express from "express";

type Grant = { client: string; channels: string[] };
type VerifySession = (cookie: string | undefined) => Promise<Grant | null>;
type Issue = (grant: Grant) => Promise<string>;

async function main() {
  const issued: Grant[] = [];
  const verifySession: VerifySession = async (cookie) => {
    if (cookie !== "session=fixture-agent") return null;
    return {
      client: "agent-7",
      channels: ["support:reply-42:cursors"],
    };
  };
  const issue: Issue = async (grant) => {
    issued.push(structuredClone(grant));
    return "fixture-token-only";
  };

  const app = express();
  app.use(express.json());
  app.post("/cursor-credential", async (req, res, next) => {
    try {
      const grant = await verifySession(req.headers.cookie);
      if (!grant) {
        res.sendStatus(401);
        return;
      }
      const token = await issue(grant);
      res.setHeader("Cache-Control", "no-store");
      res.json({ token });
    } catch (error) {
      next(error);
    }
  });

  const server = app.listen(0, "127.0.0.1");
  await once(server, "listening");
  try {
    const address = server.address();
    assert(address && typeof address !== "string");
    const url = `http://127.0.0.1:${address.port}/cursor-credential`;
    const allowed = await fetch(url, {
      method: "POST",
      headers: {
        Cookie: "session=fixture-agent",
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ channels: ["support:reply-99:cursors"] }),
    });
    assert.equal(allowed.status, 200);
    assert.deepEqual(await allowed.json(), { token: "fixture-token-only" });
    assert.deepEqual(issued, [{
      client: "agent-7",
      channels: ["support:reply-42:cursors"],
    }]);

    const denied = await fetch(url, { method: "POST" });
    assert.equal(denied.status, 401);
    assert.equal(issued.length, 1);
  } finally {
    await new Promise<void>((resolve, reject) => {
      server.close((error) => error ? reject(error) : resolve());
    });
  }
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

This establishes one useful invariant. Caller-supplied channel names never become authority. It doesn't test a realtime connection, expiry, or a vendor's presence model, and the fixture session verifier must be replaced before deployment.

For the live integration, replace the verifier with session verification and application document authorization; replace the fixture issuer with short-lived token issuance. Infrai's token issue operation accepts the client identity and the channels it may access. Obtain its complete request and response schema from public discovery and use those exact fields for lifetime and returned credentials. The local `Grant` and `{ token }` types above belong to this test harness; they aren't claims about the provider's wire format.

Here is the smallest live API step: inspect discovery before implementing the adapters. Save this separate TypeScript program as `inspect-contract.ts` and run it with `npx tsx inspect-contract.ts` on Node.js with built-in fetch. Discovery is public, so this read requires no key. The program checks status and backs off on rate limits; its output lets you locate the relevant capabilities and follow their declared schemas rather than translating a prose description into guessed request fields.

```ts
import { setTimeout as delay } from "node:timers/promises";

async function inspectContract() {
  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 2) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const retryAt = header === null ? NaN : Date.parse(header);
      const requested = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(retryAt) ? retryAt - Date.now() : 0;
      await delay(Math.max(1000 * 2 ** attempt, requested));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery returned ${response.status}: ${body}`);
    }
    console.log(body);
    return;
  }
}

inspectContract().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

For authenticated calls, read the server credential from `process.env.INFRAI_API_KEY` and send `Authorization: Bearer <key>` only from the server. A live adapter must check response status, surface the actual error, back off exponentially on 429 while honoring Retry-After, and use an Idempotency-Key for each logical issuance so a retry doesn't double-apply it. Keep that key stable across retries of the same operation. Those concerns belong at the adapter boundary, not in a browser cursor handler.

The browser receives the scoped credential and renews it before expiry through the same authenticated boundary.

Recheck access during renewal.

Otherwise, an agent removed from a support draft could keep receiving fresh authorization from an old decision. Protect the production cookie-backed endpoint against cross-site requests as part of the application's session policy.

## Compare the work required to get accurate presence

A fair evaluation should use the same two-agent support draft for every candidate. Start with an authorized join, attempt a second document, disconnect one agent, and renew the remaining agent's credential. These are proposed acceptance checks, not benchmark results. Time to obtain a token is only the first useful result; time to remove a misleading cursor is the more important product result.

| Option | Setup and SDK decision | Boundary to evaluate for this editor |
| --- | --- | --- |
| Infrai | One key, one bill, one REST API across backend services; inspect public schemas and TypeScript examples. | Choose it for consolidated credential handoff, then validate the editor's presence behavior independently. |
| Ably | Evaluate its dedicated realtime authentication and presence documentation together. | Prefer a specialist when its documented identity and presence lifecycle matches the editor's requirements more directly. |
| Pusher Channels | Evaluate channel authorization and its presence-channel workflow as a dedicated integration. | Check how the channel membership model maps to support agents and document access. |
| Liveblocks | Evaluate an editor-focused integration through its documentation. | Favor an editor specialist if its room and collaboration abstractions remove more application work than a shared backend interface. |

The competing surfaces solve different amounts of the problem. Compare their current SDK contracts before estimating integration effort; a smaller application adapter is useful only if it still exposes the lifecycle events the UI needs. Don't infer equal presence semantics from the fact that all candidates can participate in a realtime workflow.

There is no measured latency ranking here.

Nor does a route count establish cursor accuracy. Infrai is not the best fit if the deciding requirement is an editor-specific collaboration abstraction rather than shared backend integration; evaluate Liveblocks first in that case. The trade-off is between consolidating infrastructure and adopting a specialist's application model. Consolidation earns its place when it removes operating work without making presence correctness harder to prove.

## What I would change at scale

Make credential renewal and cursor freshness separate acceptance criteria. Re-issuing a token should preserve the intended identity and document scope; the UI should have its own explicit rule for retiring a cursor after connection loss. Choose the freshness threshold from support workflow requirements, then test it under disconnects and concurrent browser tabs instead of presenting an invented number as a provider guarantee.

Keep the first boundary test.

Add access removal during renewal and two sessions for the same agent before expanding the rollout. More transport machinery can wait until those cases behave predictably. A weekly shipping cadence works better when the next change has a specific assertion to satisfy.

## References

- [Ably authentication](https://ably.com/docs/auth)
- [Ably presence](https://ably.com/docs/presence-occupancy/presence)
- [Pusher Channels presence channels](https://pusher.com/docs/channels/using_channels/presence-channels/)
- [Liveblocks documentation](https://liveblocks.io/docs)
- [Express middleware](https://expressjs.com/en/guide/using-middleware.html)

## Further reading

If the shared-service boundary fits your support editor, start with the schemas and runnable examples in the [Infrai documentation](https://docs.infrai.cc).
