# Feature Flag Kill Switch Incident Response With 2 Education Cost Ledgers

| Choice | Use it when | Cost attribution consequence |
| --- | --- | --- |
| Runtime kill switch with a decision record | An education experiment must stop admitting work while its tenant cohorts remain comparable | Separate experiment attempts from fallback work |
| Deployment configuration switch | Waiting for a deployment is acceptable | Reconstruct the boundary from deployment and execution records |

TL;DR: Choose a runtime feature flag kill switch for emergency shutdown of an education experiment. Keep its API small: publish an authenticated stop decision, evaluate it before admitting work, and record the decision revision alongside each attempt. Use 2 logical cost ledgers, one for experiment work and one for fallback work. Compare tenant cohorts using both. A disabled flag alone doesn't prove that spending stopped.

This note proposes that design for a one-person education SaaS comparing an experimental lesson generator across tenant cohorts. The objective is to disable a broken feature quickly while preserving enough evidence to explain the cost difference between cohorts. No shutdown latency is assumed; measure it in the deployed system.

## How should a feature flag kill switch handle incident response?

Stop new experimental work first.

Fast production incident response needs a defined stopping point. For a Node.js worker, evaluate the rollout toggle before starting each expensive attempt, including retries.

Define the boundary as admission to an expensive operation, including admission by a background worker. The feature can disappear from the interface while queued tasks continue to generate lessons, retry failures, or invoke the fallback. That is the specific trap this design guards against: the screen looks quiet, but the experiment ledger keeps growing. Put the same gate in every entry path that can admit the work, then check it again before a retry.

For this design, a global stop overrides every tenant assignment. A tenant stop overrides that tenant's experiment assignment. The control cohort takes the established lesson path. A treatment assignment can reach the experimental generator only when neither stop applies and the decision is fresh enough for the application's chosen validity window. These are proposed precedence rules, not assumptions about a flag service.

Already admitted work needs a separate policy. If an operation cannot be canceled safely, let it finish and attribute its cost to the revision that admitted it. If cancellation is supported by the operation, record the request and its observed outcome separately. Calling a stop endpoint should never be reported as proof that all existing work was canceled. Verify the outcome.

Keep the shutdown path short: an authenticated mutation that sets a stop, a durable revision, and an acknowledgement of the stored state. Observation of that revision by workers is a different event. Protect stop removal too; retries of a stop request should preserve the stopped state, while resuming an experiment should require an explicit action.

## Criterion one is an observable admission boundary

The useful incident interval runs from acceptance of the stop to the last new experiment admission. Record those events so the interval can be measured. A polling interval or cache setting by itself cannot establish the result, because a delayed worker might still be holding an earlier decision. Measure actual admissions.

Give each decision a revision and a validity deadline. In the proposed policy, an unavailable or expired decision takes the established lesson path. That trades experiment availability for a bounded permission to start new work. Choose the validity window from the amount of stale experimental work the application can tolerate, and test the choice under delayed updates. A stop should take precedence even if the rest of the snapshot is expired.

A fallback can fail.

Give it its own failure alert, admission limit, and retry policy. Otherwise an automated shutdown could push all traffic into a path that cannot absorb it. Alert on experiment failures with a denominator, such as failed attempts divided by admitted attempts over a defined window; keep the threshold a documented application choice. Low-volume cohorts need explicit handling because a single failure can dominate their rate. An alert should carry the cohort, decision revision, and recent admission count so the operator can decide what to stop.

For a solo operator who needs to ship weekly, the revenue-per-hour question is whether another control makes the incident decision easier. A revision, an admission boundary, and a tested fallback earn their upkeep here. A general-purpose targeting language would need a separate justification. Outsource the undifferentiated storage and delivery work where appropriate, while keeping the precedence rules and acceptance tests under application control.

## Criterion two is cost attribution that survives the stop

Keep assignment separate from execution. Preserve both fields.

A treatment tenant remains assigned to treatment even when the stop sends its next request through the established path. Reclassifying that tenant as control would hide the interruption inside the comparison. Record the assignment, actual execution path, and decision revision as distinct fields.

The 2 ledgers are logical categories, not a requirement for separate databases. The experiment ledger records experimental attempts, including failed and retried attempts. The fallback ledger records established-path attempts, including those triggered by a stopped experiment. Preserve a work identifier and an attempt identifier so that repeated delivery of one accounting event can be deduplicated without deleting the cost of a real retry. Attribute an attempt to the decision that admitted it, even if its accounting event arrives after shutdown. For an illustrative test, create 3 attempts for one lesson request: an experiment attempt, its retry, and a fallback attempt after the stop. The experiment ledger should contain 2 attempts and the fallback ledger 1. Deliver the retry's accounting event twice and verify that those counts stay unchanged. This fixture tests attribution and duplicate delivery without pretending to measure production performance.

