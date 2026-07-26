# 🎙️ Lenny's Panel: Product Team Review
**Heat:** 🌶️ Heated (4/5)
**Panelists:** Jake Fuentes, Dharmesh Shah, Annie Pearl, Elena Verna
**Document:** "Our distribution strategy for next year — distribution is the whole game in embedded payments. Go broad: double the integration team, ship six new platform partners, treat attach rate as a follow-on optimization problem."

> **Grounding note:** panel selected from `disagreements.json` (120 candidate pairs on focus-vs-breadth). Fuentes and Shah hold documented opposing positions on going broad early. Frameworks below are pulled from their archive profiles.

---

**JAKE FUENTES:** I want to go straight at the load-bearing sentence: "the provider that is integrated everywhere wins by default." That's a horizontal product thesis, and horizontal products are much harder than people believe. My **Horizontal Product Success Criteria** is specific: horizontal wins when *one audience* encounters enough use cases that they want a single tool for all of them. It does not win when you serve *multiple audiences* who each have one use case.

Read your own doc back. Field services wants deposits and progress billing. Healthcare wants payment plans and eligibility checks. Restaurants want tips and fast payout. Those aren't use cases of one audience — those are four different audiences. You've described the failure mode, not the strategy.

**DHARMESH SHAH:** I'm going to defend the doc, at least partway, because I've made this exact bet and it worked. Going broad early — the opposite of standard focus advice — *can* be right when integration itself is the customer's problem. If what the business actually wants is "payments already inside the thing I use," then breadth isn't a distraction from the value proposition, breadth *is* the value proposition.

But — and this is the part the doc skips — I'd also say that if you're top-three in individual categories while trying to build the all-in-one, you're doing it wrong. That's the test. Are you actually winning inside the platforms you've already launched?

**JAKE FUENTES:** He can't be, and the doc admits it in the risks section. Attach rate is "currently soft." That's the whole argument, buried at the bottom under a reassurance.

**ANNIE PEARL:** This is what bothers me structurally. **Playing to Win** treats strategy as an integrated set of choices about where to play and how to win. "Integrate with everyone" isn't a choice — it's the deferral of one. The doc has a "what I'm choosing not to do" section, which I appreciate, but what it declines is *depth*, which is the only thing that would produce evidence.

And I'd push on something else: you're optimizing for being available rather than being good. I'd rather build an amazing product for specific people than an average product for everyone. Right now you're describing an average product for four different everyones.

**ELENA VERNA:** My question is who is accountable for the number. In my **Growth Model Framework**, a growth lever is paired with a growth motion, and someone owns the pairing. Your lever is activation — businesses turning payments on. Your motion is partner BD. Those are not connected. BD is compensated on signed platforms; nobody in the doc is accountable for attach inside a platform once it's live.

So you'll get exactly what you've staffed: more logos and the same soft attach. That's not a strategy failure, it's an org design failure, and adding six engineers to the integration pod makes it worse, not better.

**DHARMESH SHAH:** That's fair, and it sharpens my condition. My defense of breadth assumes integration is the binding constraint. Elena's point is that you haven't established that. If businesses aren't turning payments on *after* you've done the integration, then integration was never the constraint — the workflow was. And in that world, breadth is just a more expensive way to keep being ignored.

**ANNIE PEARL:** There's also a resourcing question the doc doesn't touch. **Three Horizons** would have you deliberately allocate across today's business, the next one, and the speculative one. Doubling the integration pod is a 100% allocation to horizon one, funded by the belief that horizon two takes care of itself later. It rarely does.

**JAKE FUENTES:** And I'd name the second-order risk, which is **ICP fray**. The moment your customer base spreads past a defined ICP, every subsequent decision gets murkier — what to build, who to hire, which support edge cases matter, what "good" looks like. Your engineering lead already told you this: you're building a different product per platform and calling it one product. That's not a complaint about workload. That's the ICP fraying in real time, showing up as an engineering symptom.

Supporting customers outside your ICP feels like growth. It's the thing that most reliably prevents product-market fit.

**ELENA VERNA:** The competitor data point in your notes is the one I'd stare at. They went deep on one vertical and have roughly 60% attach. You're at 11% across several. They have a working growth model. You have a footprint and a hypothesis.

**DHARMESH SHAH:** So let me land where I actually am, because I don't want to be read as agreeing with the pile-on. Breadth is a **high conviction, low consensus** bet, and those are often right — that's precisely why they're uncomfortable. But conviction has to be about something falsifiable. Right now the doc's conviction is a slogan. Make it a claim you can test in a quarter, and I'd back it.

**ANNIE PEARL:** Agreed. The doc isn't wrong so much as it's unfalsifiable. Every strategy document should tell me what would change its author's mind.

---

## Decision Summary

**Where the panel agrees.** The thesis is stated in a way that cannot be tested, and the one number that would test it — attach rate inside already-live platforms — is disclosed as "soft" and then set aside. All four panelists read that as the doc arguing around its own strongest counter-evidence. There is also unanimous concern that adding integration engineers scales the activity that isn't working rather than the outcome that is missing.

**Where the panel disagrees.** Fuentes argues this is a horizontal product served to multiple audiences, which is the classic failure pattern, and that ICP fray is already visible in the "different product per platform" complaint. Shah argues the opposite can hold — breadth is legitimate when integration is genuinely the customer's problem — but concedes that soft attach after integration is evidence the constraint lies in the vertical workflow, not the integration. That disagreement is not resolvable from the doc as written, which is itself the finding: **the strategy hinges on a question nobody has answered.**

**The two or three things to figure out first.** (1) Diagnose the 11%: is it an integration/discovery problem — businesses don't know payments are there — or a workflow problem — the product doesn't do what that vertical needs? Those point to opposite strategies. (2) Assign ownership of attach rate to someone whose job is not signing platforms. (3) Write the falsifier: state now what result would make you abandon breadth, and what result would make you double it. Shah's condition is the cleanest version — if integration is the binding constraint, go broad; if the workflow is, go deep.

---

*The panel did not weigh in on pricing, interchange economics, or the build-vs-partner question — worth a separate session.*
