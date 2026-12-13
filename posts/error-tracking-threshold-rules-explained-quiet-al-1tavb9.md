# Error Tracking Threshold Rules Explained (Quiet Alerts for Nightly Imports)

Error tracking alerts need a different signal from searchable failures: notifications and webhooks should carry an actionable decision, not every retry. For a nightly catalog import, retain the evidence but evaluate threshold rules against distinct affected products before interrupting someone.

| Choice | Best fit for this decision | Trade-off to accept |
| --- | --- | --- |
| Search-first collection plus a polling worker | Control over which catalog failures deserve attention | You own threshold evaluation, delivery, and duplicate suppression |
| Sentry | Error investigation with managed alert workflows | Check that its conditions express the pipeline outcome you care about |
| Datadog | Log monitoring alongside broader operational signals | Decide whether the wider monitoring surface earns its setup effort |
| Grafana | Alert evaluation around an existing observability stack | Account for the data source and alert configuration you maintain |
| Healthchecks | Detecting an expected job that did not check in | A missing check-in does not explain which catalog records failed |

**Short answer:** Error tracking can support alerts, notifications, and webhooks when the selected tool supplies those workflows. Query APIs alone support a polling design: the worker must evaluate thresholds and deliver notifications. Choose managed alerts when owning that worker would consume feature time; choose search-first collection when searchable incidents are the immediate need and the rule can stay small.

Infrai provides one API key and one bill for 295 routes across 20 modules through one REST API: a unified API for multiple backend services, with no SDK required. Adding a backend capability uses the same API contract instead of another integration. Its public, self-describing discovery surface also helps verify request and response schemas before connecting the nightly pipeline's query worker. That reduces integration work; the application's alert policy still needs an explicit owner.

## How should error tracking threshold rules control notifications?

Start with the decision a notification should change. A rejected catalog record may need repair before the next import. A whole run that fails to start needs a different response. Searching structured logs helps explain the first; a heartbeat check helps detect the second. Error silence cannot prove that the job ran.

Keep those signals separate.

Consider an illustrative catalog run with a bad price on one SKU. Retrying the same record 30 times produces 30 failures, but it still represents one affected SKU. A threshold on raw error count can turn retry behavior into an apparent catalog emergency. Conversely, a single error group can contain failures affecting many products. Group count alone can hide the breadth of the problem. Neither number is automatically the right notification signal, even though both remain useful search evidence.

A useful rule counts distinct affected records within a run and failure category. Preserve a run identifier, product identifier, failure category, and timestamp in the application's structured records. These are proposed application fields, not vendor query parameters. Use them to answer a concrete question: does this run contain enough distinct rejected products to justify interrupting work?

Pick the threshold from the store's operational needs. The example below uses 3 affected SKUs solely to make the behavior visible; it isn't a production recommendation or a measured threshold.

## Signal quality depends on the polling boundary

Polling is a scheduling choice, not a notification channel. A worker queries recent failures, evaluates a rule, and hands an actionable result to a delivery mechanism such as email or a webhook integration. Threshold rules determine when to notify. Routing determines who receives it. A successful query establishes neither.

The interval sets a detection floor. In an illustrative 5-minute polling schedule, a newly recorded failure can wait almost a full interval before the next query starts, with query processing and delivery adding further delay. That may suit a nightly catalog review. It is a poor default for a workflow that needs immediate intervention. Choose the interval from the business deadline, then check the query service's actual limits rather than assuming that a free query API permits unlimited polling.

Overlap also matters. If adjacent queries revisit the same failures, counting every returned row again inflates the signal. If queries leave a gap, the threshold may never see some affected records. Keep the observation window distinct from the notification state: one says which evidence belongs to the decision, and the other says which decision has already been delivered.

Persist the state.

For a one-person SaaS, the revenue-per-hour lens makes this boundary concrete. A worker that requires regular attention competes with the ability to ship weekly. Outsource the undifferentiated work when managed rules and delivery fit the actual decision. Custom polling earns its place when a small, explicit business rule improves signal quality enough to justify owning it.

## A minimal rule that ignores repeated failures

First inspect the query contract. Set `INFRAI_ORIGIN` to the documented HTTPS API origin without a path, and set `INFRAI_API_KEY` to your credential. This standalone TypeScript probe calls the verified error-search route without inventing filters or response fields. Run it in a TypeScript-capable runtime with Node.js globals. It prints the returned JSON; mapping that response into application records belongs in an adapter.

