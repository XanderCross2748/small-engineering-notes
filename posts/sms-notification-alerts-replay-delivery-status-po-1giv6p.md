# SMS Notification Alerts: Replay Delivery Status Polling Before Resend or Cancel

| Choice | Integration question for a weekly release | Reason to choose another option |
| --- | --- | --- |
| Twilio Programmable Messaging | Can its message lifecycle fit the recovery worker? | A dedicated messaging integration may duplicate backend integration work elsewhere. |
| Vonage SMS API | Does its delivery-receipt contract match the evidence the UI needs? | Compare receipt handling with the worker the application already operates. |
| Amazon SNS | Does the existing AWS notification setup fit individual reset attempts? | A general notification model still needs mapping to recovery state. |
| A shared backend API | Can messaging reuse the contract used for other backend capabilities? | A pull-based workflow needs a polling worker and an explicit observation budget. |

Outsourcing transport reduces integration work, while the application retains the short-lived recovery decision. Resolve that trade-off by writing the acceptance cases before wiring a provider. Short answer: for a one-person fintech SaaS, use SMS as a secondary or urgent channel, choose the integration that passes those cases with the least ongoing work, and keep expiry and abuse controls in the application. Delivery status polling, resend, cancel, rate limits, and country guardrails are parts of that acceptance contract for SMS event notification alerts.

Start with evidence.

The useful comparison is how much application behavior each option lets you keep unchanged. A send response is only one observation. The harder case is a reset message that reaches the phone after its credential expires: the delivery label may change, but the credential must stay expired.

## How should SMS event notification alerts handle delivery status polling before a reset expires?

The first decision criterion is the amount of transport-specific interpretation required to explain recovery to a user. Keep two independent facts: the reset attempt's deadline and the last observed delivery state. Collapsing them into one status makes a late delivery look like a successful recovery. It also encourages resending merely because a polling request hasn't returned.

Unknown means unknown.

Use an application record that connects the reset attempt, provider message identifier, destination country, submission time, and most recent observation time. Poll status or events to update transport labels such as sent, delivered, failed, or undeliverable. Preserve the observation alongside the mapped label. Neither provider acceptance nor delivery authorizes a password change; the reset verifier enforces the credential's own deadline.

For a concrete acceptance example, choose a 180-second reset lifetime and a 30-second per-user cooldown. These are illustrative application settings, not service guarantees or fintech compliance rules. A delivered observation at second 181 should update the transport history without making the credential usable again. A temporary polling failure at second 20 should leave the delivery outcome unresolved. It should not authorize a duplicate message. Those two cases say more about integration effort than the length of a send wrapper, because they force the adapter and the UI to agree on what they actually know.

Fitness class waitlists have the same event-notification distinction: receipt of a seat-opening alert cannot establish that the seat remains available. The fintech recovery flow uses a credential deadline instead of seat availability. Keep that business decision local in both cases.

## Count policy decisions that survive a provider change

The second criterion is the work that remains after transport is outsourced. For a founder trying to ship weekly, the revenue-per-hour question is concrete: will this integration remove another contract to maintain, or just move the same decisions into another dashboard?

Infrai offers 295 routes across 20 modules under one key, letting additional backend capabilities use the same REST contract; public discovery provides request and response schemas to check the messaging adapter before implementation. That breadth is useful when a recovery feature arrives alongside other backend work, provided a polling-based workflow fits the product.

Outsource the undifferentiated transport.

Keep per-user cooldowns, country allowlists, and country-based spend thresholds in an application transaction. Reserve the intended spend and record the cooldown together before sending. Otherwise two concurrent requests can both pass a read-only check. Store business metadata with the reset attempt so reporting can connect a message to its purpose and destination; per-call metadata and application aggregation serve different jobs. For a US/EU rollout, configure individual destination countries rather than treating “EU” as a country or a compliance certification.

The pull model also sets the scope of the integration. Plan polling for delivery events and, if inbound replies are part of the product, for STOP/help handling. Apply opt-outs to suppression before another send. If email becomes a fallback, keep recovery-code creation and verification in the application and review sender-domain requirements separately. Treat email scheduling independently from scheduled-SMS cancellation. A broader backend contract does not remove channel-specific product decisions.

## Replay the awkward sequence before connecting transport

Save this example as `recovery-replay.ts` and execute it with a TypeScript runner such as `tsx` on Node.js 22. It first replays application behavior, then reads one existing message's delivery status. Set `INFRAI_API_KEY`, `INFRAI_BASE_URL` to the deployment's verified v1 API base, and `SMS_MESSAGE_ID` to a persisted message identifier. The replay labels are application events; the status reader prints the actual response without assuming provider response fields. It doesn't send a message or create a credential.

