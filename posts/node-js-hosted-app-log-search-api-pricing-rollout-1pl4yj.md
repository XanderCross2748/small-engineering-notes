# Node.js Hosted App Log Search API: Pricing Rollout Signals for Small Business

Choose hosted app log search when a pricing rollout needs a small, repeatable investigation and nobody has time to operate the logging stack. Choose a deeper stack when the decision depends on richer queries or governance. The useful unit is an explainable checkout, not a pile of log lines.

| Option | Reason to shortlist it | Decision boundary for this rollout |
| --- | --- | --- |
| Self-hosted Grafana Loki | A Loki-style logging stack when owning infrastructure is an acceptable trade | Budget time for storage and indexing operations before calling it the low-effort choice |
| Elastic Cloud | A hosted alternative when Elastic-style search depth matters | Justify the extra search surface with a question the simpler API cannot answer |
| Amazon CloudWatch Logs | A third hosted option to evaluate for application logs | Test the same checkout investigation and examine its ingestion billing model |
| Datadog | Another candidate for the hosted log investigation exercise | Require the same cohort reconstruction before choosing a broader platform |
| A focused hosted logs API | Basic incident investigation without operating storage and indexing systems | Keep the investigation narrow; require evidence before assuming complex query behavior |

TL;DR: For a solo marketplace founder shipping a pricing rule behind a flag, start with hosted search if it can reconstruct which rule a checkout used and what happened next. Infrai fits that narrow case through one REST API for backend services, with one API key and one bill instead of separate credentials and invoices. Its public discovery provides request schemas and runnable examples, reducing guesswork in wiring the investigation. Keep Loki or Elastic Cloud on the shortlist when investigation depth becomes the deciding requirement.

## Should a small business use hosted app log search instead of self-hosted Loki?

Start with the question the flag is supposed to answer: does the new pricing rule produce acceptable checkout outcomes for the marketplace cohort receiving it? A search result containing the word “error” cannot settle that. It may represent a retry, a checkout that eventually completed, or traffic evaluated under the previous rule. The first selection criterion is whether the log evidence preserves those distinctions well enough to support a decision.

Count completed decisions.

Don't count retries.

For this note, a terminal checkout outcome means one application event emitted after the checkout attempt reaches its final state. Give that event a stable event identifier, a checkout identifier, the assigned cohort, and the rule revision actually applied. These are proposed application fields, not a vendor request schema. Recording only that a flag is enabled loses the distinction between assignment and execution: a checkout can be assigned to the rollout while still taking a different application path.

Keep the cohort definition fixed while investigating. Compare old and new rules within the same relevant marketplace segment and time window, then inspect individual failures. If one cohort contains different traffic, its rejection fraction does not establish that the rule caused the difference. Log search supports the investigation; it does not turn a rollout into a controlled experiment.

There is a practical trap here. Counting every failure line rewards verbose instrumentation with an apparently worse failure rate, and retried delivery can multiply the same outcome. A stable event identifier lets the application distinguish repeated delivery from another checkout. That detail matters more than how many search features appear on a vendor page.

The revenue-per-hour lens is straightforward: does the next hour improve the pricing decision, or merely produce more telemetry to maintain? Outsource the undifferentiated storage work when the narrower evidence is sufficient. Ship weekly, with a rollback decision someone can explain.

## Search depth has to earn its operational burden

The second criterion is how much work the evidence demands after collection. A focused hosted API is attractive for basic incident search because it removes storage and indexing operations from the founder's queue. The limitation is feature depth: Loki- and Elastic-style stacks belong in the comparison when investigations outgrow that narrower workflow. Hosting alone does not decide this; the required question does.

Use one acceptance exercise across the options in the matrix. Select a checkout, recover its applied rule and final outcome, distinguish duplicate delivery, and explain how the result was found. Then repeat for the other cohort. A product earns its place by answering that concrete question with tolerable maintenance, not by winning a list of features that this marketplace will never use. CloudWatch Logs deserves the same exercise; its ingestion billing is another operational consideration, not proof that it produces better evidence. Include Datadog in that comparison if a broader hosted platform is on the shortlist, but don't accept a generic dashboard demonstration as proof that the pricing evidence survives collection. Ask the same concrete question of every candidate and reject a result that cannot distinguish a checkout from a delivery attempt.

Inspect the denominator.

For the focused API option, keep the boundary explicit. Scope it to basic log investigation and validate the exact search contract before depending on compound filters. If the rollout needs automated paging, a distributed span tree, source-map symbolication, session replay, or heartbeat checks for silent jobs, make those separate acceptance requirements when selecting the broader toolchain. A trace identifier in a log is correlation data; it is insufficient evidence of trace-query support.

Governance can decide the choice before search convenience does. Confirm per-user deletion, bulk export or subscription delivery, and configurable retention before sending data whose lifecycle requires them. For flags, check change auditing, evaluation statistics, dependency behavior, deletion recovery, and how clients receive changes. These are selection boundaries, not assumptions to hide inside a demo. Keep personal data out of the evidence whenever the checkout decision can be explained with a narrower record; the data-minimization principle in GDPR Article 5 provides a useful constraint.

A short investigation can fit a small tool. A mandatory audit trail cannot be negotiated away by a pleasant API.

## A TypeScript example that exposes duplicate noise

