---
name: architecture-explainer
description: Generate a readable, multi-page visual reference that explains a system's architecture so a technical person can VALIDATE it without reading specs. Use when the user asks to explain/document/walk through a system's architecture, produce an architecture overview or deck, or sanity-check a design at a high level. NOT for marketing decks, end-user docs, or line-by-line code walkthroughs.
---

# Architecture Explainer

Generate a multi-page, self-contained HTML reference that explains how a system works **at the altitude an engineer needs to validate the design** — and no lower. The bundled template defines the complete visual system; the writing is for a skeptical technical reader who wants to understand the shape and poke holes, not read specs and not be sold to.

This skill exists because the default failure mode is wrong *tailoring*, not wrong *visuals*. The look is easy; the level of abstraction, the audience, and the absence of jargon are the hard part. Get those right.

This skill is standalone. Do not load or invoke another visual explanation skill to complete the work. Use only the workflow in this file plus the bundled resources:

- `templates/page.html` — the complete page template, CSS, components, Mermaid configuration, and diagram zoom/pan behavior.
- `references/voice-and-framing.md` — the plain-language writing standard and self-check.

## The one idea: right altitude, right audience

**Audience.** A technical person (often the person who sketched the system) who wants to *validate* the architecture. They are smart but **new to this specific system's vocabulary**. They will not read a spec. They want to grasp the shape, check the decisions, and find the holes.

That single audience definition drives everything below. Before writing a word, picture explaining the system out loud to a sharp colleague who just walked in. That register — plain, concrete, honest — is the target.

## Six hard rules

1. **Plain language; gloss every term on first use.** If a word wouldn't survive being said out loud to a newcomer, replace it or define it inline. "A *seat hold* is a seat the system keeps for you for ten minutes while you pay" — not "a TTL-bound reservation against the seat inventory." See `references/voice-and-framing.md` for a jargon→plain table. This is the rule that's hardest to keep and matters most.

2. **Lead with a concrete example.** The fastest way to make an abstraction land is one worked instance first, the general rule second. ("One confirmed order for two seats becomes these rows…" then "every order line has a kind, a price, a status.")

3. **Headings are plain labels, never taglines.** "What people use it for", "The stages an order moves through". Never a punchy sentence with a period ("Many ways in, one front door.") and never a colored emphasis word inside a heading. Serif is fine for headings; drama is not.

4. **Color encodes meaning, never rhetoric.** Use accents only to mean something the reader can decode: yes/no, which layer owns it, the *cost* column of a tradeoff. Never to emphasize a word for effect.

5. **Every diagram gets a "How to read this" caption.** One plain sentence above the diagram telling the reader where to start and what the shape means. A diagram without a reading key is the thing that made earlier drafts unreadable.

6. **Make tradeoffs and invariants first-class.** A validation doc isn't a tour; it's something to argue with. Every subsystem page carries a **Tradeoffs** table (Choice · Buys · Costs, with the cost column tinted) and an **Invariants/Promises** list (checkable guarantees). These are what a reviewer actually scrutinizes — give them pride of place, not a footnote.

## Anti-patterns (these are the ways it goes wrong)

- ❌ **Marketing voice.** No aphoristic pull-quotes, no "compounding returns / the asset / unlocks", no "Why this matters" framing. State the fact and move on.
- ❌ **Tagline headings + colored emphasis words.** The "frankendeck" smell: an architecture doc written by a hype-man. Plain labels only.
- ❌ **Jargon dump.** Diagrams and tables that are *correct* but written for someone who already knows the system. If a newcomer can't read a cell at a glance, rewrite the cell.
- ❌ **Too granular.** Don't paste SQL, type definitions, or function bodies. Concepts, structure, and decisions — not implementation. If you're tempted to show code, show a small reference *mock* (a settings list, a config table) instead.
- ❌ **Dishonesty by omission.** If it's a proposed design, say so (it's a plan, not a status report). If a capability has gaps, surface them as tradeoffs/risks. The reader is validating — let them.

## The deck shape

A deck is **one overview page + one page per subsystem**, sharing a top nav. Page `00` orients; pages `01…N` go one subsystem deep each. Keep it to ~6–8 pages.

**Overview (00)** carries: a one-paragraph plain summary of what the system is; a "big picture" diagram with a reading key; a vocabulary table (the load-bearing terms, each glossed plainly); who-does-what; the big design decisions as a tradeoffs table; the system-wide invariants; and a doc map linking the rest.

