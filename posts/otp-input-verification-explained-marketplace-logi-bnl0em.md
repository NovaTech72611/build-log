# OTP Input Verification Explained (Marketplace Login, 2FA, and Expiring Recovery)

For OTP input in a 2FA login process, choose the verifier by the authority the code grants. For a marketplace, a short-lived password-reset message should authorize a password change; a login OTP should complete only the pending second-factor step. Keep those purposes separate even when both messages use the same delivery adapter.

| Choice | Integration work | Authority to preserve |
| --- | --- | --- |
| Application-owned challenge verifier | Build storage, attempt limits, and atomic consumption | Bind each challenge to its account, purpose, and pending flow |
| Delegated challenge verifier | Integrate challenge creation and verification, then map the result | Bind the external result to the same local account, purpose, and flow |

TL;DR: For OTP input verification in a Node.js 2FA login process, validate the exact input shape, enforce expiry and attempt limits on the server, and consume a successful challenge atomically. For this marketplace reset flow, start with one narrow application-owned verification contract if a transactional store already exists. Delegate delivery. Choose delegated verification when owning that security state would consume more maintenance time than the integration saves.

## What should verifying OTP input authorize in a 2FA login process?

One action only.

A password-reset code and a login second factor can look identical in a text field. They still carry different authority. A recovery flow must not accidentally become an alternate route around the marketplace's second-factor policy. Treat a reset result as permission to perform a password change, with any further authentication governed separately by the account's policy. OWASP's forgot-password guidance describes a restricted session for this purpose and advises against automatically logging the user in after a reset.

For login, attach the challenge to a server-controlled pending authentication flow established after the first factor. Resolve the account from that flow. Never accept an account identifier in the request body as proof that the caller owns the account, and never let a browser-provided purpose switch a reset challenge into a login challenge.

This distinction also sets the channel boundary. NIST's authentication guidance does not permit email as an out-of-band authenticator and treats PSTN-based out-of-band authentication as restricted. Sending a recovery email is therefore not a reason to describe the same email mechanism as a compliant login second factor. Recovery and authentication need their own policies.

For a solo SaaS, the useful revenue-per-hour question is how much security state must be maintained for each protected action. Outsource the undifferentiated delivery plumbing. Keep the decision about account authority explicit, because a delivery receipt cannot decide which account action the application may allow.

## Criterion one: count the state you must integrate

The text field is the small part.

A verifier needs a challenge record containing an unpredictable identifier, an account binding, a purpose, a pending-flow binding, an expiry, an attempt budget, and consumption state. Creation and replacement belong to that lifecycle too. When issuing a replacement challenge, invalidate the previous one atomically and explain which message remains current. Otherwise, an older code may remain valid while the interface implies that it has been replaced.

Use strings for input. A sample six-digit code such as `004271` loses information when parsed as a number.

A check like `/^[0-9]{6}$/` accepts exactly six ASCII digits; it also rejects spaces and other characters instead of silently changing the submitted secret. Six digits and a 5-minute expiry are example policy choices here, not universal requirements. Generate codes with a cryptographically secure random source, and enforce the actual expiry from server state.

A delegated verifier reduces local challenge machinery only if its contract covers the lifecycle you need. Check how it reports expiration, failed attempts, replay, and ambiguous network outcomes. The local application still has to connect a successful result to the correct pending flow.

A bare Boolean without that binding isn't sufficient.

For an application-owned verifier, storing a keyed digest lets the comparison happen without retaining the submitted code in plaintext. A plain hash alone gives little protection to a six-digit secret against an offline enumeration attack. Keep the digest key outside the challenge table and retain strict online attempt limits. This design does not turn a short code into a high-entropy credential.

## Criterion two: expiry must survive retries and concurrency

Expiry belongs in the acceptance transaction. A cleanup job can remove old records later; it must not determine whether an expired challenge remains usable. Reject at `now >= expiresAt`, even if the message arrived only moments before. A delayed message cannot extend the server's authorization window.

The more subtle trap is a successful comparison followed by a separate deletion. Two requests can both read an unused record, both compare successfully, and both proceed before either delete completes. Serialize verification for the challenge and commit its consumption with the authorization effect. For reset, that effect can be a restricted grant bound to the account and pending flow; consuming that grant during the password update is another atomic operation. For login, it can be the transition of the pending flow to authenticated. Consider two browser tabs submitting the same code: the first transaction locks the record, verifies it, marks it consumed, and creates the restricted grant. The second waits. Once the first commits, the second must see the consumed state and refuse another grant. If the first transaction rolls back, the second can attempt verification against the unchanged record. That behavior is why the database adapter's locking and isolation contract matters more than the shape of the input component.

Failed attempts must also update under the same concurrency control. Otherwise, simultaneous guesses can bypass the intended budget. Combine a per-challenge budget with account and request-source throttling so that issuing fresh challenge identifiers does not reset the entire defense.

## A minimal server verification contract

