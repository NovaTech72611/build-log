# Node.js API Contracts for Fintech Print Images Through Orientation Normalisation in 2026

Choose a shared orientation contract for search derivatives and print exports; choose their encoding and resolution separately. A fintech media library that auto-tags receipt images needs readable evidence for search, while its print export needs pixels that meet the destination's requirements. Sending both consumers the same small file makes bandwidth the accidental quality policy.

| Approach | Quality versus bandwidth | Suitable boundary |
| --- | --- | --- |
| Normalize orientation once, derive separate outputs | Each consumer gets its own pixel and encoding budget | Default design for searchable assets with print exports |
| Send one full-resolution normalized image everywhere | Avoids an early reduction in detail, but transfers more bytes to search | Detail-sensitive tagging whose input needs are still uncertain |
| Send one small converted image everywhere | Bounds transfers by accepting one shared quality ceiling | Collections with no higher-resolution output requirement |

TL;DR: Use an API job that preserves the source, applies orientation normalisation to decoded pixels, and creates a search derivative plus a format-converted print export. Release the print export only against an explicit destination profile. A successful conversion alone doesn't establish print readiness.

This is an information-preservation decision. The format guide in References distinguishes raster encodings, transparency support, and lossy versus lossless compression; those differences explain why a filename extension is an inadequate output contract. The workflow below is a proposed design, not a measured service comparison.

## What makes an image print ready after orientation normalisation?

The destination decides.

For this library, define a print profile before implementing the endpoint: accepted encoding, intended physical dimensions, minimum effective pixel density, transparency policy, and the color requirements supplied by the print workflow. Treat an absent requirement as a missing decision. An API shouldn't silently fill that gap with whatever its encoder happens to produce.

Keep search and print attached to the same asset revision. For example, a hypothetical library might contain a photographed receipt, a payment-terminal screenshot, and an illustration used in a merchant help article. These are examples of inputs, not evidence of a production dataset. Their tags should describe the intended upright image, and a later print export should refer to that same revision. Otherwise a corrected receipt can retain tags generated from its earlier sideways derivative.

Orientation metadata and encoded pixel arrangement are separate concerns. The CSS image-orientation reference describes orientation derived from image metadata, including rotations and flips. Use that distinction in the processing contract: the worker applies the orientation transform to pixels and writes metadata consistent with the resulting pixels. A downstream consumer must not apply the original transform again. Cover mirrored cases too; a rotate-only implementation is an incomplete interpretation of orientation.

The trap is subtle. A preview that honors metadata can look correct even when the pipeline has never normalized the underlying raster. Inspecting only that preview leaves the contract untested. Verify the exported pixels with asymmetric fixtures whose upright direction and left/right labels are unambiguous, then check the output metadata separately.

Avoid an unconditional rule to strip every metadata field. Decide which fields the output needs, including color information required by its destination, and explicitly handle orientation after the transform. Metadata removal is a policy step with consequences, not a substitute for pixel processing.

## Criterion one is the detail search is allowed to lose

Start with the retrieval task.

Auto-tagging a receipt as a receipt is a different acceptance target from assigning tags that depend on a small merchant name. Define which distinctions search must preserve before choosing a maximum input size. A derivative that meets the first target may fail the second.

Build a small labeled fixture set from assets you are permitted to process. Include rotated and mirrored examples, tiny text, thin lines, and transparent artwork. For each candidate derivative policy, record transferred bytes and whether the expected tags remain correct. Hold the tagging configuration and expected labels fixed during this comparison. Otherwise a change in the tagger can masquerade as an improvement in the image policy. Don't publish a universal quality threshold from this exercise; it establishes a boundary for this collection and task.

Keep the source.

A lossy conversion isn't a reversible archive policy. The format reference describes JPEG's lossy compression and PNG's lossless compression, but lossless encoding cannot restore detail that an earlier resize or lossy export discarded. Preserve the original bytes so a revised tagging policy or print profile can derive a new output without starting from an already reduced search copy.

For a solo SaaS, the revenue-per-hour lens is practical: how much owner time does each extra derivative policy consume, and what search outcome justifies it? Begin with one search policy and one explicit print profile. Ship weekly improvements to the acceptance set. Add another policy when a visible retrieval or export requirement demands it, rather than building a menu of encoder settings for its own sake.

## Criterion two is the bandwidth boundary around full-resolution pixels

Count transfers across the whole job: ingest, processing, tagging, export, and retries. A small search response doesn't prove a small processing workload if the tagging stage still downloads the full source on every attempt. Record bytes per stage so the quality-versus-bandwidth decision remains visible after deployment.

Place the orientation transform before derivative creation in the logical workflow. Both outputs then inherit the same interpretation of upright pixels. This ordering is a proposed contract; the processing implementation may fuse compatible operations to avoid unnecessary intermediate writes. Keep the original source separately addressable by revision, and record which policy produced each derivative.

