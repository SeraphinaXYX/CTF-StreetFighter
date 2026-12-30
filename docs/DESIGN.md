# STACK FIGHTER — Technical and Gameplay Design

Version: 0.1 design proposal, December 30, 2026.

## 1. Design objective

Make a reverse-engineering discovery feel like learning a dangerous fighting-game technique. A player should be able to identify the chain from disassembly to hypothesis, to a reproducible input sequence, to an advantage against a human opponent's strategy.

The match is entirely competitive. Practice bots and the training lab help players prepare, but produce no match points. The trusted referee awards points only for scheduled PvP bouts.

The game uses original characters and assets. The initial build has no soundtrack; sound and animation polish are optional later work.

## 2. The basic fighter

Use a deterministic 60 Hz simulation, integer positions, simple rectangular hitboxes, and a fixed side-view stage. Avoid implementing network rollback for the MVP. Inputs take effect at an announced future server tick; every participant uses the same scheduling rules.

Each fighter has 100 health and 100 meter. The first build has one shared body model and two ROM profiles: a pressure-oriented profile and a counter-oriented profile. Both players can select either profile each round.

| Input | Intended function |
| --- | --- |
| Left / right | Walk; direction is interpreted relative to facing when the input is consumed |
| Up | Jump |
| Down | Crouch |
| Guard | Stand or crouch guard, depending on down input |
| Light | Fast, short-range attack |
| Heavy | Slower attack with enough recovery to punish on block |
| Special | Profile-specific action; command recognition can require an input sequence |

All normal attacks, their visible startup, and basic guard rules are documented. Each profile offers three technical discoveries in the final design; only the first is mandatory for the initial playable build.

Inputs carry monotonically increasing sequence numbers and intended tick numbers. The referee accepts at most one canonical input state per seat per tick, rejects past ticks, bounds future buffering, and validates state transitions. Repeating a packet cannot create extra attacks. A missing input state becomes neutral after a short, fixed timeout.

## 3. Reverse-engineering surface

### Artifacts and preparation

Distribute a stripped native executable containing the move interpreter, two ROM files, a baseline client/bot, and a training harness. Keep artifact versions stable across matches and publish version identifiers with fixtures.

The executable contains recognizable input parsing and a small interpreter dispatch loop. ROMs contain compact instructions for reading input history, testing animation phases, selecting a move, and requesting a state transition. There is no encrypted secret to recover. Analysis focuses on instruction semantics, state lifetimes, and control flow.

Do not expose a fully symbolized implementation of the challenge interpreter in the player release. The client networking interface, action syntax, and normal controls can be open. Judges should receive a separate explanation and a reference solution through the submission channel. This public proposal describes the intended mechanic, so authors should assume that its high-level idea is known; the released binary still has to provide a worthwhile analysis task.

### Central flaw: stale cancel permission

The interpreter maintains a small per-fighter scratch state. A legitimate heavy-hit path sets a cancel permission. A later block-resolution path updates the contact result but fails to clear that permission on one transition. An undocumented command-recognition branch can consume the stale permission during an otherwise forbidden recovery interval.

The resulting sequence requests a heavy-recovery-to-backstep transition after the heavy was blocked. The technical work is to recover which branch leaves the stale state, the lifetime of the permission, and the accepted command sequence. Random button spam should rarely satisfy the complete condition.

The trusted outer game rules still enforce all of the following:

- The fighter is in the required recovery phase.
- The transition costs 40 meter and cannot execute with insufficient meter.
- It can activate only once in that recovery episode.
- It cannot cancel hitstun, create invulnerability, or reset the damage scale.
- It creates a visible meter flash and a punishable backstep destination.

This is an intentional logic flaw in the game interpreter, contained within the game state. Players submit normal inputs to trigger it; they do not modify the server ROM or upload executable code.

### Supporting discoveries

| Technique | Analysis task | Gameplay effect | Counterplay |
| --- | --- | --- | --- |
| Stale Cancel | Recover permission lifetime and command branch | Escape part of blocked-heavy recovery for 40 meter | Bait repeated use, chase the landing, or punish after meter exhaustion |
| Delayed Feint | Recover a command parser's prefix-priority rule | Turn an apparent heavy startup into a low-damage feint for 20 meter | Wait for commitment; the feint grants no hitstun or damage by itself |
| Landing Link | Recover landing-state update order | Link a light attack after a specific aerial contact for 30 meter | Anti-air or block the aerial; the link still respects the combo limit |

