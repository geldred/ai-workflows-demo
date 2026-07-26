# AI at Work — Demo Brief

*Three linked workflows, each shown two ways: run it live, or show pre-made material. Pick by how much time you have and how much risk you want. In all three, AI prepares the work and people make the calls.*

---

## Read this first: tell the story, not the tools

Senior leaders won't remember which model you used. They'll remember how you now work. So tell it as an arc:

> **Ideate → Align → Deliver.** Three points in the product cycle where I've put AI to work — and in each one it sharpens my judgment instead of replacing it.

- **Ideate** — a messy pile of notes becomes a defensible, already stress-tested strategy in an afternoon.
- **Align** — a roadmap people click through, so the room stops arguing about abstractions.
- **Deliver** — I can tell how a team is really doing, from what they say *and* what their tickets show, before the strain costs a quarter.

Together they are one operating loop: challenge the decision, align on what changes, then learn from delivery. Product frames the choice, design makes it tangible, engineering tests feasibility and controls, data defines the evidence, and leaders own the tradeoff.

**What the room should take away:** *"This is how I think a product org should work, and I'm not waiting for permission to try it."* That's worth more than any single output on the screen.

---

## Live or pre-made: my honest take

**Go pre-made, and run live on one fast, bulletproof beat only.** Three reasons:

1. **Harness risk.** These lean on multi-turn tool use — clarifying loops, running a script, calling Jira. That needs a genuinely agentic harness. You don't yet know whether Chase's suite has one, and a demo is the worst place to find out.
2. **Time risk.** The interesting runs take minutes and several turns. That's death on an exec call.
3. **Ambition upside.** Pre-made lets you show what Chase's tooling can't do yet — exactly the signal you want. Live caps you at what runs today.

| | Run live | Show pre-made |
|---|---|---|
| **Best for** | One fast, reliable beat that proves it's real | The ambitious, multi-step, or data-sensitive cases |
| **Wow factor** | High *if it works* | High and reliable |
| **Risk** | Latency, auth, a bad generation, a stalled harness | Low — you rehearse the exact thing they'll see |
| **Signals** | "This runs today" | "I'm ahead of where our tooling is" |

**Recommendation:** open with a short live moment to prove it's real — the clarifying-questions exchange in Use Case 1 is perfect, fast and genuinely the magic — then switch to pre-made for the ambitious parts. Record anything you plan to run live as a silent backup.

> One caution throughout: **know why each design choice exists** — the clarifying loops, the sanitized data, the self-contained HTML. A slick demo you can't defend under a senior "why?" is worse than a modest one you own cold. Each use case below gives you the answer.

---

## 1. Napkin → Narrative
*Idea → read-ready strategy doc → stress-tested before anyone sees it.*

**What it is.** Turns messy notes, context docs, and a rough goal into a strategy document written for a read-and-react session. Then it runs the draft past an archive of the best product thinkers to find the holes before a human reviewer does.

**How it works:**
1. **Intake** — the raw notes, any context, the goal.
2. **Clarify** — before writing a word, ask four to six sharp questions. Who reads this, and what decision are they making? If they remember one thing, what is it? What's genuinely new? What's out of scope? What makes a skeptic say no?
3. **Draft** — a one-pager or a 3–5 page narrative, and it says which it chose and why.
4. **Challenge** — ask again, this time about the weakest parts of the draft.
5. **Stress test** — the draft goes through the Lenny's-archive analyzer, a tool I built that runs in Claude Code, where a panel of operators picks it apart.
6. **Revise + deliver** — the final doc, plus a short appendix on what the questions and panel changed.

**Why senior leaders care:** the value isn't the prose. It's that a doc reaching their desk has already survived a review. That's a leader who respects their time.

**▶ Live.** Pre-load the context off-camera. Run Clarify and Draft only: paste the goal, let it ask, answer one or two aloud, watch the draft appear. Two minutes, and it's the whole magic. Keep the panel output pre-baked for the next slide.

