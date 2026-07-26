---
name: playable-roadmap
description: >
  Turn a strategy deck or narrative into one self-contained interactive HTML page: a
  crawl/walk/run stage selector with the strategy on one side and a clickable product
  prototype on the other, both evolving together as the stages advance. Use when
  someone wants to bring a roadmap to life, make a deck interactive, or align a room
  on how a product matures over time. Triggers on "make this roadmap interactive",
  "crawl walk run prototype", "playable roadmap", "strategy I can click through".
---

# The Playable Roadmap

Produce **one** `.html` file — all CSS and JS inline, no external requests, nothing
leaving the machine — that a leader can double-click and screenshare. No publishing,
no server, no install. That constraint is deliberate: it makes the artifact safe to
open on a corporate laptop.

## Inputs
- The strategy, deck, or roadmap (or the output of `napkin-to-narrative`)
- The stage model — default Crawl / Walk / Run, but take the user's own names

## Extract before building
For each stage, pull these. Interview the user for anything missing:
- **Thesis** — what this stage is fundamentally about
- **What the user experiences** — the concrete UX at this stage
- **Capabilities required** — the platform work that must exist first
- **Value unlocked** — the outcome or metric that moves
- **Risks and controls** — especially in regulated contexts

Also pull one **constant** that holds across every stage — the north star. Seeing what
stays fixed while everything else matures is what makes the progression legible.

## Build spec
- A **stage selector** on top: clickable and keyboard-navigable.
- A **split view** below. Left: the strategy for that stage. Right: a clickable
  prototype of the product at that stage — low to mid fidelity, buttons and states that
  feel real, no working backend.
- **Advancing a stage changes both sides together.** That synchronization is the point.
- Show capabilities **stacking**: render everything required so far, with the new ones
  marked and earlier ones carried forward in muted style. Watching the stack grow
  is what communicates the platform investment behind the roadmap.

Technical requirements:
- Fully self-contained: inline `<style>` and `<script>`, no CDNs, no fetched fonts,
  images as data URIs or pure CSS. It must work offline.
- Responsive. Wide content scrolls inside its own container; the page never scrolls
  sideways.
- Restrained and tasteful. This goes in front of executives.

Two failure modes worth knowing, both hit while building the reference sample:
- `<button>` vertically centers its content, so a stage card with a longer description
  pushes its label out of line with the others. Use flex top-alignment.
- A `<span>` used as a bar fill needs `display:block`, or it renders at zero size with
  the correct color and looks empty.

See `samples/playable-roadmap-sample.html` for a working reference — an illustrative
embedded-business-payments roadmap shown in a phone UI. Swap the content, keep the
structure.

## Guardrails
- Never put real customer data or anything confidential in a prototype. Use clearly
  illustrative placeholders.
- Label the file as illustrative when the stages are hypothetical.

## Demo notes
- **Live:** don't generate it live — design output is slow and variable. "Live" means
  opening the finished file and using it.
- **Pre-made:** the file is the deliverable. Record a 60–90 second capture as backup.
- **In the room:** product owns the stage intent and value; design challenges the
  customer experience; engineering tests capabilities and controls; data challenges
  the measure. Keep all four conversations on the same stage.
- If someone says prototypes aren't the real product: agreed, they're throwaway. The
  point is alignment. A room clicking through crawl/walk/run argues about the real
  experience instead of twelve mental models of one bullet.