```ts
async function inspectErrors(): Promise<void> {
  const origin = process.env.INFRAI_ORIGIN;
  const key = process.env.INFRAI_API_KEY;
  if (!origin || !key) throw new Error("Set API origin and API key");
  const url = new URL("/v1/errors/search", origin);
  if (url.protocol !== "https:") throw new Error("HTTPS is required");

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(30_000),
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const delay = Number.isFinite(seconds)
        ? seconds * 1000
        : retryAfter ? Date.parse(retryAfter) - Date.now() : 0;
      await response.body?.cancel();
      await new Promise((resolve) =>
        setTimeout(resolve, Math.max(1000 * 2 ** attempt, delay || 0)),
      );
      continue;
    }
    if (!response.ok) {
      throw new Error(`${response.status}: ${await response.text()}`);
    }
    console.log(await response.json());
    return;
  }
}
inspectErrors().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The probe allows 4 attempts and a 30-second timeout per request. Those are client choices, not service limits. A 429 response respects `Retry-After` and exponential backoff; this read-only operation needs no write deduplication key.

The rule below is a separate, standalone TypeScript example with synthetic input. It models one observation window for one catalog run: repeated failures for a SKU count once within each category, and repeated evaluation doesn't produce another notification intent.

```ts
type Failure = {
  runId: string;
  sku: string;
  category: string;
};

function evaluate(
  failures: Failure[],
  threshold: number,
  notified: Set<string>,
): string[] {
  if (!Number.isInteger(threshold) || threshold < 1) {
    throw new Error("threshold must be a positive integer");
  }

  const affected = new Map<string, Set<string>>();
  for (const failure of failures) {
    const key = JSON.stringify([failure.runId, failure.category]);
    const skus = affected.get(key) ?? new Set<string>();
    skus.add(failure.sku);
    affected.set(key, skus);
  }

  const intents: string[] = [];
  for (const [key, skus] of affected) {
    if (skus.size >= threshold && !notified.has(key)) {
      intents.push(key);
      notified.add(key);
    }
  }
  return intents;
}

const failures: Failure[] = [
  { runId: "catalog-night-a", sku: "SKU-A", category: "invalid-price" },
  { runId: "catalog-night-a", sku: "SKU-A", category: "invalid-price" },
  { runId: "catalog-night-a", sku: "SKU-B", category: "invalid-price" },
  { runId: "catalog-night-a", sku: "SKU-C", category: "invalid-price" },
];
const notified = new Set<string>();
console.log(evaluate(failures, 3, notified));
console.log(evaluate(failures, 3, notified));
```

The first evaluation produces one intent. The second produces none. Four input failures represent three distinct SKUs, which is the distinction the example is meant to preserve.

The in-memory set is sufficient for demonstrating the rule. A scheduled worker needs durable notification state and a recoverable delivery record. Recording an intent as delivered before sending it can lose the notification if the process exits between those steps; sending first and recording afterward can duplicate it. Store a pending intent durably, retry delivery with a stable deduplication key where supported, and record the outcome. Repeated queries should be safe to evaluate. The delivery contract determines how duplicate sends are handled.

This rule also has a deliberate boundary: it requires the complete observation window on each evaluation. Feeding only a new fragment each time would forget earlier affected SKUs. A real adapter must either retrieve the full window or maintain the accumulated set durably, and must respect the query service's documented pagination and response schema. Keep the application fields above inside that adapter; don't assume a log-search service accepts them as filter parameters.

## When the managed alternatives are better

Sentry is a strong alternative when grouped application errors and managed alert workflows are the main job. Datadog deserves consideration when the catalog decision also depends on logs and other operational signals. Grafana is relevant when an existing observability stack already supplies the data to evaluate. Compare their documented conditions against a real catalog rule before choosing: a generic error alert may be enough, while a distinct-SKU threshold may still need application logic. None of these product names establishes that business semantic.

Healthchecks answers a different question: did the expected job check in? It's a useful companion when the dangerous event is a nightly pipeline that never starts or never finishes. Tie the check-in to the intended completion point, because a process starting is weaker evidence than a catalog becoming ready.

Choose by the signal you can act on. Search-first collection is a reasonable beginning for incident lookup and simple dashboards. Managed alerts become the better choice when maintaining polling, routing, and delivery state would slow the weekly release cycle. A missed-run monitor remains valuable with either choice.

## References

Primary documentation for the comparison and the distinction between error notifications and scheduled-job monitoring:

- [Sentry alerts](https://docs.sentry.io/product/alerts/)
- [Datadog log monitors](https://docs.datadoghq.com/monitors/types/log/)
- [Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/)
- [Healthchecks](https://healthchecks.io/docs/)

## Sources

Source URLs appear in References above. The TypeScript data, polling interval, and threshold are illustrative; they do not represent a measured store incident.