**📄 Pre-made.** One before/after artifact: messy input → the clarifying questions → the panel's objections → the revised doc. Three slides.

> **A worked example ships with this package.** A product leader is setting distribution strategy for an embedded-payments business. He's been the loudest internal voice for going broad, attach is coming in at 11% against a 30% model, and he's no longer sure he's right.
>
> The panel didn't improve his prose. **It turned a slogan into a claim that can be proven wrong.** Jake Fuentes's ICP frameworks showed he had multiple audiences with one use case each — the hard version of a horizontal product. Elena Verna asked who owns attach, given BD is paid for signed platforms. And one panelist *defended* him: Dharmesh Shah holds that going broad early can be right when integration is genuinely the customer's problem. The condition on that defense became the strategy. v2 commits to depth unless the 11% turns out to be a discovery problem, and names the test that settles it.
>
> **Why this plays well to senior leadership:** it isn't a story about winning an argument. It's a leader finding the hole in his own conviction before committing his team, and landing on a position that says what would change his mind in either direction. That reads as rigor, not salesmanship.
>
> **Say the source out loud.** The panel is built on **Lenny's Newsletter and Lenny's Podcast** — the archive Lenny Rachitsky released for his subscribers at lennysdata.com. This pipeline analyzed 624 distinct posts and episodes. Content © Lenny Rachitsky, used under its personal, non-commercial terms. What ships is derived analysis, not his raw files. Credit it on the slide and in the room. Naming a source senior product people already respect strengthens the demo. Don't imply affiliation or endorsement.
>
> **The demo within the demo.** The site includes an optional technical section on how the analyzer was built: Claude Sonnet extracting structure from 624 posts and episodes through the Batch API, then Claude Opus synthesizing themes across the whole corpus. That produces 15,669 typed chunks, guest profiles, an inverted topic index, and 4,367 pre-computed disagreement pairs. The disagreements are the clever part — panel selection optimizes for tension rather than similarity, which is why you get a defender and a critic instead of four people nodding. Open this only if the room wants the engineering depth.

**If they ask — "Isn't this just ChatGPT writing your docs?"**
> "The prose is the cheap part. The value is the interrogation — it asks me the questions you'd ask, before I've burned a week. Then it runs the draft past a panel of the best operators in the business. You're getting a second draft, not a first."

---

## 2. The Playable Roadmap
*Crawl / walk / run, with a working prototype beside each stage.*

**What it is.** Turns a strategy deck — or the narrative from Use Case 1 — into one interactive page. Stages across the top. Below them a split view: the strategy for that stage on the left, a clickable prototype on the right. Move to the next stage and both change together, so people don't read the roadmap, they watch the product mature.

**Why senior leaders care:** decks keep strategy abstract, and every reader pictures something different. When twelve people can click through crawl/walk/run, they stop debating words. It compresses weeks of alignment meetings.

**▶ Live.** Don't generate it live — design output is slow and variable. "Live" means opening the finished file and using it: move through the stages, click the prototypes. That's live enough, and it always works.

**📄 Pre-made.** The file is the deliverable, and **you don't need to publish anything internally.** It's one self-contained file: styling and logic inline, no server, no external calls, nothing leaving the laptop. Double-click, it opens in any browser, you screenshare. That kills the "can I publish HTML at Chase?" problem — you don't publish, you open. A working sample ships with this package: embedded business payments in a phone UI, crawl through run. Swap in your own content, keep the structure. Record a 60–90 second capture as backup.

**If they ask — "Prototypes aren't the real product."**
> "Right, they're throwaway. The point isn't the pixels, it's the alignment. When the room can click through crawl/walk/run, we argue about the real experience instead of twelve mental models of one bullet. It turns a month of meetings into one session."

---

## 3. Team Pulse
*A checkup with two sources — what people report and what the work record shows.*

**What it is.** A doctor doesn't diagnose from the patient's account alone, or from the bloodwork alone. This does both. It interviews the team about how the work actually feels and runs, then reads their ticket history — including the free text nobody reports on — and shows where the two disagree.