The following TypeScript sketch verifies a message-delivered code. It is not a TOTP algorithm: authenticator-generated time-based codes require their own time-step and replay handling. The storage and grant operations below are application-defined contracts, not SDK methods. Their transaction guarantees are part of the implementation requirement.

```ts
import { createHmac, timingSafeEqual } from "node:crypto";

type Purpose = "password-reset" | "login-2fa";
type Binding = {
  accountId: string;
  flowId: string;
  purpose: Purpose;
};
type Challenge = Binding & {
  id: string;
  digest: Buffer;
  expiresAt: number;
  attemptsLeft: number;
  consumed: boolean;
};
type Tx = {
  // Lock this challenge until commit; return a mutable record.
  challengeForUpdate(id: string): Promise<Challenge | null>;
  save(challenge: Challenge): Promise<void>;
  // Apply the bound authorization effect in this same transaction.
  authorize(binding: Binding): Promise<void>;
};
type Store = {
  // Commit all effects together; roll back on any exception.
  transaction<T>(work: (tx: Tx) => Promise<T>): Promise<T>;
};

function digestCode(key: Buffer, id: string, code: string): Buffer {
  return createHmac("sha256", key)
    .update(JSON.stringify([id, code]))
    .digest();
}

async function verifyCode(
  store: Store,
  key: Buffer,
  id: string,
  input: unknown,
  expected: Binding, // Resolve from trusted server-side flow state.
): Promise<boolean> {
  if (typeof input !== "string" || !/^[0-9]{6}$/.test(input)) {
    return false;
  }
  return store.transaction(async (tx) => {
    const row = await tx.challengeForUpdate(id);
    if (!row || row.accountId !== expected.accountId ||
        row.flowId !== expected.flowId || row.purpose !== expected.purpose ||
        row.consumed || row.attemptsLeft <= 0 ||
        Date.now() >= row.expiresAt) {
      return false;
    }
    const candidate = digestCode(key, row.id, input);
    const matches = row.digest.length === candidate.length &&
      timingSafeEqual(row.digest, candidate);
    row.attemptsLeft -= 1;
    if (matches) row.consumed = true;
    await tx.save(row);
    if (matches) await tx.authorize(expected);
    return matches;
  });
}
```

At challenge creation, compute the stored digest with the same function. Supply the key from secret management. The handler must also validate and bound the challenge identifier, enforce request limits, and verify that the pending flow remains valid. If a flow can have multiple challenges, the authorization operation must prevent a second challenge from granting the same transition again.

The constant-time comparison is only one small part of the design. The Node.js crypto documentation explicitly warns that surrounding code can still introduce timing leaks. Use a generic public failure response for invalid, expired, exhausted, or consumed challenges; keep diagnostic reasons in protected operational telemetry. A database failure should fail the request without granting access.

Ship weekly, but give this boundary a small, deliberate test set before deployment: a leading-zero code, acceptance just before expiry, rejection exactly at expiry, exhausted attempts, mismatched purposes, and two concurrent submissions of the same correct code. Exactly one concurrent submission should authorize the action. Also test a failure inside `authorize`: consumption and authorization must both roll back. These are behavioral checks against the real storage adapter, where an in-memory mock cannot prove locking semantics.

Keep deployment changes compatible with outstanding challenges or explicitly expire them. Monitor verification outcomes, lock contention, expired-message attempts, and authorization failures without recording OTPs, reset links, or message bodies. Delivery telemetry is useful for diagnosing arrival problems; it is not authentication evidence. SPF concerns authorization of email senders, not whether an OTP belongs to the current pending login.

## When delegated verification earns its integration cost

Delegation is the stronger choice when the application lacks suitable transactional storage, when multiple channels require a lifecycle the team cannot responsibly maintain, or when challenge operations repeatedly displace product work. Evaluate the documented verification semantics and the handling of uncertain responses before counting the integration as finished. Keep delivery status separate from verification status.

The trade-off is another service boundary in the authorization path. Define what a timeout means, how an operation can be reconciled, and how a verified result is prevented from issuing duplicate local grants. Compare total maintenance effort and incident responsibility, not message unit prices.

For the marketplace's short-expiry reset, choose the smallest integration that preserves account binding, purpose isolation, server expiry, and single use. Then keep the login second-factor policy explicit. A shared input component is convenient; shared authorization semantics need a much stronger justification.

## References

- OWASP Forgot Password Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
- OWASP Multifactor Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html
- NIST Digital Identity Guidelines, Authentication and Authenticator Management: https://pages.nist.gov/800-63-4/sp800-63b.html
- Node.js Crypto API, including timingSafeEqual and randomInt: https://nodejs.org/api/crypto.html
- RFC 6238, TOTP: Time-Based One-Time Password Algorithm: https://datatracker.ietf.org/doc/html/rfc6238
- RFC 7208, Sender Policy Framework: https://datatracker.ietf.org/doc/html/rfc7208