Start with a read-only search smoke test. Set `LOGS_API_ORIGIN` to the service's HTTPS origin and supply `INFRAI_API_KEY` through the environment. The URL path below is the verified search route. There are no query parameters, and the response is treated as unknown JSON rather than inventing an envelope. The function retries HTTP 429 at most twice, honoring Retry-After when present; it surfaces other unsuccessful responses. It performs no writes.

```ts
async function searchLogs(): Promise<unknown> {
  const origin = process.env.LOGS_API_ORIGIN;
  const key = process.env.INFRAI_API_KEY;
  if (!origin || !key) throw new Error("Set LOGS_API_ORIGIN and INFRAI_API_KEY");
  const url = new URL("/v1/logs/search", origin);
  if (url.protocol !== "https:") throw new Error("Use an HTTPS origin");

  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      redirect: "error",
    });
    if (response.status === 429 && attempt < 2) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const deadline = retryAfter === null ? NaN : Date.parse(retryAfter);
      const instructed = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(deadline) ? Math.max(0, deadline - Date.now()) : 0;
      const delay = Math.max(instructed, 1000 * 2 ** attempt);
      await response.body?.cancel();
      await new Promise(resolve => setTimeout(resolve, delay));
      continue;
    }
    const body = await response.text();
    if (!response.ok) throw new Error(`Log search ${response.status}: ${body}`);
    return JSON.parse(body) as unknown;
  }
  throw new Error("Log search retry budget exhausted");
}

searchLogs().then(result => console.log(result)).catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

Search access isn't cohort analysis.

This runnable TypeScript example works on synthetic terminal outcomes already available to the application. It demonstrates the evidence calculation independently of any ingestion envelope or search parameters. Run it with a TypeScript runtime. The identifiers and outcomes below are illustrative test data, not a customer incident or a measured product result.

```ts
type Outcome = {
  eventId: string;
  checkoutId: string;
  cohort: "control" | "rollout";
  rule: "original" | "candidate";
  rejected: boolean;
};

const outcomes: Outcome[] = [
  { eventId: "e1", checkoutId: "c1", cohort: "control", rule: "original", rejected: false },
  { eventId: "e2", checkoutId: "c2", cohort: "control", rule: "original", rejected: false },
  { eventId: "e3", checkoutId: "c3", cohort: "rollout", rule: "candidate", rejected: true },
  { eventId: "e3", checkoutId: "c3", cohort: "rollout", rule: "candidate", rejected: true },
  { eventId: "e4", checkoutId: "c4", cohort: "rollout", rule: "candidate", rejected: false },
];

const unique = new Map<string, Outcome>();
for (const outcome of outcomes) {
  const previous = unique.get(outcome.eventId);
  if (previous && JSON.stringify(previous) !== JSON.stringify(outcome)) {
    throw new Error(`Conflicting delivery for ${outcome.eventId}`);
  }
  unique.set(outcome.eventId, outcome);
}

for (const cohort of ["control", "rollout"] as const) {
  const rows = [...unique.values()].filter(row => row.cohort === cohort);
  const rejected = rows.filter(row => row.rejected).length;
  console.log({
    cohort,
    terminalOutcomes: rows.length,
    rejected,
    rejectionFraction: rows.length ? rejected / rows.length : null,
  });
}
```

The input has 5 rows but only 4 distinct terminal events. The rollout cohort has 1 rejection in 2 outcomes. Counting its duplicate as another checkout would report 2 rejections in 3 outcomes instead. Neither result is production evidence: the sample is deliberately tiny, and the calculation assumes one terminal event per checkout attempt.

That assumption deserves enforcement in the application. Deduplicating an event identifier cannot repair an emitter that generates a new identifier on every delivery or emits multiple terminal outcomes for one attempt. Search should help inspect those records, but the logging service cannot infer the business meaning that the application omitted.

The example also leaves out timing, segment balance, missing-event detection, and statistical inference. Add those to the rollout design before treating a fraction as a release gate. Do not infer checkout success from the absence of an error log.

## When the deeper stack is the better choice

Elastic Cloud is the runner-up when the marketplace's recurring investigation requires Elastic-style search depth. Promote it to the first choice if the simple acceptance exercise repeatedly turns into a richer query requirement. Evaluate the actual queries and governance needs before committing; a hosted label alone does not establish that every requirement is covered.

Self-hosted Loki becomes more reasonable when operating the logging infrastructure is an intentional responsibility and its broader stack fits the investigation. That ownership has value, but it competes with feature work. For one person, operating storage is a product decision even when no customer ever sees it.

CloudWatch Logs remains a real alternative when its hosted logging workflow passes the same exercise. Compare the effort of answering the rollout question, handling the data lifecycle, and understanding ingestion charges. There is no supported universal price winner here.

For the narrow marketplace rollout, choose the smallest hosted search workflow that preserves trustworthy outcomes. Revisit the choice when the evidence requirement changes. A quieter dashboard is useful only if it still lets you explain why the new rule should stay enabled.

## References

- [Grafana Loki documentation](https://grafana.com/docs/loki/latest/)
- [Elastic Cloud documentation](https://www.elastic.co/guide/en/cloud/current/index.html)
- [Amazon CloudWatch Logs documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [Datadog log management documentation](https://docs.datadoghq.com/logs/)
- [Amazon CloudWatch pricing and log ingestion billing](https://aws.amazon.com/cloudwatch/pricing/)
- [GDPR Article 5, including data minimization](https://gdpr-info.eu/art-5-gdpr/)
