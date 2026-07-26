---
name: napkin-to-narrative
description: >
  Turn messy meeting notes, context docs, and a rough goal into a read-ready
  strategy document (a narrative or a one-pager), then stress-test it against an
  archive of top product thinkers before any human sees it. Use when someone has
  raw inputs and needs a defensible strategy doc, a PRD narrative, a strategy memo,
  or a leadership read-out. Triggers on "turn these notes into a strategy doc",
  "write me a narrative", "one-pager from this", "get this ready for a read session".
---

# Napkin → Narrative

Get from raw notes to a strategy document that has already survived a review. The
prose is the cheap part. The value is the interrogation before drafting and the
stress test after.

## Inputs
- Draft or meeting notes (pasted or a file path)
- Any context docs: prior strategy, research, metrics, competitor notes
- The goal in one line

## Process — run the phases in order. Never skip the clarifying loops.

### Phase 1 — Intake
Read everything. Summarize back in 3–5 bullets what you understand the situation
and the ask to be. This gives the user a fast checkpoint to correct you.

### Phase 2 — Clarify
Ask four to six questions and wait for answers. Target what most changes the doc:

- **Reader and decision** — who reads this, and what are they deciding?
- **The one thing** — if they remember one sentence, which one?
- **New vs. table stakes** — what here is genuinely differentiated?
- **Non-goals** — what is explicitly out of scope?
- **The skeptic** — what is the strongest reason a smart reader says no?

Ask only what the inputs leave genuinely open. Don't interrogate for its own sake.

### Phase 3 — Draft
Choose and say why in one line:
- **One-pager** — thin context, tactical ask, one decision.
- **3–5 page narrative** — rich context, strategic bet, several stakeholders.

Structure to adapt, not fill in mechanically:
1. The ask, or the one thing — lead with it, no throat-clearing
2. Why now — the shift that makes this urgent
3. What we'll do
4. Why it works, and why us
5. What it costs and requires
6. Risks and the honest counter-argument
7. What you need from the reader

Write plain declarative prose. Cut hedging. Don't use bullets where a paragraph
carries the argument better.

### Phase 4 — Challenge
Read your own draft adversarially. Ask two to four questions aimed only at the
softest claims: an unsupported number, a hand-waved risk, a fuzzy "why us".

### Phase 5 — Stress test
Hand the draft to the Lenny's-archive analyzer. It builds a panel of operators
grounded in their real documented positions and has them pick the doc apart.

- If the analyzer or `lennys-panel` skill is available, run it on the draft.
- If not, simulate it: take three or four distinct expert lenses — growth,
  strategy, positioning, execution — and state the sharpest objection from each.

**Do the retrieval before writing the panel.** Grep the disagreements, pull the
profiles, pull the evidence. Skipping it produces generic advice in four voices,
which defeats the point.

Bring the objections back to the user, then revise.

> **Source and attribution.** The analyzer is built on **Lenny's Newsletter and
> Lenny's Podcast** — the archive Lenny Rachitsky released for his subscribers
> at lennysdata.com. This pipeline analyzed 624 distinct posts and episodes. Content
> © Lenny Rachitsky, used under its personal, non-commercial terms. It ships
> derived analysis — frameworks, positions, disagreements — never his source
> files. Credit the source whenever you show output from this step. Not affiliated
> with or endorsed by Lenny's Newsletter.

### Phase 6 — Revise + deliver
Two things:
1. The final document.
2. A short **"How this got sharper"** appendix: 3–5 bullets on what the clarifying
   loops and the panel changed. This is the part worth showing in a demo — it
   shows the thinking, not just the result.

## Guardrails
- Never invent facts, numbers, or quotes. Mark anything the user must supply as
  `[TODO: confirm]`.
- If the inputs contradict each other, say so. Don't paper over it.
- Match the reader's altitude. An exec narrative is not a spec.

## Demo notes
- **Live:** pre-load Phase 1 off-camera, run Phases 2–3 live — it's fast and it's
  the magic — and reveal the Phase 5 panel pre-baked.
- **Pre-made:** ship the before/after — raw input, the clarifying questions, the
  panel's objections, the revised doc.
- **In the room:** the author owns the decision. Product, design, engineering, and
  data partners challenge the customer need, feasibility, evidence, and measures.