Consider an illustrative fixture, not measured traffic: tenant school-a is assigned to treatment, while school-b is assigned to control. Both execute the established path after a global stop. Their execution paths now match, but their assignments do not. A report should expose that interruption and separate pre-stop experiment work from post-stop fallback work. Comparing totals without an activity denominator could instead describe different lesson volumes.

Record usage units before converting them to money. When a cost mapping is available, attach its version and distinguish direct charges from allocated shared costs; don't silently count an unpriced event as zero. For cohort comparison, choose a common denominator such as completed lesson requests and show failed attempts beside it. This makes the trade-off visible: treatment may consume work without producing a completed lesson. A cheap-looking success-only report would miss that work.

Minimize the retained data. The accounting record usually needs a tenant key, assignment, revision, execution path, attempt identity, and usage quantities; this design does not need student names or lesson text. GDPR Article 17 establishes a right to erasure under specified conditions and includes exceptions. It does not supply a universal retention period for these records. Review identifiability, deletion requirements, and any lawful retention obligations before choosing what survives in an aggregate.

## One admission function for requests and workers

The following TypeScript example implements only the decision boundary. Its labels and identifiers are illustrative. The caller supplies a snapshot from its control plane and invokes this function immediately before admitting an attempt; the example does not implement delivery, authentication, cancellation, or accounting persistence.

```ts
type Snapshot = {
  revision: string;
  validUntilMs: number;
  globalStop: boolean;
  stoppedTenants: ReadonlySet<string>;
};

type Assignment = "control" | "treatment";
type Reason = "stopped" | "unavailable" | "control" | "enabled";

type Decision = {
  tenantKey: string;
  assignment: Assignment;
  revision: string | null;
  path: "experiment" | "fallback";
  reason: Reason;
};

function admit(
  tenantKey: string,
  assignment: Assignment,
  snapshot: Snapshot | null,
  nowMs: number,
): Decision {
  let reason: Reason;
  if (snapshot?.globalStop || snapshot?.stoppedTenants.has(tenantKey)) {
    reason = "stopped";
  } else if (
    !snapshot ||
    !Number.isFinite(snapshot.validUntilMs) ||
    !Number.isFinite(nowMs) ||
    nowMs >= snapshot.validUntilMs
  ) {
    reason = "unavailable";
  } else {
    reason = assignment === "control" ? "control" : "enabled";
  }

  return {
    tenantKey,
    assignment,
    revision: snapshot?.revision ?? null,
    path: reason === "enabled" ? "experiment" : "fallback",
    reason,
  };
}
```

Persist the resulting decision with the attempt record before starting expensive work. If that record cannot be written, the proposed policy is to reject admission rather than create unattributed work. This adds a dependency on accounting storage. That is a real availability trade-off, and it belongs in the service's acceptance criteria.

Test behavior across the boundary: an enabled treatment request, a control request, a tenant stop, a global stop, and an expired or missing snapshot. Then test a queued retry after the stop and a duplicate accounting event after an attempt completes. The first should receive a fresh admission decision; the second should not create another charge record. Include a delayed worker in the shutdown drill and measure its last experimental admission.

Deploy the gate to every execution path before enabling the experiment.

During an incident, publish the stop, verify which workers observed its revision, and watch admissions as well as failures. Leave the stop active until the cause is addressed and the fallback has been checked. Resume with an explicit cohort choice so that recovery does not silently restart the entire experiment.

## When deployment configuration is the better choice

Use the runner-up when the feature is evaluated only at startup, deployments are the accepted shutdown mechanism, and waiting for that deployment meets the incident requirement. It reduces the runtime control machinery to maintain. Keep the assignment and attempt records anyway; changing configuration does not explain which queued work actually ran.

Choose the smallest mechanism that can demonstrate both shutdown and attribution. For this education experiment, that means proving where new work stopped and accounting for what still ran. Keep the operational drill small enough to repeat while shipping weekly.

## References

The admission policy, illustrative cohort fixture, and code above are proposed application design choices. The legal reference supports only the discussion of erasure conditions and exceptions.

## Further reading

- GDPR Article 17, right to erasure and its conditions and exceptions: https://gdpr-info.eu/art-17-gdpr/
