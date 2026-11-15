# 5 Template Decisions for Seller Email and SMS Notification APIs — A Build Log

Short answer: Set up seller notifications in Node.js by keeping the order event and template versions in your application, then dispatching email and SMS through separate channel adapters. For a media marketplace, put the purchased asset and order reference in the email; keep the SMS brief. Choose who owns the wording before choosing who sends it.

Ship weekly. Outsource the undifferentiated. A solo founder's revenue-per-hour calculation should include the time spent changing seller-facing copy, reconciling delivery attempts, and maintaining credentials. Sending a request is the small part.

This build note follows a proposed workflow: a new media order triggers a seller alert, while the same application can turn account usage into a PDF for a later usage statement. Those are different messages. They share a template ownership decision and a backend integration.

## 1. How should an email and SMS notification system own its templates?

Start with an application-owned template registry. Give each release a version, such as `seller-order-v3`, and keep its email subject, email body, and SMS text together. That identifier is an application convention, not a provider field. For the illustrative order `media-1042`, a test fixture can contain the seller reference, purchased asset title, and order reference. Render the two channel outputs from the same fixture before changing production copy.

Own the words.

The constraint that changes the choice is editorial access. If the founder edits every message, templates beside the application code make review and release coordination straightforward. If someone else must revise copy without a deployment, a hosted editor may justify moving that responsibility outside the repository. That decision also needs an approval rule: a copy edit must not silently change the meaning of an order alert. Neither arrangement removes the need to check that the correct seller receives the correct order. Keep the usage statement separate, too. Its recipient, data source, and reason to send differ from an order alert, even if both eventually become email.

Don't share a template merely to avoid creating another file.

## 2. Compare the work each option leaves with you

Use template ownership as the comparison axis. The alternatives below describe integration responsibilities, not a delivery benchmark.

| Option | Where the template work lives | Boundary to accept |
| --- | --- | --- |
| Amazon SES with application-rendered messages | Your application owns the order fixture and rendered email | Select and integrate an SMS service separately |
| Twilio SMS with a separate email sender | Your application coordinates the SMS copy with the email version | Two channel integrations still need one order-level decision |
| Stripe metering, Puppeteer, and SES | Your code turns metering data into browser-rendered documents and email | You own the data-to-document-to-message glue |
| A combined backend API | Your application can retain its templates while sharing backend credentials | Channel behavior and document generation still need explicit validation |

An application already using SES has a reason to keep that email integration. A product relying on Twilio has a reason to reuse its SMS integration. Puppeteer is a reasonable document-rendering choice when controlling a browser-rendered layout matters enough to maintain the rendering process. None of these choices makes the seller's notification policy automatic.

Infrai fits the combined option when one key and one bill reduce administrative work, and one REST API with no SDK to install lets account usage and PDF generation share the same HTTP client. That keeps a document step from introducing another client library into the weekly release. The trade-off is one vendor to trust, one bill, and one outage surface.

Count the alternative honestly. Stripe and AWS SES require 2 service accounts and their respective credential sets. Puppeteer is a software library, so it adds no service signup or vendor API credential by itself. Adding Twilio for SMS introduces another service account and credential set. The glue remains yours: read usage, format it, render a document, associate it with the intended seller, and construct the outgoing message. Existing integrations and document layout requirements can justify that work.

## 3. Build the smallest usage-to-document handoff

The seller alert establishes the template boundary. A usage statement exercises the data boundary: account output must become document input without being mistaken for order data. This TypeScript example makes 2 backend calls and prints the PDF generation response. It doesn't assume a particular download field.

Supply `PDF_REQUEST_JSON` as a valid PDF-generation request from the current request schema, with `__USAGE_JSON__` inside its supported document-content string. The program substitutes escaped usage data into that string. Set `BACKEND_BASE_URL` to the service's versioned API root and `INFRAI_API_KEY` to its server-side key. Run the saved file with a TypeScript-capable Node.js setup. The request template is configuration: its field names must come from the schema, rather than an invented payload in a tutorial.

