---
name: team-pulse
description: >
  Run a health check on a delivery team using two sources: an interview with the
  people, and an analysis of their ticket history including the free text. Reads
  descriptions, comments and reopen reasons to derive themes no Jira field captures,
  then reports where the team's account and the data agree and disagree. Use for team
  health checks, delivery retrospectives, quarterly reviews, or when a leader senses
  something is off and wants evidence. Triggers on "how is my team doing", "team
  health check", "delivery pulse", "why are we slowing down", "what's going wrong
  with this team".
---

# Team Pulse

A checkup compares what the patient reports with what the tests show. Neither
source is the diagnosis. **The diagnosis lives in where they disagree.**

Most delivery dashboards use only the work record — counts, velocity, cycle time —
and miss what the team already knows. Most retros use only the interview and miss
what the record shows. This runs both, then reconciles them.

## Process

### Phase 1 — Ask the team
Short, anonymous, aggregate-only. Five or six questions scored 1–5, with room for
free text. Cover two things.

**How it feels**
- Do you know what matters most this quarter?
- Is the pace sustainable?
- Do you have what you need to do your best work?
- Are handoffs and ownership clear?
- Would you feel comfortable flagging a risk early?

**How it runs** — the operational mechanics
- Where do you actually lose time in a normal week?
- What breaks most often, and what do you work around?
- Which dependencies outside the team block you?
- Is the cadence — standups, planning, reviews — helping or taxing you?

Tell people the results are aggregate and no individual is named. Say it plainly.
An instrument people don't trust returns data you can't use.

### Phase 2 — Interview the leader
What decision should this drive? What have you already noticed? What counts as a
hotspot to you? What are you afraid this will show? That last answer usually
predicts the finding.

### Phase 3 — Read the record
Structured fields first: status, points or time, labels, components, priority,
created and resolved dates, reopen counts, cycle time, open items per person.

**Then pull the unstructured text, which is where the signal is:** ticket
descriptions, comments, reopen reasons, blocked notes, and the movement of tickets
between boards and assignees.

### Phase 4 — Derive themes from the text
This is the part a dashboard cannot do, and the reason to use a model at all.

Read across the whole text corpus and group what people wrote into recurring themes.
You are looking for problems nobody had a field for. Typical finds: a flaky external
dependency, an unowned boundary between two teams, one root cause filed as nine
separate bugs, a workaround everyone repeats and nobody logged.

Report each theme with:
- **A plain name**
- **How many tickets** it touches, over what span
- **Estimated cost** in days, and how you got there
- **Three or four verbatim snippets** as evidence
- **Decision value** — what it explains that the metrics alone do not

Never assert a theme without showing the text behind it. If the evidence is thin,
say so.

### Phase 5 — Reconcile
Put the interview beside the record, item by item, and mark each:
- **Agreed** — both point the same way. Confirms it; stop investigating there.
- **Gap** — they diverge. This is the useful part.

The most valuable gap is usually something the team *under-reports*: a cost the data
ranks first that the team ranked fourth. People normalize chronic problems. Raise it
as a question for the next session, not an accusation.

### Phase 6 — Deliver
A short dashboard and a narrative:
- **Vitals** — five or six headline numbers with their trend.
- **The two sources** — what the team reports and what the tickets show, side by side.
- **Derived themes** — ranked by cost, each expandable to its evidence.
- **Agreements and gaps** — the diagnosis.
- **What to do next** — three moves ranked by what the evidence supports, not by ambition.

See `samples/team-pulse-dashboard.html` for a working reference.

## Guardrails — read before this goes near leadership
- **Team and system level only.** Never name, rank, or score an individual. When a
  finding is really about one person's queue, report it as a process risk — "28% of
  merged work passes through a single review path" — not as a person.
- **Aggregate the pulse.** Never quote a response in a way that identifies who wrote it.
- **Sanitize before showing.** Real tickets contain real people's work. Use anonymized
  team labels or a sample set for any demo. Never live-pull on a call.
- **Leading indicators are hypotheses.** Rising reopens and WIP *suggest* strain.
  Present them as worth investigating, not as verdicts.
- **Say what the tool is for.** It protects delivery and the people doing it. The moment
  it is used to evaluate someone, teams stop answering honestly and the instrument
  stops working. That isn't a values statement, it's a measurement one.

## Demo notes
- **Live:** not recommended with real data — auth, latency, and sensitive text in front
  of an audience. Use a sanitized sample if you must.
- **Pre-made:** show the dashboard, then the one gap that would change a decision. Lead
  with the method and the gap, not the numbers.
- **In the room:** data validates the measures and estimates; product and engineering
  own the system fixes; the leader protects anonymity and keeps the tool out of
  individual performance decisions.
