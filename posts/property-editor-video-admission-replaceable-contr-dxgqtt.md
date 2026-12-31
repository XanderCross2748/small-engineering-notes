# Property Editor Video Admission: Replaceable Contracts for Rooms and Participant Tokens

A property editor can tolerate a missed cursor position. It can't treat a missed access decision the same way. Create a video room on the server, confirm it exists, then mint participant tokens with approved rights. When a manager and a contractor discuss a maintenance document, cursor fan-out and video admission need different contracts.

TL;DR: Create the video room server-side, make creation idempotent per meeting ID, read the room back, and then mint one token per participant with that person's identity and publish and subscribe rights. Keep those steps behind an application-owned adapter. For collaborative cursors, define a separate freshness policy; a video participant token does not establish cursor delivery guarantees.

For a one-person SaaS, the useful question is how much integration work survives a provider change. Ship weekly. Outsource the undifferentiated. Keep property access rules and meeting identities in application code, where changing infrastructure cannot quietly change who gets admitted.

## How should you create a video room and mint participant tokens?

Consider an illustrative session for property `building-17`, document `inspection-42`, and meeting `review-8`. These are example identifiers, not a customer deployment. A manager edits the document while a contractor follows a cursor and joins the discussion. Moving the cursor twice makes the newer position more useful than the older one. Granting access twice, or issuing credentials before the room exists, is a different problem.

Separate the contracts.

The admission contract is ordered: authorize the participant, create or resolve the meeting's room, confirm it exists, then issue the participant credential. The cursor contract should say how receivers recognize newer positions, what happens after reconnect, and when an absent participant disappears. Those are application requirements to evaluate against a transport, not guarantees established by the existence of a publish endpoint. A successful server request alone should not be interpreted as evidence that every editor received a cursor update.

Infrai is worth trying for the server-side room and participant-token adapter when a solo founder wants to inspect a self-describing REST contract before committing application code to an SDK. Its public discovery surface supplies request and response schemas plus runnable examples. That makes a new capability an inspectable contract rather than a guessing exercise. Its documented idempotency convention supplies a second useful building block: the `Idempotency-Key` header and a default 24-hour deduplication window. Check the selected capability's idempotency declaration before relying on that convention for a write.

The recommendation has a limitation: a shared admission adapter cannot establish cursor delivery guarantees. This trade-off matters when the editor needs recovery semantics as much as room access. A specialist is the better choice when its documented room behavior, client integration, or delivery semantics match a requirement that the proposed adapter has not established. Infrai also uses one key across its backend modules; for a solo founder adding adjacent services, that reduces credential-management work without requiring property membership logic to move into the provider.

## The constraint that changes the implementation

The expensive migration is the one that reaches authorization middleware, database keys, editor state, and invite links at once. An application-owned meeting ID prevents provider room identifiers from becoming the identity of the property review itself. Store the mapping separately. An authenticated participant's application identity should likewise survive a replacement of the video service.

In a Node.js application using Express middleware, the middleware should authenticate the caller and resolve membership in the requested property before the admission handler runs. Never accept a browser-supplied publish permission as an authorization decision. The handler derives rights from the approved role and passes those rights to an adapter, which translates them into the provider's actual request schema. Return only the client credential and connection information the client needs. Keep backend API keys on the server.

There are two distinct retry boundaries. Room creation needs a stable operation identity tied to the meeting. Token issuance needs an operation identity tied to the particular admission attempt, participant, and approved rights. Do not reuse one idempotency key for every person in a room. Also, do not treat a 24-hour provider deduplication window as permanent uniqueness: the durable meeting-to-room mapping belongs in application storage, with concurrency control around creation.

That is extra state to own. It earns its place because it keeps a vendor swap from rewriting the product's identity model.

## The smallest working contract check

First inspect the real API contract. This standalone TypeScript program reads Infrai's public discovery manifest and prints it, including the capability identifiers needed to inspect detailed schemas and runnable examples. Discovery requires no key; this version accepts the same server-side environment variable as an authenticated adapter, so the request wiring stays familiar. It performs a GET only, so retrying cannot duplicate a room or a credential.

```ts
const discoveryUrl = "https://api.infrai.cc/v1/discovery";

async function inspectContract(): Promise<void> {
  const key = process.env.INFRAI_API_KEY;
  const headers: Record<string, string> = { Accept: "application/json" };
  if (key) headers.Authorization = `Bearer ${key}`;

  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(discoveryUrl, {
      method: "GET",
      headers,
      signal: AbortSignal.timeout(15_000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const delay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1_000)
        : Number.isFinite(date)
          ? Math.max(0, date - Date.now())
          : 500 * 2 ** attempt;
      if (delay > 60_000) throw new Error("Retry later: " + body);
      await new Promise<void>((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) throw new Error(`HTTP ${response.status}: ${body}`);
    console.log(JSON.stringify(JSON.parse(body), null, 2));
    return;
  }
}

inspectContract().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Next check the admission policy before writing the provider adapter. The TypeScript below exercises the ordering, participant identity, and permission boundary with an in-memory test double. It deliberately returns a visibly synthetic credential. It does not create a remote room or issue a usable video token.

Save it as `admission.ts` and run it with a TypeScript runner. No credentials or network access are needed for this check.

```ts
import assert from "node:assert/strict";

type Role = "manager" | "observer";
type Member = { identity: string; role: Role };
type Rights = { publish: boolean; subscribe: boolean };
type Admission = { room: string; credential: string };

interface VideoAdapter {
  ensureRoom(meetingId: string): Promise<string>;
  confirmRoom(room: string): Promise<void>;
  issueParticipant(input: {
    room: string;
    identity: string;
    rights: Rights;
    admissionId: string;
  }): Promise<string>;
}

