# STACK FIGHTER

**Reverse the move engine. Discover a cancel. Make your opponent respect it.**

STACK FIGHTER is a proposed reverse-engineering PvP challenge for The Last CTF. It turns the readable tactics of a retro arcade fighting game into a contest of binary analysis, automation, and adaptation. Its inspiration is the side-view fighting-game genre: original fighters, original visuals, and an intentionally small move set.

**Status:** English design proposal. There is no implemented game or verified rCTF integration in this repository yet. Frame values and resource costs are initial balance targets.

## The pitch

Every player receives the same stripped move-engine executable and two character ROMs. The executable interprets a compact bytecode language that handles command recognition and animation-state transitions. The basic controls are documented. Several useful transitions are not.

Players can begin immediately with a supplied fighting bot, then reverse the interpreter, recover the state machine, and teach their bot new techniques. The central discovery is a stale cancel permission: a narrowly timed input sequence lets a fighter escape some of the recovery from a blocked heavy attack. It costs meter, creates a visible tell, and can be baited or punished.

Finding the technique changes real fights. The opponent can block, chase the retreat, bait the meter expenditure, or use a competing technique. Discovering a sequence never grants score directly.

## A match at a glance

| Property | Proposal |
| --- | --- |
| Primary security category | Reverse engineering |
| Retro premise | Side-view arcade fighter with commands, meter, spacing, and cancels |
| Participants | Engine supports 2–64 fighter seats; platform-to-seat mapping is an integration gate |
| Duration | 280 seconds, including initialization and reporting budget |
| Format | Twelve 20-second rounds on parallel two-player stages |
| Odd participant counts | One rotating analysis seat; no elimination and no PvE scoring |
| Controls | External bot or keyboard client; both submit the same bounded inputs |
| Result | Positive floating-point payouts with exact conservation for supported integer pools |
| Beginner access | Baseline bot, documented normal moves, training lab, and replay viewer |

## Why the contest stays interesting after a discovery

- **Knowledge creates options:** a hidden transition improves a situation, with meter and recovery costs.
- **Defense changes the answer:** a patient opponent can bait the technique and punish its destination.
- **Preparation carries forward:** the ROMs remain stable across matches; players improve analysis and policies instead of restarting a puzzle every five minutes.
- **Automation is first class:** participants compete on analysis and strategy without needing arcade-level hand speed.
- **The spectacle is readable:** short duels, health bars, a meter flash, and a clear punish tell spectators what happened.

## Read the design

- [Full mechanics, architecture, matching, scoring, and integration contract](docs/DESIGN.md)
- [MVP scope, deadline plan, validation gates, and submission pitch](docs/DELIVERY.md)

## Organizer reference and compatibility status

The inspected organizer material is [otter-sec/last-ctf-spec](https://github.com/otter-sec/last-ctf-spec), particularly its [Asteroids README](https://github.com/otter-sec/last-ctf-spec/blob/main/examples/asteroids/README.md) and [server configuration](https://github.com/otter-sec/last-ctf-spec/blob/main/examples/asteroids/server/src/config.rs).

That example uses `RCTF_MATCH`, team keys, and a team-keyed scoreboard. It also demonstrates zero payouts, while this proposal follows the stricter request for positive payouts. The PDF was not inspected. The final player identity model, token-pool source, transport constraints, and payout validation must be checked against the living spec before claiming compatibility.
