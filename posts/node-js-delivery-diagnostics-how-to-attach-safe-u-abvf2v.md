# Node.js Delivery Diagnostics: How to Attach Safe User Metadata to Error Events

For a property management notification service, attach metadata to error events only when it changes the response to a failed delivery. Include release, environment, and an opaque request ID; leave user context out until an investigation needs it. Start with an allowlist at the event boundary.

| Choice | Useful signal | Noise and privacy trade-off |
| --- | --- | --- |
| Allowlisted delivery envelope | Release, environment, correlation ID, delivery stage, classified failure | Requires maintaining a small classification contract |
| Envelope plus pseudonymous user reference | Repeated failures affecting the same account | Adds linkability, access controls, and deletion work |
| Raw exception and notification payload | Unfiltered diagnostic context | Can expose tenant contact details and message contents |

TL;DR: Use the allowlisted envelope by default. Attach release and environment to every error event, carry an opaque request ID through delivery attempts, and add a user reference only when account-level investigation justifies it. Treat pseudonymous identifiers as potentially personal data. EU or US hosting alone does not settle GDPR obligations.

The decision is signal quality versus noise. A failed rent reminder needs a delivery-stage explanation; its text, recipient email, and apartment address usually do not help select the next operational action. For a solo founder, the useful revenue-per-hour question is how much investigation time a field removes compared with the time needed to protect and maintain it.

## 1. What metadata should we attach to error events for release and user tracking?

Start with actionability, the first decision criterion. An event should help distinguish a bad release, a transient transport problem, and a destination that needs correction. Those cases call for different responses. Mixing them into one unclassified error count makes a busy notification period look like an application regression.

Keep scope explicit.

In this proposed schema, `release` identifies the deployed build and `environment` separates production from staging. `request_id` correlates the originating notification operation across attempts. `stage` identifies submission or delivery confirmation. `failure_code` is a controlled classification, and `attempt` records the attempt number. These are design choices for this service, not a universal error-event standard.

A request ID is not a user ID. A retry should retain the operation correlation while recording a new attempt number. If tracing is also available, preserve its trace and span identifiers in separately defined fields; the W3C trace context specification defines distributed trace propagation. Do not invent a trace ID from an email address. A background delivery callback also needs its own event timing and a reliable way to connect it to the original operation. Otherwise, an old delivery failure can look like evidence against the release currently running.

Define the meaning of success before configuring alerts. Submission acceptance and confirmed delivery are different stages in this design. An error envelope alone cannot calculate a delivery failure rate: the denominator needs matching delivery-stage counts over the same interval. Keep request and user identifiers out of metric dimensions; use the event store for those lookups, and keep aggregation dimensions bounded. This preserves useful grouping without creating a separate time series for every notification.

The pitfall is concrete: grouping by recipient identity fragments one release defect into many tiny groups, while grouping every destination rejection with transport timeouts hides the difference between correcting an address and retrying a send. Group first by environment, release, stage, and classified failure. Escalate based on the affected workflow and evidence of impact. Consider a synthetic rent-reminder operation with 2 attempts: a submission timeout followed by a destination rejection. Two events do not establish two affected tenants, and neither establishes that the tenant received a message. The shared request ID connects the attempts; the stage and classification explain why they need different handling. Adding the recipient's full name would answer none of those questions.

Count operations carefully.

## 2. Decide how much linkability the investigation needs

The second criterion is whether a field exposes or links people beyond what the investigation requires. A tenant email is clearly useful to a sender, but that does not make it necessary in an error event. Keep contact details and notification bodies in the application system that needs them. Keep diagnostics narrower.

A pseudonymous user reference is the runner-up. It can answer whether one account repeatedly misses notifications when unrelated accounts receive them. It also lets someone correlate that account across events. GDPR Article 4 defines pseudonymisation; Article 5 establishes principles including data minimisation and storage limitation. Replacing an email with a stable hash does not, by itself, establish anonymity or remove the need to assess personal-data handling. Hashes of predictable identifiers can also be guessable.

For this workflow, prefer an application-issued random reference with a separately controlled lookup. Decide who can resolve it, where that mapping lives, how long both records persist, and how deletion reaches derived stores. Add the reference only after the support workflow is defined. An opaque request ID can also become personal data through a lookup, so give it the same assessment rather than treating its shape as a privacy guarantee.

Location needs a separate decision. Record a coarse processing-region label only if it helps diagnose routing or scope an incident; avoid tenant addresses and exact locations. Assess processors, support access, subprocessors, and international transfers across the whole data path. GDPR Chapter V addresses transfers to third countries. An EU storage setting cannot answer questions about access from elsewhere, and US processing is not a complete legal conclusion on its own. The relevant arrangements and applicable transfer conditions need review.

Choose retention for the investigation window you can justify. Apply it to event indexes, exports, and the lookup mapping, with backup handling documented.

A copied dataset still counts.

## 3. Implement one event boundary before shipping