async function admit(
  video: VideoAdapter,
  meetingId: string,
  admissionId: string,
  member: Member | undefined,
): Promise<Admission> {
  if (!member) throw new Error("Property membership required");
  const rights: Rights = {
    publish: member.role === "manager",
    subscribe: true,
  };
  const room = await video.ensureRoom(meetingId);
  await video.confirmRoom(room);
  const credential = await video.issueParticipant({
    room,
    identity: member.identity,
    rights,
    admissionId,
  });
  return { room, credential };
}

async function main(): Promise<void> {
  const events: string[] = [];
  const rooms = new Map<string, string>();
  const video: VideoAdapter = {
    async ensureRoom(meetingId) {
      events.push("ensure");
      const room = rooms.get(meetingId) ?? `demo-${meetingId}`;
      rooms.set(meetingId, room);
      return room;
    },
    async confirmRoom(room) {
      events.push("confirm");
      assert.ok(Array.from(rooms.values()).includes(room));
    },
    async issueParticipant(input) {
      events.push("issue");
      assert.equal(input.identity, "contractor-3");
      assert.deepEqual(input.rights, { publish: false, subscribe: true });
      return "test-double-credential";
    },
  };
  const member: Member = { identity: "contractor-3", role: "observer" };
  const result = await admit(video, "review-8", "admission-1", member);
  assert.equal(result.room, "demo-review-8");
  assert.deepEqual(events, ["ensure", "confirm", "issue"]);
  events.length = 0;
  await assert.rejects(
    () => admit(video, "review-8", "admission-2", undefined),
    /Property membership required/,
  );
  assert.equal(events.length, 0);
  console.log("Admission policy checks passed");
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The manager/observer permission mapping is an example product policy, not a provider field specification. Here the contractor is an observer. A product that allows contractors to speak should assign an appropriate authorized role; it should not silently inherit this example's restriction.

The adapter methods are local contracts too. Implement them from the selected capability's current schemas and examples, mapping actual response fields into these application types. For Infrai, the verified sequence is room creation, room lookup, then participant-token issuance. Send authenticated requests to its documented API base, use an explicit HTTP method, check status codes, and surface the actual error body. On HTTP 429, honor `Retry-After` when present and otherwise use bounded exponential backoff. A write retry must retain its operation's idempotency identity.

The small check proves only local orchestration. Before shipping, run an integration check that rejects credentials until room confirmation succeeds, checks unauthorized access before any provider call, and verifies the rights the chosen provider actually enforces. A passing test double cannot establish remote behavior.

## What I would change at scale

At higher fan-out, measure the cursor experience separately from video admission. Define a freshness budget, test reconnect behavior, and deliberately delay an older cursor update until after a newer one. Receivers should follow the application's stated ordering policy. For cursor positions, a per-participant sequence can help identify stale updates; it does not turn the transport into durable delivery.

The room mapping also needs a concurrency test: two requests for the same meeting should converge on one stored room association. Changing the video adapter should leave both that invariant and the membership check intact. Keep provider-specific credentials opaque; mint new credentials through the replacement adapter during migration rather than assuming old tokens transfer between vendors.

Migration has limits. A local interface preserves application code, but it cannot promise that a second provider offers equivalent media behavior, permissions, or client connection details. Those differences need an explicit compatibility check before traffic moves.

## Compare the cost of leaving, as well as joining

Use a shortlist with distinct evaluation questions. The entries below are selection criteria, not claims of measured parity or performance.

| Option | Reason to include it in the evaluation | Boundary to verify before choosing |
| --- | --- | --- |
| LiveKit | Evaluate it when control over the video integration is a central requirement. | Check how its room, identity, and permission model maps to the application contract, and what operating work your chosen deployment entails. |
| Twilio Video | Evaluate a dedicated video product when video-specific integration requirements dominate. | Check token grants, room lifecycle, and client changes needed for a later replacement. |
| Daily | Evaluate it when the client calling experience is a major part of the decision. | Check the room and credential model against your editor and the degree of UI coupling you would accept. |
| Infrai | Evaluate its schema-driven REST integration for the server-side admission adapter. | Verify each selected capability's schema and idempotency declaration; assess cursor delivery separately. |

For cursor fan-out, compare a different shortlist: Ably, Pusher, and Socket.IO. Evaluate Ably against your required reconnect and delivery behavior; evaluate Pusher against the channel integration your editor needs; evaluate Socket.IO when application control of the event layer is the priority. These are three different evaluation starting points, not a claim that any transport delivers every cursor update. Require each candidate to pass the same stale-update and reconnect checks. The trade-off with application control is the delivery policy and operating work you retain; a managed service should earn its place by removing work you would otherwise own.

For a solo founder, revenue per hour is a more useful lens than the smallest request bill. An abstraction that consumes a week without removing a real dependency is overhead. This one earns a trial when it keeps membership, meeting identity, and admission order stable while the external integration changes. Keep it small enough to replace after the next weekly release.

Pick the specialist when its verified semantics remove more work than the shared contract does. Pick the REST adapter when its discovery and retry conventions reduce integration work without weakening the requirements. Neither choice excuses testing delivery at the fan-out your property editor actually needs.

## Sources

References for checking the shortlist and the underlying browser standard:

- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [LiveKit documentation](https://docs.livekit.io/)
- [Twilio Video documentation](https://www.twilio.com/docs/video)
- [Daily documentation](https://docs.daily.co/)
- [Ably documentation](https://ably.com/docs)
- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Socket.IO documentation](https://socket.io/docs/v4/)

If this admission boundary fits your editor, start with the discovery schemas and runnable examples in the [Infrai documentation](https://docs.infrai.cc).