The final two techniques are refinement goals. They should reuse the interpreter and existing move states, rather than introduce another combat system. Exact input sequences belong in the reference solution once the bytecode is implemented and tested.

### Example of an intended exchange

1. A player reverses the blocked-heavy path and builds a repeatable training fixture for Stale Cancel.
2. Their bot uses the technique to retreat from a punish that the baseline bot normally lands.
3. The opponent observes the meter flash and changes its policy to chase the backstep destination.
4. The first player begins saving meter and uses ordinary recovery when the opponent is waiting for the cancel.

The discovery creates a new strategic branch. It does not establish a permanent winning input string.

## 4. Combat constraints and accessibility

The referee imposes a maximum of three damaging hits per combo, followed by a short separation/reset state. Consecutive hits scale down in damage. Meter begins at 50 each bout and regenerates at a fixed rate, initially 5 per second; getting hit does not generate meter. Guarded attacks do no chip damage in the MVP.

These limits prevent infinite combos and remove an incentive to farm meter by trading hits. A constant passive guard can be beaten by the documented throw action: pressing light and heavy together at close range. Throws have visible startup, lose to jump, and obey the same combo/reset constraints.

A supplied baseline bot demonstrates walking into range, blocking, throwing, and punishing a missed heavy. It uses no hidden techniques. Participants may control a seat manually or through a bot running on their own machine. The server receives bounded inputs only, so player code does not need to execute inside the challenge service.

Between bouts, the client shows the last exchange, a small input timeline, health, and meter. It does not disclose internal scratch registers. Advanced players use their local training harness to inspect and test hypotheses.

## 5. Match schedule and 2–64 seats

One match is a single process supervising parallel stages, with at most 32 active stages.

| Time from match acceptance | Phase |
| --- | --- |
| 0–15 seconds | Parse roster, validate configuration, accept connections, and display artifact versions |
| 15–255 seconds | Twelve rounds of 20 seconds |
| 255–280 seconds | Freeze results, validate payouts, send scoreboard, and finish bounded reporting |

Each round has a 2-second stage reset followed by an 18-second bout. A knockout ends combat on that stage for that round; there is no respawn farming. At the timeout, higher remaining health wins. Equal health or a simultaneous knockout is a draw.

Players select a profile before the round begins; a selection received after the reset deadline applies next round. Health, meter, scratch state, and input queues reset for every bout. Scores persist across rounds.

### Pairing

Pair only seats in the frozen paid roster. Start from a deterministic match-seeded ordering. For each round, use a complete-graph minimum-cost pairing, with costs prioritizing fewer repeat opponents, avoiding same-team opponents where team membership is known, and then smaller current score differences. Pin the solver and use a deterministic tie break. Always produce pairs even when avoiding a repeat or teammate is impossible.

If the number of seats is odd, add a dummy vertex. Its paired seat spends that round in an analysis view and returns next round. Track previous analysis rounds as the highest-priority pairing cost so analysis counts differ by at most one across the match. No seat receives points from the dummy, and the baseline bot never becomes a scored substitute opponent.

For three seats, one watches and analyzes each round while the other two fight; rotate the analysis role. This is the explicit interpretation of supporting an odd number of simultaneous participants: all stay connected and participate in the match, while bouts remain two-player. Organizer acceptance of that interpretation is a submission gate.

At two seats, repeat opponents are necessary. At 64 seats, all 32 stages run simultaneously. At eight teams with four members, the adapter's identity model determines whether members operate separate paid fighter seats or cooperate on their team's fighter; the engine must not invent extra paid entrants.

### Bout points and normalized scores

A win earns 3 points, a draw 1, and a loss 0. Let `b_i` be a seat's scheduled combat bouts, including forfeits, and `v_i` its earned bout points. An analysis round is excluded from `b_i`. Disconnected seats still consume their scheduled bouts, so disconnecting cannot improve their denominator.

