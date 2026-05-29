# Voice & framing

The visuals are not the hard part — the tailoring is. This file is the standard for *what the words do*. Read it before drafting and again as a self-check.

## Who you're writing for

A sharp engineer who wants to **validate** the architecture and is **new to this system's vocabulary**. They won't read a spec. Picture explaining it out loud to a colleague who just walked in. If a sentence would sound absurd said aloud to that person, rewrite it.

Three consequences:
- **Plain over precise-but-opaque.** "A clean, searchable row" beats "a normalized, indexed projection," even though the latter is more technically exact. Precision that the reader can't decode is worth less than an approximation they can.
- **Concrete before general.** One worked example, then the rule. The example is what makes the rule stick.
- **Honest, because they're validating.** Flag what's a plan vs. shipped. Surface gaps and risks. A reviewer who finds you hid a weakness stops trusting the whole deck.

## Altitude

Aim for: "I understand the shape, the moving parts, and the key decisions — and I could now ask sharp questions." Not "I could implement it" (too low) and not "I get the gist" (too high).

- ✅ entities, lifecycle, how subsystems connect, the decisions and their costs, the invariants, the risks
- ❌ SQL, type definitions, function bodies, config file syntax, library choices (a one-line tech-stack chip is fine)

If you want to show a concrete artifact, use a **reference mock** — a monospace block that *looks like* a real settings list or config table — not actual code.

## Headings: labels, not taglines

Headings name the section. They do not make a point, sell, or land a line.

| ❌ tagline (what went wrong) | ✅ plain label |
|---|---|
| "Many ways in, one front door." | "What people use it for" |
| "Five checks before you book. *One* is a hard stop." | "What it checks before booking" |
| "A held seat is a promise. A paid seat is yours." | (delete — it's a pull-quote) |
| "The load flips at rush hour." | "When demand peaks" |

Rules: no trailing period on a section heading; **no colored/italic emphasis word inside a heading**; serif is fine but keep it ~25px and calm, not a 60px hero sentence.

## Kill the marketing voice

Delete these on sight:
- Aphoristic **pull-quotes** (big centered italic one-liners). They're the single strongest "this is a pitch" signal.
- Editorial callout openers: "Why this matters", "Why this design", "The compounding returns", "The asset is…". State the fact plainly instead, or drop the framing word.
- Value-loaded verbs: "unlocks", "empowers", "seamlessly", "effortlessly", "compounding".

If a sentence's job is to make the reader *feel* good about the design rather than *understand* it, cut it.

## Jargon → plain (extend this list per project)

The point isn't these exact words — it's the move: name the thing in words a newcomer already owns, then attach the system's term once if it'll recur.

| jargon | plain |
|---|---|
| queryable projection | a clean, searchable copy / row |
| materialized view vs live query | refreshed on a schedule vs recomputed each time |
| transactional / inside the transaction | locked at the exact moment it happens, so two can't race |
| idempotency key | a dedupe key, so a retry can't do it twice |
| DAG / dependency ordering | the system runs the steps in the right order |
| fan-out / outbox | anything to send gets added to one to-do queue |
| eventual consistency | the copy catches up a moment later, not instantly |
| optimistic locking | assume no clash, check at save, retry if someone beat you |
| backpressure | when a downstream step is slow, upstream is told to slow down |
| TTL / expiry | it's dropped automatically after a set time (a held seat, a cached value) |

Keep a term *only* if it recurs and you've glossed it once. Otherwise prefer the plain phrase every time.

## Lead with the example (the move that worked)

The "order line" concept only landed once it was shown as: *one confirmed order for two seats → a row for seat 14A, a row for seat 14B, a row for the card charge, a row for the receipt email.* Then: "every order line has a kind, a price, and a status." Do this everywhere an abstraction appears: instance first, definition second.

## Diagrams need a reading key

Every diagram gets one plain sentence above it: where to start, which direction is time/flow, and the single thing to take away. Example: *"Top to bottom is time. Two buyers try to grab the last seat at the same moment; the first to take the seat lock gets it, the second waits and is then turned away — so one seat can't be sold twice."* Without this, a correct diagram still reads as noise to a newcomer.

## Make it arguable

A validation doc gives the reader things to push on:
- **Tradeoffs table** per subsystem: `Choice · Buys · Costs`, cost column tinted. The cost column is the point — never leave it soft ("minimal overhead"); name the real cost.
- **Invariants / Promises** list: short, checkable "this is always true" statements, each tagged with its area. These are exactly what a skeptic checks.
- **Risks**, stated plainly with how you'd handle each. Owning the risk builds trust; hiding it destroys it.

## Self-check sweep (before opening in the browser)

- [ ] No section heading is a sentence-with-a-period or contains a colored emphasis word.
- [ ] No pull-quotes; no "Why this matters / compounding / unlocks / seamless".
- [ ] Every technical term is glossed on first use, or replaced with plain words.
- [ ] Each abstraction has a concrete example near it.
- [ ] Every diagram has a "How to read this" caption.
- [ ] Every subsystem page has a Tradeoffs table and an Invariants list.
- [ ] Plan vs. shipped is honest; known gaps are surfaced.
- [ ] No `;` inside any Mermaid node label or sequence message (it breaks rendering).
- [ ] Color is only ever used to mean something decodable, not for emphasis.