```ts
type Delivery = "unknown" | "sent" | "delivered" |
  "failed" | "undeliverable";

type Snapshot = {
  expiresAt: number;
  delivery: Delivery;
  observedAt: number | null;
  revoked: boolean;
  suppressed: boolean;
};

type Observation =
  | { kind: "delivery"; at: number; value: Delivery }
  | { kind: "opt-out"; at: number }
  | { kind: "revoke"; at: number };

function observe(s: Snapshot, event: Observation): Snapshot {
  if (event.kind === "opt-out") {
    return { ...s, suppressed: true };
  }
  if (event.kind === "revoke") {
    return { ...s, revoked: true };
  }
  if (s.observedAt !== null && event.at <= s.observedAt) return s;
  return { ...s, delivery: event.value, observedAt: event.at };
}

function credentialActive(s: Snapshot, now: number): boolean {
  return !s.revoked && now < s.expiresAt;
}

function check(condition: boolean, message: string): void {
  if (!condition) throw new Error(message);
}

const start = Date.parse("2026-11-21T10:00:00Z");
const initial: Snapshot = {
  expiresAt: start + 180_000,
  delivery: "unknown",
  observedAt: null,
  revoked: false,
  suppressed: false,
};

const sent = observe(initial, {
  kind: "delivery", at: start + 1_000, value: "sent",
});
const late = observe(sent, {
  kind: "delivery", at: start + 181_000, value: "delivered",
});
check(late.delivery === "delivered", "Keep the delivery evidence");
check(!credentialActive(late, start + 181_000), "Reject expired reset");

const older = observe(late, {
  kind: "delivery", at: start + 2_000, value: "failed",
});
check(older.delivery === "delivered", "Ignore older observation");

const optedOut = observe(sent, { kind: "opt-out", at: start + 10_000 });
check(optedOut.suppressed, "Suppress future messages");

const revoked = observe(sent, { kind: "revoke", at: start + 15_000 });
check(!credentialActive(revoked, start + 16_000), "Keep revocation");
check(initial.delivery === "unknown", "Do not invent delivery evidence");
check(!credentialActive(initial, initial.expiresAt), "Expire at boundary");
console.log("Recovery replay passed");

async function readStatus(): Promise<unknown> {
  const apiKey = process.env.INFRAI_API_KEY;
  const baseURL = process.env.INFRAI_BASE_URL;
  const id = process.env.SMS_MESSAGE_ID;
  if (!apiKey || !baseURL || !id) {
    throw new Error("Set API key, v1 base URL, and message ID");
  }
  // GET /v1/sms/status/{id}
  const url = `${baseURL.replace(/\/$/, "")}/sms/status/${encodeURIComponent(id)}`;
  for (let retry = 0; retry < 4; retry++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });
    if (response.status === 429 && retry < 3) {
      const hint = response.headers.get("Retry-After");
      const seconds = hint === null ? NaN : Number(hint);
      const date = hint === null ? NaN : Date.parse(hint);
      const serverDelay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await response.text();
      await new Promise(resolve =>
        setTimeout(resolve, Math.max(serverDelay, 1000 * 2 ** retry)));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Status request ${response.status}: ${await response.text()}`);
    }
    return await response.json();
  }
  throw new Error("Status retry budget exhausted");
}

readStatus().then(console.log).catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

The clock values belong to the application. The adapter must attach an observation time when it records a response; this example does not assert that a provider supplies one. Serialize polling for each message so overlapping requests cannot make response arrival order look like carrier event order. The timestamp check rejects older application observations, but it does not establish a universal ordering of carrier statuses. Keep that distinction in the adapter review.

This replay checks evidence handling and deadline separation. Actual credential verification must also validate the presented credential and enforce the recovery policy. Suppression prevents subsequent messaging; it is deliberately separate from revoking a recovery attempt.

Once these cases hold, connect one-off sending and persist the returned message identifier for polling. A recoverable failure can qualify for resend only after checking expiry, suppression, cooldown, country eligibility, and available spend again. An unresolved submission calls for reconciliation before another write. Use a stable operation identifier and the documented idempotency mechanism for write retries so repeating the same operation does not create another notification.

On HTTP 429, honor `Retry-After` when present and use exponential backoff. Recheck the reset deadline after waiting. Cancel only pending scheduled SMS when the product permits stopping the alert, and revoke the application attempt separately. Cancellation cannot retract a received message. Keep the SMS copy short and deterministic; additional financial context does not help a user complete a reset.

## When the dedicated alternative earns its integration work

A shared backend contract is a reasonable default when several backend capabilities are on the near-term roadmap. A dedicated messaging service is the runner-up worth moving ahead when SMS is the only capability being added or its delivery model fits existing application machinery more directly. Compare Twilio's message-resource contract with Vonage's receipt contract against the same replay cases. Do not infer interchangeability from both services sending SMS.

An existing AWS notification setup is a reason to evaluate Amazon SNS early, since the integration question includes what the application already operates. It is not proof that its notification model is the best fit for account recovery. Review its SMS documentation against individual-attempt tracking and the required delivery evidence before deciding.

Choose from the remaining work.

For the next weekly release, the acceptance record should show a late delivery, an unresolved observation, an opt-out, a recoverable failure, and a retry that would cross expiry. Estimate the adapter and worker work needed for each option to handle those cases. That estimate keeps integration effort tied to a usable recovery flow rather than to a successful demonstration send.

## Sources

References for evaluating the candidate contracts and email fallback requirements:

- Twilio Programmable Messaging message resource: https://www.twilio.com/docs/messaging/api/message-resource
- Vonage SMS delivery receipts: https://developer.vonage.com/en/messaging/sms/guides/delivery-receipts
- Amazon SNS SMS documentation: https://docs.aws.amazon.com/sns/latest/dg/sns-mobile-phone-number-as-subscriber.html
- Google email sender guidelines: https://support.google.com/a/answer/81126