Define the integer performance score as `s_i = floor(1_000_000 * v_i / (3 * b_i))`, with zero if `b_i` is zero. Scores lie in `[0, 1_000_000]`. The public rank is by this score, with equal scores shown as ties. Do not award separate points for damage, move discovery, packet volume, or repeated hits.

This normalizes the unequal number of bouts caused by odd participation. It does not remove schedule-strength variance or collusion; opponent rotation limits those effects. Do not claim that a five-minute event fully prevents coordinated losses.

## 6. Disconnects and failures

Freeze the paid roster at acceptance. A seat that never connects remains in the accounting roster. If the platform supplies a supported pre-start void/refund path, use it when fewer than two participants are available; otherwise the organizer must define that condition before release.

During combat, brief packet loss follows the neutral-input rule. After a fixed 3-second connection timeout, mark the seat disconnected. A single disconnected seat forfeits its current and subsequent scheduled bouts until it reconnects. Two disconnected opponents both receive zero bout points. Reconnection uses the existing seat and retains scores and forfeits; it becomes combat-active at the next round boundary.

A missing opponent gives only the normal fixed win award, never extra damage points. A server-wide simulation failure cancels that round for everyone, then advances on the original wall-clock schedule. If no valid bouts complete, performance scores are all zero and the pool is split as evenly as the exact payout grid permits, unless the platform mandates a void result instead.

Use a monotonic wall clock for the global deadline. Overload cannot stretch rounds past the match budget. Rate-limit input decoding and bound all interpreter loops and allocations. Persist the frozen final result before attempting network delivery; retries must send the identical scoreboard.

## 7. Positive payouts with exact conservation

The leaderboard and token allocation are separate outputs. Payout keys must follow the platform's required identity model.

In the team-keyed mode shown by the organizer example, average the seat performance scores within each authorized team, rounding down to an integer, then allocate once per team. If the platform instead supplies paid individual identities, allocate once per paid individual. Never duplicate the token pool for each member of a team.

For a supported positive integer pool `P` and `n` payout recipients:

1. Set `U = P * 2^20` integer allocation units. Require `n <= U < 2^53`.
2. Set `b = max(1, floor(U / (10*n)))` and reserve `b` units per recipient.
3. Set `R = U - n*b`. Give recipient `i` the integer weight `w_i = 1 + s_i`.
4. Divide `R*w_i` by `W = sum(w_i)` with integer arithmetic, retaining quotient and remainder.
5. Add the quotients to the reserved units. Allocate the leftover units to the largest remainders, with stable roster-order tie breaking.
6. Emit each allocation divided by `2^20` as a JSON floating-point number using round-trip-safe numeric serialization.

Every recipient gets at least one unit. The integer allocations total `U`. Each payout and every positive partial sum are exactly representable as binary64 because all numerators are below `2^53` and share the same power-of-two denominator. Therefore their binary64 sum is exactly `P`, including after arbitrary recipient ordering and a round-trip-safe JSON encode/decode.

For two recipients, `P=2`, and scores `[0, 1_000_000]`, the allocations are `[104859, 1992293]` units. The emitted values are `[0.10000133514404297, 1.899998664855957]`, totaling exactly `2.0` in binary64. The participation floor is approximately 10% of the whole pool, divided across recipients.

This guarantee targets binary64 parsing and summation. It does not imply that the shortest decimal spellings add exactly under arbitrary decimal arithmetic. Confirm the evaluator's numeric semantics. Fractional token pools need a separately validated representation; do not silently round them or claim this integer-pool proof applies to them.

## 8. rCTF adapter and known compatibility gaps

The inspected organizer example uses the following actual configuration:

```json
{
  "matchId": "local",
  "players": [
    {"teamId": "a", "name": "A", "key": "key-a"},
    {"teamId": "b", "name": "B", "key": "key-b"}
  ]
}
```

It arrives through `RCTF_MATCH`. `RCTF_SCOREBOARD_URL` is the result destination and `RCTF_REPLAY_URL` is optional replay storage. The example documents UDP behind a QUIC datagram proxy and a scoreboard body shaped like `{"scores":{"a":1.0,"b":1.0}}`.

