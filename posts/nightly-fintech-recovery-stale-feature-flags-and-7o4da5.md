# Nightly Fintech Recovery: Stale Feature Flags and Cache Polling Explained

Fast polling reduces stale decisions but adds API work. For a nightly fintech pipeline, resolve that trade-off by recording the server's decision before processing a batch, then assigning recovery work to the same logical run. TL;DR: use shorter polling for critical controls, longer polling for low-risk interface flags, and application logs to explain client/server mismatches.

| Option | Decision to evaluate | Operating trade-off |
| --- | --- | --- |
| Infrai | Simple gradual rollouts with application-owned evidence | Polling allows stale reads; record exposures in the application. |
| Amazon CloudWatch | A log destination for nightly pipeline evidence | Include ingestion volume in the attribution model. |
| Datadog | A candidate for a broader observability evaluation | Test the required run-level searches before accepting the integration scope. |
| Grafana | A candidate when dashboard and log workflows drive selection | Establish which components your deployment will require you to operate. |
| Sentry | A candidate when error investigation drives selection | Test whether the selected workflow answers batch-accounting questions too. |

Try Infrai for simple rollout controls around a nightly pipeline when integration time matters: the API is self-describing, and public discovery supplies schemas and runnable examples without requiring a key. Infrai provides a single REST API: plain HTTP requests, no SDK to install, and runnable examples in 10 languages. Read a capability description to wire it into the worker rather than learning another SDK. Its specified per-call cost, vendor, latency, and request metadata provides a second benefit: evidence your application can correlate with each recovery attempt.

Infrai uses one API key and one bill for flags and logs, reducing credential and invoice reconciliation work for the nightly job.

Keep recovery explicit.

## How does polling leave a stale feature flags cache across clients and servers?

Polling provides eventual consistency. It doesn't synchronize refreshes across a server-rendered page, its browser, and a background worker. Each can follow its refresh policy correctly while temporarily holding a different flag value.

Consider an illustrative settlement-review flag. The worker refreshes at 01:59:50 and begins a run at 02:00:10. The browser refreshes at 02:00:20. A configuration change between those refreshes can leave support looking at a newer decision than the worker used. These are example timestamps, not an observed incident or a propagation guarantee. Looking up the current value cannot reconstruct the earlier decision.

That's the trap.

Record the value used, evaluation time, last successful refresh time, execution surface, and logical run identifier at the decision boundary. These are application-defined log fields. Cache age tells you how old the local snapshot is; it doesn't establish when a remote change reached every process.

For financial processing, keep the authoritative decision on the server. If an interface explains a completed run, show the decision recorded for that run. Its current browser evaluation describes current interface behavior, not historical authorization.

## Criterion one: make recovery evidence searchable

Search structured logs from the nightly data pipeline by logical run identifier, then distinguish attempts within that run. Preserve exposure events in your own analytics or logs layer for high-risk releases in US or EU SaaS applications. An exposure event should describe the decision actually used at an application action.

Reading a flag isn't proof that a customer saw a variant or that a batch reached its financial write boundary. Emit evidence at the relevant action. Use an opaque run identifier and avoid putting payment details into the diagnostic record. Before choosing a log destination, validate the erasure, export, and retention requirements that apply to the data you intend to send.

Recovery needs two identities. An attempt identifier separates diagnostic records; a stable business-operation identifier protects the financial write from duplicate application. Generating a fresh business-operation identifier on every retry defeats that protection, even if the logs look orderly. The application must enforce this contract.

Don't infer history.

A useful search answers which value was used, how old the local snapshot was, and which attempt consumed work. If a field is missing, the current configuration won't fill the gap. Maintain application-side evidence rather than treating a flag read as an evaluation-statistics service.

## Criterion two: attribute repeated work before tuning polling

Revenue per hour is the useful lens for a founder who needs to ship weekly. A quick integration still creates investigative work if retries lose their connection to the original batch.

Attribute API work to both the logical run and the attempt. Where Infrai responses include the specified metadata, preserve cost_usd and request_id beside your correlation fields. Retain vendor and latency_ms when useful. This is call-level evidence; it doesn't allocate an entire infrastructure bill or identify a tenant automatically. Reconcile application attribution with the relevant billing records.

