# STACK FIGHTER — Delivery Plan

## Submission pitch

STACK FIGHTER is a retro arcade fighting game where reverse engineering becomes a combat skill. Players analyze a stripped move interpreter and character ROMs to discover undocumented state transitions, then turn those discoveries into inputs and bot policies against other players. Its central flaw leaves a stale cancel permission after a blocked heavy attack, enabling a meter-consuming escape that an attentive opponent can chase and punish.

A supplied baseline bot makes the game playable immediately. Stable analysis artifacts and a training harness let teams improve between matches. Twelve short rounds run on parallel stages, with a 280-second lifecycle and an engine designed for 2–64 fighter seats. Results are derived from PvP bout outcomes, then converted to strictly positive token payouts with exact conservation for supported integer pools. Platform identity and pool semantics are explicit integration gates.

The design targets the reverse-engineering category. Technical knowledge opens tactical options, while spacing, resource management, and counter-policies determine whether those options win a fight.

## Initial scope

Ship one stage, one shared fighter body, two ROM profiles built from the same move primitives, normal attacks, guard, throw, jump, and Stale Cancel. Include a keyboard client, baseline bot, stripped analysis executable, and local training fixtures.

The first submission should have a working match supervisor, exact payout allocator, and an adapter tested with available official fixtures. A mock demonstrates internal behavior only; it does not establish official rCTF compatibility.

Keep Delayed Feint, Landing Link, extra animation, and a browser client outside the initial critical path. Do not build rollback networking, downloadable server-side bot execution, a full fighting-game roster, or a separate three-player combat mode.

## Effort estimate

| Work package | Focused engineer-hours |
| --- | ---: |
| Deterministic combat, two profiles, and local input | 14–20 |
| Interpreter, central flaw, analysis artifact, and fixtures | 10–16 |
| Pairing, scores, exact payouts, and lifecycle | 8–12 |
| Transport and rCTF adapter using available fixtures | 8–14 |
| Minimal renderer, baseline bot, load testing, and packaging | 12–18 |
| Total | 52–80 |

This estimate assumes experienced builders, a familiar language, simple visuals, and access to the current interface contract. It is larger than an ordinary fighting-game mockup because the analysis artifact, deterministic behavior, and payout path all need verification.

With two builders and roughly five days before the requested January 4, 2027, 23:59 UTC initial deadline, a complete MVP is plausible but tight. For one builder, cut the second ROM profile and visual polish first. Unresolved platform contract issues can block a compatible submission regardless of available coding time.

## Milestones

| Date, UTC | Deliverable and exit condition |
| --- | --- |
| December 30–31, 2026 | Confirm current rCTF contract; two baseline fighters complete a timed local bout; decide whether odd-seat interpretation is acceptable |
| January 1, 2027 | Stale Cancel works in the stripped artifact and authoritative simulator; counterplay fixture passes |
| January 2 | Twelve-round scheduling works for 2, 3, 8, 32, 63, and 64 seats; scores and payout invariants pass |
| January 3 | Run the official adapter fixture where available, exercise disconnections, and complete a 64-client headless run |
| January 4 | Freeze the initial build, record a concise demonstration, package artifacts, and submit before 23:59 UTC |
| January 5–10 | Tune counterplay, improve training and replay UX, and add supporting techniques only after core gates pass |
| January 11–14 | Repeat affected regression checks, rehearse installation, and finalize judge-facing explanation |
| January 15 | Submit refinements before the requester-supplied 23:59 UTC deadline |

## Required evidence before claiming a working submission

| Area | Acceptance evidence |
| --- | --- |
| Reverse engineering | A reference analysis recovers the relevant instruction semantics and a reproducible input sequence |
| Tactical value | Discovery avoids a punish; a counter-policy punishes it; insufficient meter prevents it |
| Determinism | Training fixture and recorded server bout reproduce identical transitions and results |
| PvP | Two independent clients affect each other's health and earn only referee-produced bout results |
| Scale | 64 headless clients complete all rounds with bounded CPU, memory, and per-seat input queues |
| Odd counts | For 3 and 63 seats, analysis-role counts differ by at most one and do not generate points |
| Identity | Unknown keys cannot join; a reconnect cannot acquire a new seat or reset its score |
| Duration | Initialization, overload, disconnects, and unavailable callbacks cannot extend the configured lifecycle beyond 280 seconds |
| Settlement | For recipient counts 2–64, equal scores, dominant winners, and disconnect cases, serialized payouts are finite, positive, and conserve the authoritative pool exactly under the agreed evaluator |
| Reporting | A lost response triggers a bounded retry of the identical frozen result; replay failure cannot indefinitely delay the scoreboard |
| Platform | Current official fixtures accept the configuration and result envelopes; record the spec revision used |

Measure performance on the intended deployment hardware. The 64-seat capacity is a design target until the load test is recorded. A successful mock callback test should be labeled as a mock test.

## Validation performed on this proposal

The payout algorithm was exercised in a separate Python calculation over 1,008 cases: recipient counts 2–64; pools of 1, `n`, `2*n`, and 1,000 tokens; and all-zero, all-equal, dominant-winner, and seeded random score vectors. Checks covered positive allocations, exact integer-unit totals, JSON round trips, exact rational totals, and binary64 summation after shuffling recipients. All cases passed. The numeric example in the design was checked against the same calculation.

Markdown file links and fenced blocks were checked locally. These checks validate the proposal's arithmetic and document structure. No combat implementation, live rCTF integration, or 64-client load test has been completed.

## Judge demonstration

1. Show the baseline bot losing its heavy attack to a normal punish.
2. Show a short interpreter trace and the recovered state-lifetime issue.
3. Enable the discovered cancel; show the same punish failing and meter being spent.
4. Enable the opponent's chase policy; show the cancel being punished.
5. Show parallel stages and one completed, valid token settlement.

The demonstration should establish the relationship between technical discovery and interactive counterplay. Cosmetic completeness comes after that relationship works.