Bound work before decoding.

Set limits for uploaded bytes and decoded dimensions, and define how to handle multi-frame inputs instead of accidentally treating a sequence as a single still. A file-size limit and a pixel-count limit protect different resource budgets. Reject an unsupported input explicitly; a file extension should never serve as proof that the worker can decode it.

For print, consider a hypothetical destination requiring 6 by 4 inches at 300 pixels per inch. The arithmetic calls for 1800 by 1200 output pixels in the intended orientation. Those numbers illustrate a profile, not a universal printing standard. Writing a density metadata field doesn't create the missing source detail, so make insufficient dimensions a visible validation result rather than a successful export with an optimistic label.

Transparency and color need the same discipline. If a chosen encoding cannot represent transparency, require an explicit background policy. If the destination requires a particular color treatment, validate that requirement with the print workflow; orientation correction and format conversion don't resolve it by themselves.

## A typed API boundary keeps those choices reviewable

The following TypeScript defines an application contract, not a library API. The injected worker owns decoding, orientation transforms, encoding, and destination validation. Search never becomes the input to print conversion.

```ts
type PrintProfile = {
  id: string;
  revision: string;
};

type AssetJob = {
  sourceRevision: string;
  sourceKey: string;
  searchPolicyRevision: string;
  printProfile: PrintProfile;
};

type PreparedAsset = {
  searchKey: string;
  printKey: string;
};

interface ImageWorker {
  // Both derivatives come from this source revision.
  // Normalize orientation before deriving either output.
  // Resolve policies by revision and validate print before returning.
  prepare(job: AssetJob): Promise<PreparedAsset>;
}

interface AssetCatalog {
  publish(input: AssetJob & PreparedAsset): Promise<void>;
}

async function prepareAsset(
  job: AssetJob,
  worker: ImageWorker,
  catalog: AssetCatalog,
): Promise<void> {
  const prepared = await worker.prepare(job);
  await catalog.publish({ ...job, ...prepared });
}
```

An implementation must enforce those interface comments. Keep print profile revisions immutable, resolve their actual settings in the worker, and refuse an unknown revision. Use a stable job identity derived from the source revision and both policy revisions. A duplicate delivery should find or reproduce the same accepted outputs; it shouldn't accumulate unrelated exports.

Publish catalog references only after both outputs meet the chosen job contract. If search availability needs to precede print, model separate states and publish each deliberately. Don't expose an incomplete print artifact through a field that callers interpret as ready. Stage outputs privately until validation completes, and clean up abandoned staged objects under an explicit retention policy.

Retries belong to the failure type. A temporary transfer failure may justify a bounded retry; an unsupported encoding or insufficient dimensions needs a changed input or policy. Record that distinction, alongside source revision, policy revisions, output dimensions, stage duration, and transferred bytes. Keep raw receipt content out of routine diagnostic logs. These records should let the operator explain why a job failed without reproducing it from memory.

## When is one full-resolution derivative the better choice?

Use the runner-up when the tagging acceptance set still depends on details that candidate small derivatives lose. Sharing a full-resolution normalized image can reduce the number of policies a lone maintainer must reason about, at the cost of sending more bytes to consumers that don't need them. It's a reasonable provisional choice for a bounded collection while the test set matures.

The main limitation of separate derivatives is operational overhead: there are two output policies to validate, retain, and reproduce. This approach is not suitable for a workflow that cannot preserve the source or identify policy revisions. The trade-off favors one full-resolution derivative until those prerequisites exist. Conversely, a single small derivative is unsuitable when the destination requires more pixels than that derivative contains. No encoding change can supply the lost evidence. For the receipt example, require both the expected upright tag and the accepted print dimensions before treating the shared asset revision as ready; passing either check alone leaves the other consumer's requirement unresolved.

It still needs a print profile.

Before changing the default, run the fixtures through the deployed worker and validate actual encoded outputs, not merely the returned object keys. Gate deployment on upright and mirrored pixel checks, expected search tags, required print dimensions, and rejected unsupported inputs. Introduce a revised policy under a new revision so rollback can select the previous artifacts without rewriting their meaning.

Outsource the undifferentiated work where the contract permits it: decoding and encoding implementations can sit behind the worker interface. Keep acceptance criteria in the application. For a one-person business, that division makes weekly shipping plausible while retaining control over the detail that search must see and the evidence that a print export is ready.

## References

- MDN image file type and format guide: https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types
- MDN image orientation and metadata behavior: https://developer.mozilla.org/en-US/docs/Web/CSS/image-orientation
- MDN image resolution and physical sizing: https://developer.mozilla.org/en-US/docs/Web/CSS/image-resolution