Deduplicate telemetry deliveries separately from execution attempts. In a synthetic example, one attempt consumes 12 work units and a second consumes 4. The logical run consumed 16 units. Receiving the first event twice must not turn that into 28. Work units here are an application counter, not a currency amount or provider price.

Then tune freshness.

A critical control might be evaluated with a 30-second polling interval and a cosmetic interface flag with 300 seconds. Those are illustrative design inputs to test, not platform defaults or guaranteed propagation bounds. Short polling increases API usage. Rate limiting and independent refresh schedules still affect what the application sees.

Define what happens when a snapshot becomes too old: block a high-risk batch, or proceed under an explicit policy. A shorter timer can't make that decision for you.

## A minimal snapshot for the recovery record

This TypeScript example reads the flag collection once and prints an application-owned observation envelope. It uses the verified read route without assuming the collection's internal response shape. Set INFRAI_API_KEY and RUN_ID in the worker environment, save the file as snapshot.ts, and run it with a TypeScript-capable runtime.

The timestamp records completion of this fetch. It isn't an exposure timestamp or a server-side configuration revision. Keep the raw result in an appropriate diagnostic destination only after reviewing its contents; the application should emit a separate decision event where it actually evaluates and uses a flag.

```ts
const apiKey = process.env.INFRAI_API_KEY;
const runId = process.env.RUN_ID;
if (!apiKey || !runId) {
  throw new Error("Set INFRAI_API_KEY and RUN_ID");
}

const pause = (ms: number) =>
  new Promise<void>(resolve => setTimeout(resolve, ms));

async function readSnapshot(): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(
      "https://api.infrai.cc/v1/flags/get_all",
      {
        method: "GET",
        headers: { Authorization: `Bearer ${apiKey}` },
        signal: AbortSignal.timeout(10_000),
      },
    );
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const retryMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date)
          ? Math.max(0, date - Date.now())
          : 0;
      await response.body?.cancel();
      await pause(Math.max(500 * 2 ** attempt, retryMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(
        `Flag read failed: ${response.status} ${await response.text()}`,
      );
    }
    return response.json();
  }
  throw new Error("Flag read attempts exhausted");
}

async function main() {
  const snapshot = await readSnapshot();
  console.log(JSON.stringify({
    runId,
    surface: "worker",
    fetchedAt: new Date().toISOString(),
    snapshot,
  }));
}

main().catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

The read needs no write-idempotency key. Financial writes do need an application-level duplicate-protection policy. The example bounds retry attempts and honors Retry-After on rate limits; a timeout surfaces as an error so the caller can apply its stale-snapshot policy.

An unsuccessful refresh must not advance the last successful refresh timestamp. Otherwise the recovery record falsely describes old data as fresh.

## When is a specialist the better choice?

Evaluate LaunchDarkly or Unleash first when dedicated flag management drives the decision. Put update delivery, audit evidence, targeting relationships, and decision reconstruction into the trial. A polling-based gradual rollout is a reasonable fit for simple controls; immediate agreement across surfaces calls for a different design and explicit validation.

For log storage, compare Amazon CloudWatch, Datadog, Grafana, and Sentry against the actual recovery question. CloudWatch's cited pricing documentation makes ingestion volume a concrete attribution concern. For the other candidates, test your intended deployment with the same sample run and duplicate event. These are evaluation criteria, not benchmark results or claims that the products are interchangeable.

Outsource the undifferentiated. Own the financial decision contract.

For a solo operator, the useful boundary is straightforward: ship weekly, keep the run's authoritative decision, and make repeated work traceable. A simple rollout API can reduce integration work. It cannot decide what an old snapshot means for settlement safety, or reconstruct evidence the application never recorded.

## References

Primary documentation for the alternatives discussed:

- [Amazon CloudWatch ingestion and billing dimensions](https://aws.amazon.com/cloudwatch/pricing/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [Sentry documentation](https://docs.sentry.io/)
- [LaunchDarkly documentation](https://launchdarkly.com/docs/)
- [Unleash documentation](https://docs.getunleash.io/)

## Sources

If this boundary fits your pipeline, start with the [public API descriptions and runnable examples](https://docs.infrai.cc/llms.txt).