**How it works:**
1. **Ask the team** — anonymous, aggregate. Two halves. *How it feels:* pace, clarity, whether they'd flag a risk early. *How it runs:* where time is lost in a normal week, what breaks, which outside dependencies block them, whether the cadence helps or taxes them.
2. **Interview you** — what decision this drives, and what you're afraid it will show. That last answer usually predicts the finding.
3. **Read the record** — points, cycle time, ticket descriptions, comments, reopen reasons, and where work bounced between boards.
4. **Derive the themes** — group what people actually wrote into problems no Jira field captures, each with its evidence and an estimated cost in days.
5. **Reconcile** — mark each finding agreed or gap. Lead with the gaps.
6. **Deliver** — rank the system fixes, attach the evidence, and set measures to check again.

**The part worth demoing.** Counting tickets tells you a team reopened 58 of 412. *Reading* them tells you nine of those reopens are one unfixed retry contract, that 34 tickets are waiting on a partner sandbox nobody has a label for, and that 22 keep bouncing across an unowned boundary between two squads. None of that exists in a field. It only exists in what people typed at 6pm while blocked. That is the clearest answer you can give to "what does AI do here that a dashboard doesn't?"

**Why senior leaders care:** most dashboards answer questions nobody asked, and most retros are opinion without evidence. Comparing both sources turns "the team seems tired" into a ranked list of causes with the text to back each one. And the sharpest finding is usually a *gap* — in the worked example the team rates ownership clarity as their fourth concern while the ticket data ranks it second by cost. Teams normalize chronic problems. This is how you catch that.

**⚠️ Two calls to make before this goes near an exec room:**
- **Sanitize.** Real tickets contain real people's work. Use anonymized team labels or a sample set. Never live-pull on the call.
- **Keep it team-level.** No one named, ranked, or scored; the pulse reported only in aggregate. When a finding is really about one person's queue, report it as a process risk — "28% of merged work passes through a single review path" — not as a person.

**▶ Live.** Not recommended with real data — auth, latency, and sensitive text in front of execs. Use a sanitized sample if you must.

**📄 Pre-made.** A worked dashboard ships with this package: vitals, both sources side by side, four derived themes you can expand to the ticket text behind them, and the agreements and gaps. Show the dashboard, then the one gap that would change a decision. Lead with the method and the gap, not the numbers.

**If they ask — "Is this surveillance of my teams?"**
> "Deliberately not. It's team- and system-level, nobody is named, and the pulse is aggregate only. It exists to protect delivery and the people doing it. And it's a practical point as much as an ethical one — the moment a tool like this is used to evaluate someone, people stop answering honestly and it stops working."

---

## Running order (15–20 minutes)

1. **The arc** (60s) — "Three points — ideate, align, deliver — where AI now sharpens my judgment."
2. **Use Case 1, live-ish** (3–4 min) — run the clarifying questions live, then reveal the pre-baked panel.
3. **Use Case 2, pre-made** (4–5 min) — open the Playable Roadmap and click through it. Your visual peak.
4. **Use Case 3, pre-made** (3–4 min) — the Team Pulse dashboard, and the one gap between what the team said and what the tickets showed. Land the "protect the team" framing.
5. **Close** (60s) — "AI prepares the work. People make the calls. That gives us better judgment before we commit, faster alignment while we build, and better evidence when we learn."

## The boring insurance
- A screen recording of anything you plan to run live.
- Every artifact as a local file, already open. No internet dependency.
- The three "if they ask" answers, memorized.
- A backup slide of the arc, so the story lands even if the tech doesn't.

## Appendix
Each `SKILL.md` is a reusable instruction set for the AI — the playbook behind the example, not a saved chat. Recreate these inside the suite if you can't forward files:
- `skills/napkin-to-narrative/SKILL.md`
- `skills/playable-roadmap/SKILL.md`
- `skills/team-pulse/SKILL.md`
- `samples/playable-roadmap-sample.html`
- `samples/team-pulse-dashboard.html`