Use the example's transport pattern for the first adapter rather than assume browser WebSockets are supported. A native lightweight client can draw a retro stage; the MVP can use rectangles. A browser renderer is a later option only if the available transport supports it.

The normalized internal contract needs a match ID, authenticated seat roster, score-recipient mapping, token-pool amount, deadline, and reporting destinations. These are internal requirements, not invented rCTF JSON field names.

Resolve these gates against the current spec and official fixtures:

| Gate | Why it matters |
| --- | --- |
| Is one `players` record a paid person or a team? | Determines seat creation, member authorization, payout keys, and Elo attribution |
| How are multiple members of one team represented? | A single shared team key cannot by itself prove that four different paid individuals exist |
| Where does the authoritative token pool come from? | The inspected match configuration has no explicit pool field |
| Do popularity multipliers change the submitted pool or apply after settlement? | The challenge must not create or omit tokens |
| Are payouts strictly positive and checked using binary64? | The example allows zero; this proposal deliberately uses positive allocations |
| Are rotating analysis seats acceptable for odd counts? | This proposal supports odd participants without a separate three-player fighter |
| Is startup/reporting included in the five-minute limit? | The 280-second lifecycle reserves time for both |
| What are the required retry, void, replay-size, and authentication rules? | Determines failure behavior and delivery deadlines |

Do not modify authentication to create a challenge vulnerability. Keys and reporting destinations stay outside the ROM and replay. Join requests bind to a roster entry; clients cannot submit an arbitrary team ID to acquire that team's seat. A shared-key deployment should allow one active fighting input owner per seat, with reconnect behavior matching the final platform rules.

## 9. Architecture

```mermaid
flowchart LR
    R[rCTF roster and callbacks] --> A[Platform adapter]
    A --> M[Match supervisor and deadline]
    C[Player clients and external bots] --> G[Authenticated input gateway]
    G --> M
    M --> S[Up to 32 deterministic stages]
    S --> V[Bounded move interpreter and ROMs]
    V --> S
    S --> E[Bout events and replay]
    E --> Q[Score and exact payout allocator]
    Q --> A
    E --> C
```

Prefer a single language for the authoritative simulator, interpreter, and native training executable so behavior cannot drift between an analysis artifact and live play. Rust is a reasonable implementation choice for a team already familiar with it; the language is not itself part of the challenge.

The referee owns health, meter, tick scheduling, combo limits, authentication, and score. The vulnerable interpreter only requests bounded move transitions. Unknown opcodes, out-of-range references, and instruction-budget exhaustion produce a safe neutral action and a diagnostic event. No ROM-controlled value may write to another seat or the payout state.

Record canonical inputs, profile choices, artifact version, pairing, and deterministic bout results. Replays omit connection keys. Re-simulating a recorded bout must reproduce its winner. Send each fighter only its own stage state during combat; spectator overviews can update more slowly to limit fan-out.

## 10. Balance and release gates

The intended technique must be reproducible, useful, and answerable. Demonstrate a fixture where Stale Cancel avoids a baseline punish, another where the opponent punishes its destination, and a meter-exhaustion fixture where repeating it fails.

Across a fixed initial evaluation set, aim for a bot using the discovery to beat the baseline in 60–75% of bouts. This is a tuning target, not a measured result. A counter-policy should recover competitive results. If a constant sequence wins across the evaluation set regardless of spacing or opposing policy, change costs or transition conditions before release.

The initial release should ship one deep, functioning discovery. Two more shallow hidden commands are not a substitute for a reproducible central mechanic and verified settlement.

## References

- [Organizer repository](https://github.com/otter-sec/last-ctf-spec)
- [Asteroids integration example](https://github.com/otter-sec/last-ctf-spec/blob/main/examples/asteroids/README.md)
- [Example configuration parser](https://github.com/otter-sec/last-ctf-spec/blob/main/examples/asteroids/server/src/config.rs)
- [Example server and result envelope](https://github.com/otter-sec/last-ctf-spec/blob/main/examples/asteroids/server/src/server.rs)

The repository files above were inspected for this proposal. The organizer PDF was not inspected. Deadline dates in the delivery plan are supplied by the requester and must be checked against the current submission portal.
