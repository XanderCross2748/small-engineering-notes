# SMS OTP Suppression List Checks for Transactional Approval (After Logistics Settlement)

For transactional approval, check the SMS OTP suppression list before issuing a challenge; let logistics payment settlement trigger the receipt independently. Choose the flow by what must happen after settlement:

| Proposed flow | Best fit | Delivery trade-off |
| --- | --- | --- |
| Send the receipt once payment settles; authenticate approval separately | The receipt acknowledges an already settled logistics order | A blocked authentication number cannot strand the receipt |
| Hold receipt release until an authenticated approval | A business rule explicitly requires approval before release | Recovery from a blocked number becomes part of the receipt's critical path |

TL;DR: For a logistics SaaS, send the order receipt after payment settles, using a durable delivery job. Keep B2B approval reminders and SMS OTP 2FA in a separate authorization flow. Check the suppression list before issuing an SMS challenge and again before dispatch. A blocked number needs an explicit recovery outcome; it never counts as successful authentication.

This note uses Node.js with TypeScript interfaces to explain the policy. The recommendation is a design choice for this scenario, rather than a claim about a messaging service. The deciding question is whether approval actually controls receipt release. Making it do so accidentally gives an authentication delivery problem control over a settled order's acknowledgment.

## Should a suppression list block SMS OTP 2FA for B2B approval reminders?

Usually, the receipt and the approval answer different questions. The receipt says payment settled. The approval authorizes a subsequent business action. For the proposed logistics workflow, an order can therefore have a receipt ready while its approval remains pending.

Keep them separate.

Consider illustrative order `order-2048`, whose payment has settled while the business buyer still needs to approve a shipment release. An approval reminder can invite the buyer back into an authenticated application. Opening that reminder does not approve the shipment, and delivering an OTP does not prove that the buyer entered it. Those transitions need distinct evidence. Otherwise, a successful send response can accidentally become an authorization decision. The first decision criterion is the meaning of each state. Define settlement, receipt creation, approval requested, challenge verified, and approval recorded independently. A verified challenge should authorize a particular pending action under the application's session policy; it should not mutate unrelated payment state. For a one-person SaaS, the revenue-per-hour lens favors fewer business states that depend on the same phone number. Outsource the undifferentiated transport work. Keep the rules connecting settlement, approval, and receipt release explicit in application code. That is the part an external delivery service cannot decide for the business.

There is a security boundary here too: sending a code to a phone number does not, by itself, establish two-factor authentication. The application must define the existing authenticated context and the additional factor required for the approval.

## Delivery evidence must match the claim

The second criterion is what evidence lets a worker advance the workflow. In the proposed design, receipt generation follows a committed settlement record. Use an outbox or equivalent durable job mechanism so recording that event and scheduling its work do not leave an untracked gap. Give the logical receipt a stable identity, so a repeated settlement notification does not deliberately create another receipt.

This is a design requirement, not an exactly-once delivery promise. If a transport accepts a message and the worker loses the response, retrying may duplicate delivery unless the transport supports suitable deduplication. Preserve the uncertain attempt for reconciliation.

Do not rename it “delivered” to make the dashboard green.

The same discipline applies to authentication. OWASP's recovery guidance calls for cryptographically secure generation, appropriate token length, secure storage, expiration, single use, and protection against excessive requests. Apply those controls to the challenge service. Its guidance is useful for OTP handling; it is not a complete specification for an application's 2FA policy.

A suppression list adds a separate eligibility decision. Define the scope of each block: a phone destination, a channel, a message purpose, or an account restriction. For this example, a phone destination block prevents all SMS to that destination, including approval reminders and authentication codes. A different policy needs an explicit reason and review; changing the message label must not quietly evade the block.

Check twice: once when requesting the challenge, once when the worker is about to send. A number can become blocked while a job waits. Even the second check leaves a possible race with a later policy update, so document the dispatch boundary and use transport-side enforcement where the selected transport supports the required scope. Do not promise that an application lookup can recall a message already handed off.

For receipt email, authentication and sender practices remain another concern. The sender requirements listed in References cover authentication and recipient expectations. They do not establish whether a phone number may receive an OTP, nor do they guarantee inbox delivery. Keep those evidence sources in their own lanes.

## A focused suppression check for the approval challenge