```ts
import { createHash } from "node:crypto";

function required(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
}

const base = required("BACKEND_BASE_URL").replace(/\/$/, "");
const key = required("INFRAI_API_KEY");
const sleep = (ms: number) => new Promise(resolve => setTimeout(resolve, ms));

async function request(
  path: string,
  method: "GET" | "POST",
  body?: string,
  idempotencyKey?: string,
): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const headers: Record<string, string> = {
      Authorization: `Bearer ${key}`,
    };
    if (body !== undefined) headers["Content-Type"] = "application/json";
    if (idempotencyKey) headers["Idempotency-Key"] = idempotencyKey;
    const response = await fetch(`${base}${path}`, { method, headers, body });
    const text = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const advised = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await sleep(Math.max(500 * 2 ** attempt, advised));
      continue;
    }
    if (!response.ok) throw new Error(`${method} ${path}: ${response.status} ${text}`);
    return text ? JSON.parse(text) : null;
  }
  throw new Error("Retry budget exhausted");
}

function escapeHtml(value: string): string {
  const replacements: Record<string, string> = {
    "&": "&amp;", "<": "&lt;", ">": "&gt;",
    '"': "&quot;", "'": "&#39;",
  };
  return value.replace(/[&<>"']/g, char => replacements[char]);
}

async function main(): Promise<void> {
  const template = JSON.parse(required("PDF_REQUEST_JSON"));
  const usage = await request("/account/usage", "GET");
  let replaced = false;
  const body = JSON.stringify(template, (_name, value: unknown) => {
    if (typeof value !== "string" || !value.includes("__USAGE_JSON__")) return value;
    replaced = true;
    return value.replaceAll("__USAGE_JSON__", escapeHtml(JSON.stringify(usage, null, 2)));
  });
  if (!replaced) throw new Error("PDF request needs a __USAGE_JSON__ marker");
  const digest = createHash("sha256").update(body).digest("hex");
  const pdf = await request("/pdf/generate", "POST", body, `usage-pdf-${digest}`);
  console.log(JSON.stringify(pdf, null, 2));
}

main().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

Both requests use the same base URL and bearer key. Bounded backoff honors `Retry-After`, and every retry of the document write carries the same content-derived idempotency key. Persist the input snapshot and key if a job must survive a process restart; fetching fresh usage can produce a different document and therefore a different key. The platform's default deduplication window is 24 hours. Permanent business deduplication belongs in the application.

For the order alert, render the application-owned email and SMS templates, then send each through its channel adapter using that channel's current request schema. Store the order reference, template version, and returned provider reference together. Check the response before recording acceptance. Keep accepted, delivered, and seller action as separate states: an accepted send doesn't establish that the seller read the message.

The sample stops at document generation. Attaching or linking its result and dispatching messages require the corresponding request and response schemas. Guessing those fields would hide the very boundary this example is meant to expose.

## 4. Keep order urgency separate from channel tracking

Use email for the order detail and SMS for the short prompt to inspect it. Decide explicitly whether the marketplace sends both immediately or sends SMS after a business deadline.

The combined email and SMS namespaces expose event tracking through polling. That limits how quickly a cross-channel policy can react to delivery changes. Set a polling schedule against the seller workflow's tolerance and keep it separate from sending. Keep scheduled email decisions in the application until dispatch if the business needs to retract them. A requirement for SMTP relay or voice, WhatsApp, or RCS needs another choice. SMS geographic restrictions and per-country spending cutoffs need business-layer controls, too. These are selection criteria, not details to discover after choosing a vendor.

Account usage isn't automatically seller attribution. Without a supported allocation dimension, maintain that mapping in the application rather than labeling an account summary as a seller-level cost report.

## 5. What would change at scale

Move the order event into durable background work, record email and SMS attempts separately, and deduplicate each channel against the order plus template version. A worker restart must not turn an accepted email into another seller alert.

Then follow the bottleneck. If copy changes consume founder time, improve template preview and approval. If document layouts consume it, invest in rendering control. If channel coordination consumes it, improve the delivery ledger and polling policy. Revenue per hour gives these tasks a common unit: time taken away from shipping the product. Keep template fixtures small enough to review with a weekly release, even after the worker becomes more elaborate.

Keep the decision reversible.

Application-owned template versions and explicit channel adapters let you retain SES or Twilio where they fit while using a shared backend for the usage-to-document seam. The useful outcome is a seller who gets the right order message and a founder who can still ship weekly.

## References

Primary sources for the alternative components and sender authentication:

- [Amazon SES documentation](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html)
- [Twilio Messaging documentation](https://www.twilio.com/docs/messaging)
- [Stripe usage-based billing documentation](https://docs.stripe.com/billing/subscriptions/usage-based)
- [Puppeteer documentation](https://pptr.dev/)
- [RFC 7208, Sender Policy Framework](https://datatracker.ietf.org/doc/html/rfc7208)

## Further reading

For the template decision, start with the component you already operate:

- Email integration: https://docs.aws.amazon.com/ses/latest/dg/Welcome.html
- SMS integration: https://www.twilio.com/docs/messaging
- Document rendering: https://pptr.dev/