**Each subsystem page** carries: a plain `kicker` + sober serif H1 + one-paragraph summary; then numbered sections, each = a short one-line lede → the diagram/table/reference-mock that does the real work → (where relevant) and ends with a **Tradeoffs** table and an **Invariants** list specific to that subsystem.

## Page anatomy (every page)

- **`doc-head`** — mono kicker (the page's scope in a few words), serif H1 (just the topic, no period), one plain summary sentence or two.
- **Numbered sections** — `sec-head` = mono index (`01`) + serif label + optional right-aligned mono note. Then a `lede` (one neutral line), then the content.
- **Content blocks**, in rough order of preference: a Mermaid diagram (with a `readas` caption), a reference table, a reference *mock* (monospace block that looks like a real settings list / config list), a tradeoffs table, an invariants list.
- **Footer** — prev/next links.

The full component kit (with the exact CSS and a working example of each) is in `templates/page.html`. **Copy that file as the starting point for every page** — it already contains the palette, the section components, the tables, the tradeoffs/invariants styles, the reference-mock styles, and the Mermaid zoom/pan shell. Change the body, keep the `<style>` and the `<script>`.

## Aesthetic (locked — don't redesign it each time)

- **Fonts:** Instrument Serif (H1 + section labels only), IBM Plex Sans (body), IBM Plex Mono (kickers, code, table keys, tags). Headings are serif but *small and label-like* (~25px, no period, no color).
- **Palette:** warm cream `#faf6ef` / deep slate, faint grid background. Accents: copper (structure/code), teal (data/yes), rose (cost/no/risk), slate (neutral). Full dark-mode variables included.
- **Density:** compact (14.5px body, 1080px max width). Tables and diagrams carry the page; prose is connective tissue, one or two lines at a time.
- Do **not** drift to a generic dark dashboard, Inter + violet, or neon. If you replaced the bundled styling with a generic theme and nobody noticed, you've lost it.

## Diagrams

- Use **Mermaid** with `theme:'base'` + `themeVariables` matching the palette (the template's `<script>` is preconfigured). Use the full `diagram-shell` zoom/pan shell from the template — never a bare `<pre class="mermaid">`.
- **Plain node labels.** "being processed · can't review yet", not `processing`. Put the technical name in a `<small>` if useful.
- **Always add the `readas` caption** above the diagram.
- **⚠️ Mermaid + semicolons.** A semicolon inside diagram text is a statement separator and will break parsing (you'll see `Expecting 'SOLID_ARROW'… got 'NEWLINE'` or similar). **Never put `;` inside a node label `[...]` or after a `:` in a sequence message.** Use `·`, `,`, or `—` instead.
- Pick the diagram type by what it shows: layered system map and flows → `graph TD`; a "two things race" or step-by-step-over-time story → `sequenceDiagram`; lifecycle → `graph LR`. Keep each under ~12 nodes; if bigger, split into a simple overview diagram + a detail table.

## Workflow

1. **Learn the system.** Read the code / design notes / the user's description. Identify: the core entities, the lifecycle, the subsystems, the genuinely load-bearing decisions, and the honest risks/gaps. You can't write plainly about something you only half-understand — the jargon creeps back in when you're unsure.
2. **Outline the deck.** Decide the 6–8 pages. For each, list its sections and which one diagram/table each section needs. Confirm the altitude: every section should be understandable by the newcomer-colleague.
3. **Draft `00` first**, get the framing right, then the subsystem pages. Copy `templates/page.html` per page; keep the `<style>`/`<script>`, swap the body and the nav `is-current`.
4. **Self-check against `references/voice-and-framing.md`** — sweep for taglines, colored emphasis in headings, ungloss­ed jargon, marketing phrases, missing diagram captions, and missing tradeoff/invariant blocks. Then grep the diagrams for `;`.
5. **Open `00` in the browser** (`open <dir>/00-overview.html` on macOS) and tell the user the path. Write the deck to `~/.agent/diagrams/<system>-architecture/` (or a folder the user names).

## When NOT to use this skill

- A single quick diagram or one comparison table → create only that small artifact with general tools instead of this multi-page deck workflow.
- End-user / customer-facing material, or a sales/pitch deck → different audience; this skill is deliberately un-sold.
- A literal code walkthrough or API reference → too granular for this altitude.