The following TypeScript example is a complete, synchronous boundary with executable checks. Put it in a TypeScript module and run it with your existing TypeScript tooling. Its build identifier, request ID, taxonomy, and attempt limit are illustrative inputs. Replace the build allowlist through deployment configuration.

The boundary accepts unknown input, validates controlled values, and constructs a fresh object. It never spreads an incoming payload. That detail matters: a redaction list can miss a newly introduced field such as a notification preview, while projection leaves that field out automatically. Validation of a token's shape does not prove safe provenance; generate request IDs independently of recipient data.

```ts
type Environment = "production" | "staging";
type Stage = "submission" | "delivery_confirmation";
type FailureCode = "transport_timeout" | "destination_rejected";

type DeliveryError = {
  release: string;
  environment: Environment;
  request_id: string;
  stage: Stage;
  failure_code: FailureCode;
  attempt: number;
};

const approvedReleases = new Set(["build-a17c"]);

function projectDeliveryError(input: unknown): DeliveryError | null {
  if (typeof input !== "object" || input === null) return null;
  const raw = input as Record<string, unknown>;
  const { release, environment, request_id, stage, failure_code, attempt } = raw;

  if (typeof release !== "string" || !approvedReleases.has(release)) return null;
  if (environment !== "production" && environment !== "staging") return null;
  if (typeof request_id !== "string" || !/^[a-f0-9]{32}$/.test(request_id)) {
    return null;
  }
  if (stage !== "submission" && stage !== "delivery_confirmation") return null;
  if (failure_code !== "transport_timeout" && failure_code !== "destination_rejected") {
    return null;
  }
  if (typeof attempt !== "number" || !Number.isInteger(attempt)) return null;
  if (attempt < 1 || attempt > 10) return null;

  return { release, environment, request_id, stage, failure_code, attempt };
}

const sample = {
  release: "build-a17c",
  environment: "staging",
  request_id: "0123456789abcdef0123456789abcdef",
  stage: "submission",
  failure_code: "transport_timeout",
  attempt: 2,
  recipient_email: "tenant@example.invalid",
  notification_body: "Synthetic rent reminder",
};

const projected = projectDeliveryError(sample);
if (projected === null) throw new Error("Expected the synthetic event to pass");
const serialized = JSON.stringify(projected);
if (serialized.includes("tenant@") || serialized.includes("Synthetic rent")) {
  throw new Error("Unexpected recipient data in projected event");
}
if (projectDeliveryError({ ...sample, request_id: sample.recipient_email }) !== null) {
  throw new Error("Expected invalid request ID to be rejected");
}
if (projectDeliveryError({ ...sample, failure_code: "raw provider response" }) !== null) {
  throw new Error("Expected unclassified failure to be rejected");
}
if (projectDeliveryError({ ...sample, attempt: 0 }) !== null) {
  throw new Error("Expected invalid attempt to be rejected");
}
```

The pass condition is specific: the synthetic delivery failure survives, recipient fields disappear, and malformed correlation or classification values fail validation. The example deliberately excludes raw exception messages, stack traces, headers, and URLs. If stacks become necessary, design a separate sanitised contract and test it against representative sensitive values before collection.

Rejection must be observable too. In the calling application, increment a bounded invalid-envelope counter when this function returns `null`. Do not log the rejected object to explain the rejection; that would bypass the boundary. Translate external responses into the controlled taxonomy before projection. Keep delivery working when the diagnostic transport is unavailable, and bound any buffering so an error-reporting backlog cannot consume unlimited memory. Those are integration requirements around this function, not capabilities implemented by it.

## 4. Ship weekly, then revisit the runner-up

Roll this out in staging with synthetic reminders first. Exercise submission failure, delayed confirmation, repeated attempts, and a deliberately contaminated payload. Inspect what actually leaves the process, including automatic instrumentation and exception handlers. A carefully projected event offers little protection if another integration exports the original request body. At deployment, verify the approved release identifier and production environment label before relying on release-based comparisons.

Then ship weekly with one review question: did the collected fields change an investigation decision? If destination failures dominate, inspect the classification and denominator before adding more metadata. If release-level grouping cannot explain repeated failures for one account, the pseudonymous-user option may now justify its extra handling. A controlled lookup can then connect diagnostics to the authorised support workflow without copying tenant contact details into every event.

Outsource the undifferentiated transport and storage work where appropriate, but retain ownership of the event contract. Evaluate export controls, access, retention, and deletion against that contract. The revenue-per-hour lens favors a small schema that answers a real delivery question over a large collection nobody has time to review.

Start narrow. Expand deliberately.

## References

- GDPR, including Articles 4 and 5 and Chapter V: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- W3C Trace Context: https://www.w3.org/TR/trace-context/
- OWASP Logging Cheat Sheet, including data to exclude and verification guidance: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
- OpenTelemetry guidance on sensitive data: https://opentelemetry.io/docs/security/handling-sensitive-data/