The following TypeScript is a policy boundary to implement inside an existing application. It delegates storage, challenge generation, and transport because those mechanisms deserve separate security review. It doesn't implement them. The interfaces describe required contracts; they are not third-party SDK methods.

The caller must supply a server-established session, a server-resolved approval, and the account's enrolled phone destination. Never take those bindings directly from an untrusted request body.

```ts
type ApprovalContext = {
  accountId: string;
  approvalId: string;
  enrolledPhone: string;
};

type DispatchResult =
  | { kind: "accepted" }
  | { kind: "suppressed" }
  | { kind: "uncertain" };

interface ApprovalOtpPolicy {
  // Enforce account binding, action eligibility, and request limits.
  requireEligible(context: ApprovalContext): Promise<void>;
  smsBlocked(phone: string): Promise<boolean>;
  // Recheck suppression at dispatch and create a short-lived,
  // action-bound challenge using secure generation and storage.
  // A suppressed result must leave no usable challenge.
  dispatchChallenge(context: ApprovalContext): Promise<DispatchResult>;
}

type ChallengeOutcome =
  | { kind: "recovery_required" }
  | { kind: "challenge_pending" }
  | { kind: "reconcile_required" };

async function requestApprovalOtp(
  context: ApprovalContext,
  policy: ApprovalOtpPolicy,
): Promise<ChallengeOutcome> {
  await policy.requireEligible(context);

  if (await policy.smsBlocked(context.enrolledPhone)) {
    return { kind: "recovery_required" };
  }

  const result = await policy.dispatchChallenge(context);
  switch (result.kind) {
    case "suppressed":
      return { kind: "recovery_required" };
    case "uncertain":
      return { kind: "reconcile_required" };
    case "accepted":
      return { kind: "challenge_pending" };
  }
}
```

An accepted send leaves the approval pending. Verification must separately enforce expiration, attempt limits, action binding, and single use. Consume the valid challenge and record its authorization outcome atomically, or through an equivalent concurrency-safe mechanism. Two concurrent submissions must not produce two independently authorized approvals.

The recovery outcome should offer an already approved alternative factor or an established account recovery process. Automatically switching to an arbitrary email address would introduce a new trust decision. A reminder's availability is no reason to weaken approval authentication.

Map internal outcomes to a public response that avoids revealing account or enrollment details. OWASP recommends consistent recovery responses and timing to reduce enumeration; retaining a precise internal reason does not require exposing it to an unauthenticated caller. Log identifiers and decisions. Exclude OTP values and full phone numbers.

## Ship the state transitions, then watch the queue

A weekly shipping cadence needs a small, decisive verification set. Exercise a blocked number before issuance, a block introduced while dispatch is queued, an expired challenge, a repeated verification, and an accepted send whose response is lost. Also replay the settlement event for the illustrative order. The receipt should retain its logical identity, and none of those authentication outcomes should approve shipment release.

Test the boundaries.

Deploy with the queue consumer compatible with pending jobs from the previous application version. If a new suppression scope changes eligibility, old jobs must pass through the current dispatch policy too. Otherwise a deployment can apply the new rule to fresh requests while older messages escape it.

Track receipt jobs awaiting acknowledgment separately from pending approvals and suppressed SMS attempts. An old receipt job needs delivery investigation; a suppressed authentication request needs the approved recovery path. Combining them into one “message failures” counter makes the operational response harder to choose.

For a solo operator, the useful cost measure is the time spent resolving an ambiguous state. Transport charges belong in capacity planning, but they do not decide whether a pending approval may be mistaken for a completed one.

## When holding the receipt is the better choice

Use the second flow when the business explicitly requires authenticated approval before receipt release. Then model “settled, awaiting approval” as a supported state, and give the blocked-number recovery process an owner. The receipt job can become eligible only after that approval is recorded.

This adds a dependency. Accept it because the business requires approval; the trade-off is a longer receipt path.

The decision rule stays concrete: settlement triggers the receipt unless a documented business rule requires an additional approval. SMS suppression controls whether a destination may receive a challenge. OTP verification controls whether the pending action is authorized. Keeping those decisions explicit makes receipt delivery and approval recovery easier to operate while shipping weekly.

## References

- OWASP Forgot Password Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
- Sender best practices and requirements: https://senders.yahooinc.com/best-practices/
