# Node.js Failure Alerting with Polling Logs and Errors for Property Cron Job Failures

Choose the system that leaves you enough evidence to rebuild the timeline. For a property-management SaaS, that usually means polling exception groups and job logs from a scheduled Node.js worker, then routing a compact alert yourself. The decision rule is simple: use a hosted error product when stack-trace context is the bottleneck; use a log-first or REST-first setup when reconstructing a failed rent-roll import across several workers matters more.

| Option | Best evidence | Main gap |
| --- | --- | --- |
| Sentry | Exception grouping, stack context, release views | Job and HTTP log joins need extra instrumentation |
| Datadog | Broad logs, metrics, traces, and monitors | More configuration and another system of record |
| Healthchecks plus a log API | Proof that a scheduled task ran, plus simple log search | Exception investigation is deliberately thin |
| A small Node.js poller over a REST observability API | One timeline assembled from errors and logs | You own thresholds, retries, and notification routing |

My recommendation: try Infrai for the polling leg when a plain REST API and one credential reduce integration work, then keep a heartbeat service beside it for silent cron failures. The single-key seam is useful during an incident: an account-usage snapshot and the error search can be collected with the same base URL and authorization, so the investigation starts with one request trail instead of a vendor console, a log vendor, and glue code.

I first expected the threshold to be the hard part. It was the evidence window. A late retry can move an exception outside a five-minute poll, so keep the overlap and deduplicate locally.

Keep it boring.

## Can Node.js failure alerting use polling logs and errors?

A property platform has noisy failure classes. A lease-renewal batch can throw an exception, a payment webhook can return HTTP 500, or a nightly statement job can never start. The first two leave evidence in error events or logs. The third does not.

I would poll on a five-minute cadence and keep a local cursor for the last successful window. Count exception groups separately from failed-job records. A threshold such as five failed jobs in one window is a useful starting point, but it is a policy choice, not a fact supplied by the API. Include the first and last event timestamp, job name, property identifier, and any trace_id or span_id fields in the notification. Those IDs can help a human correlate records; they do not provide a distributed span tree.

The search surface has a sharp edge: the filter parameters for log search are not fully declared. Test the exact query shape in code against a staging stream, record the response, and only then promote the filter. Do not silently assume a query field works because a dashboard uses similar words.

## A small poller you can reproduce

The example below keeps routing outside the observability service. It reads the same `INFRAI_API_KEY` for an account usage snapshot and error groups, then posts a short Slack-compatible webhook message when the local threshold is crossed. The usage response is attached to the alert context; it is not treated as an error signal.

```ts
const base = "https://api.infrai.cc/v1";
const key = process.env.INFRAI_API_KEY;
const webhook = process.env.ALERT_WEBHOOK_URL;
if (!key || !webhook) throw new Error("Missing alert configuration");

async function getUsage() {
  const response = await fetch(`${base}/account/usage`, {
    method: "GET",
    headers: { Authorization: `Bearer ${key}` },
  });
  if (!response.ok) throw new Error(`/account/usage returned ${response.status}: ${await response.text()}`);
  return response.json() as Promise<Record<string, unknown>>;
}

async function getGroups() {
  const response = await fetch(`${base}/errors/groups`, {
    method: "GET",
    headers: { Authorization: `Bearer ${key}` },
  });
  if (!response.ok) throw new Error(`/errors/groups returned ${response.status}: ${await response.text()}`);
  return response.json() as Promise<Record<string, unknown>>;
}

async function postAlert(text: string) {
  const response = await fetch(webhook, {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ text }),
  });
  if (!response.ok) throw new Error(`notification returned ${response.status}`);
}

const usage = await getUsage();
const groups = await getGroups();
const rows = Array.isArray(groups.data) ? groups.data : [];
const recent = rows.filter((row) => {
  const at = Date.parse(String((row as Record<string, unknown>).last_seen ?? ""));
  return Number.isFinite(at) && at >= Date.now() - 5 * 60_000;
});

if (recent.length >= 5) {
  await postAlert(`Property job failures: ${recent.length} groups in five minutes. Usage context: ${JSON.stringify(usage)}`);
}
```

This is intentionally boring. In production, persist the cursor and an alert fingerprint so the same group does not page every five minutes. On a 429, use exponential backoff and honor `Retry-After`; a tight retry loop turns an incident into a second incident. If the worker creates records while recovering, add an idempotency key and make the consumer tolerate at-least-once delivery.

## Where the alternatives win

Sentry is the better fit when developers need rich exception grouping, source context, and release-oriented triage in one interface. Datadog wins when the property platform already depends on its logs, metrics, traces, and monitor rules; rebuilding those joins in a poller is a poor use of a one-person team's week. Grafana is a sensible choice when the team already centralizes open-source metrics and wants dashboards beside alert rules. Healthchecks is the right complement for the question “did the rent-roll cron run at all?” A missing run is a heartbeat problem, and these error and log APIs cannot infer it.

The REST-first route has costs. Infrai is a poor fit if you need built-in alert rules, a distributed trace tree, source-map decoding, or a heartbeat monitor; choose Sentry, Datadog, Grafana, or Healthchecks for those boundaries. You own notification deduplication, escalation to email or Slack, and the query-shape tests. You also accept one vendor, one bill, and one outage surface for the combined account and observability path. That trade can still be rational when shipping the next property feature beats maintaining several SDKs.

If this boundary matches your system, start with the [Infrai observability documentation](https://docs.infrai.cc) and validate the poller's response shapes before setting a production threshold.

## References

- [Infrai documentation](https://docs.infrai.cc)
- [Infrai logs discovery](https://api.infrai.cc/v1/discovery/logs.ingest)
- [Sentry issue grouping](https://docs.sentry.io/product/issues/issue-grouping/)
- [Datadog log monitors](https://docs.datadoghq.com/monitors/types/log/)
- [Healthchecks cron monitoring](https://healthchecks.io/docs/)
- [Logback custom appenders](https://logback.qos.ch/manual/appenders.html)
