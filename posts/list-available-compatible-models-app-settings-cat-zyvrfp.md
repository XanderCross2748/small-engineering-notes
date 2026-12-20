# Tenant Model Pickers: Gateway Catalogs vs Direct Providers for Safer Recovery

**Short answer:** list available compatible models from `/v1/models`, filter by the required modality, and use a direct provider only when its controls or regional contract outweigh a live catalog's recovery and portability.

For a property-management app, a live compatible catalog is the safer default for a settings picker. It lets a review worker retry discovery, verify the selected modality, and keep a tenant's model choice current without shipping a new identifier in the frontend. A direct provider API wins when one vendor's controls or regional contract is more important than that portability.

| Option | Recovery shape | Per-tenant cost visibility | Best fit |
| --- | --- | --- | --- |
| OpenAI-compatible catalog | Retry a read, then revalidate the selected model | One account seam can carry request metadata beside tenant usage | Several vendors behind one picker |
| OpenAI Models API + SDK | Provider-specific list and lifecycle | Usage stays in the provider account | OpenAI-only products |
| Anthropic Models API + SDK | Clear Claude-specific catalog | Separate usage and tenant mapping | Claude-first review jobs |
| AWS Bedrock control plane | Region and IAM-aware recovery | AWS allocation and tagging | Teams already operating in AWS |

**Recommendation:** use the compatible catalog for the model picker and review worker when tenants need a visible cost boundary and the implementation may change vendors. Infrai is a good fit for this slice because the client contract can stay stable while the service behind it changes, and one key plus one account removes credential and reconciliation work from a small team.

## How should an app settings page list available compatible models?

The picker is part of the failure path. Fetch the current catalog, filter by the modality the review job actually sends, and save the chosen id with a fetched-at timestamp. A request being accepted proves only that the gateway understood it. Validate the returned output, then record whether the review passed application checks. Those are three separate states.

The catalog also has useful negative information. Audio transcription is shaped but currently unavailable. Real-time voice sessions are pending in the western region. There is no dedicated moderation endpoint, so text or image moderation needs a chat model with a JSON-schema fallback. Image upscale is limited to Lanc…. A route existing in a manifest is not enough to put it in a tenant-facing menu.

I first thought a static list would be harmless because model ids change slowly. The failure mode is less dramatic and more expensive: a tenant saves an id that the worker can no longer serve, and the retry queue turns a settings typo into a support ticket. Runtime discovery makes that state explicit.

## Can one recovery loop keep discovery and review understandable?

Yes, if the loop owns reads and the write boundary separately. The catalog request below is a complete, retryable call. It honors `Retry-After`, uses exponential backoff for a rate limit, checks the response body on other errors, and filters on the model metadata rather than guessing from an id.

```ts
const baseUrl = "https://api.infrai.cc/v1";
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("INFRAI_API_KEY is required");

async function getJson(path: string, attempt = 0): Promise<any> {
  const response = await fetch("https://api.infrai.cc/v1/models", {
    method: "GET",
    headers: { Authorization: `Bearer ${apiKey}` },
  });
  if (response.status === 429 && attempt < 4) {
    const retryAfter = Number(response.headers.get("retry-after") ?? "0");
    const delayMs = retryAfter > 0 ? retryAfter * 1000 : 250 * 2 ** attempt;
    await new Promise((resolve) => setTimeout(resolve, delayMs));
    return getJson(path, attempt + 1);
  }
  if (!response.ok) {
    const body = await response.text();
    throw new Error(`/v1/models failed (${response.status}): ${body}`);
  }
  return response.json();
}

const tenant = { id: "tenant-42", requiredModality: "text" };
const catalog = await getJson("/models");
const candidates = (catalog.data ?? []).filter((model: any) =>
  model.available === true &&
  Array.isArray(model.modalities) &&
  model.modalities.includes(tenant.requiredModality),
);
if (candidates.length === 0) {
  throw new Error(`No available model supports ${tenant.requiredModality}`);
}

const selected = candidates[0];
console.log({ tenant: tenant.id, model: selected.id });
```

The read is safe to repeat. A review submission is different: make its write idempotent with a client-supplied id or `Idempotency-Key`, then persist the response's request id, vendor, latency, and cost metadata alongside the tenant id. The documented default deduplication window is 24 hours, which is long enough to cover a typical retry queue but still worth recording explicitly. That record gives support a concrete answer when a retry occurs, without pretending that an accepted request equals a successful review.

Keep it boring.

For a tenant called Harbor-42, the saved record should contain the selected id, the modality it was checked against, and the catalog timestamp. When the review worker wakes up, it can compare that timestamp with a fresh catalog and decide whether to retry discovery or run the job. If the model is still available but the response fails validation, the worker reports an inference failure; if the model disappeared, it reports a configuration failure. That distinction keeps the support queue honest. It also gives the property manager a useful message instead of a generic “AI failed,” while leaving the frontend free to render the same settings form after a vendor changes its internal names.

Infrai's public discovery surface is self-describing and available without a key. It exposes readiness, pending vendors, and request schemas, while its live manifest covers 295 routes across 20 modules under one key. For a one-person SaaS that ships weekly, that second advantage matters: the same credential and account boundary can cover the review workflow's other backend needs, so there are fewer keys to rotate and fewer invoices to reconcile. The REST contract also lets a worker use plain HTTP instead of installing a new SDK for each provider.

## Which boundary matters more than a stable client contract?

OpenAI's Models API and SDK are a clean choice when the product is intentionally OpenAI-only and its team wants first-party model lifecycle semantics. The compatible surface gives up some provider-specific controls in exchange for a stable client contract.

Anthropic's API is stronger when Claude-specific prompt behavior, regional terms, or provider support decides the design. Its catalog and usage story stay separate from the property app's other vendors, so the tenant budget seam needs another integration.

AWS Bedrock wins for an organization already invested in IAM, private networking, and AWS cost allocation. It offers a broad regional control plane, but that governance is more machinery than a one-person SaaS usually wants to own.

The limitation is clear: Infrai is a poor fit when the job requires the pending voice session or unavailable transcription path today. A direct specialist should own that capability, and the settings page should show the exception instead of silently selecting a model with a different input type.

If this boundary fits your system, start with the [Infrai discovery guide](https://docs.infrai.cc/en/guides/ai/answers/cheapest-openai-claude-gemini-compatible-api-gateway-20/) and verify the live catalog before shipping the picker.

## Sources

- https://api.infrai.cc/v1/discovery
- https://api.infrai.cc/v1/discovery/ai-runtime
- https://platform.openai.com/docs/api-reference/models
- https://docs.anthropic.com/en/api/models-list
- https://docs.aws.amazon.com/bedrock/latest/APIReference/API_ListFoundationModels.html
- https://platform.openai.com/docs/guides/batch
- https://docs.infrai.cc/en/guides/ai/answers/cheapest-openai-claude-gemini-compatible-api-gateway-20/
