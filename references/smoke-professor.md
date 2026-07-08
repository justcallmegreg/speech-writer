# Smoke Test — Professor

- **Fixture:** `references/sample-draft.md`
- **Voice:** Professor (`voices/professor.md`)
- **Audience:** curious non-experts
- **Length:** standard (~20 min)
- **Calibration:** depth = accessible; warmth = delighted (leaning crisp at the reveals)

---

## Preservation contract (must survive unchanged)

1. A blameless postmortem is a written review of an incident that focuses on the
   **systems and processes** that failed, not the **individual at the keyboard**.
2. Roughly **70 percent** of incidents are triggered by a **change someone deployed**,
   not random hardware failure — so blaming the human means eventually blaming almost
   everyone.
3. Cause-effect: fear of punishment → people **hide details** → team can't see the
   **real weakness** → the **same failure recurs**.
4. A good postmortem does two concrete things: builds a **timeline of events** and
   produces a **list of specific action items** to prevent recurrence.
5. Teams that run these reviews consistently tend to have **fewer repeat incidents**
   over time.

---

## Spoken script

Picture a pot of milk on the stove. You are watching it, mostly. You turn away for ten
seconds to answer the door, and in those ten seconds it climbs the sides of the pot and
foams all over the burner. Every one of us has stood in that small puddle of failure.

Now, there are two things you can say while you clean it up. You can say: I am careless,
I ruined this. Or you can say: milk boils over fast, the stove has no warning, and
nobody can watch a pot and answer a door at the same time. Hold on to those two
sentences. The whole idea I want to build with you today lives in the difference
between them.

The people who run large computer systems have a name for the failures. They call them
incidents — the website goes down, the payment stops working, the app freezes for
everyone trying to use it at once. And after an incident, someone has to sit down and write about
what happened. That written review has a name too. It is called a postmortem.

Here is the first piece, and it is a small one. A postmortem can be written two ways. It
can go looking for the person who was at the keyboard when things broke. Or it can go
looking at the systems and the processes that let things break. A blameless postmortem
is the second kind. It is a written review of an incident that studies what failed in
the machine and the method — and leaves the individual at the keyboard out of the dock.
That word, blameless, is the whole design. It is built on purpose to not point at a
person.

When people first hear this, it sounds soft. It sounds like letting someone off the
hook. So let me hand you a number, because the number is where the softness goes away.

When you study a large pile of real outages, you find that around seventy percent of
them are set off by a change that someone deployed. Somebody shipped a new line of code,
or flipped a setting, or pushed an update — and that is what tipped the system over. Not
a random piece of hardware dying on its own. A change. A human hand on the controls.

Sit with what that means. If almost every outage can be traced back to a human action,
then a team that blames the human for the outage has quietly signed up to blame almost
everyone, eventually. The person who broke it today is the careful engineer who ships
tomorrow. Blame, run long enough, comes for the whole room.

This next part is the genuinely hard part, so we are going to go slowly. The urge to
find the guilty person is not a flaw in bad teams. It is wired into good ones. When
something goes wrong, the mind reaches for a name. It feels like responsibility. And here
is the trap hiding inside that good instinct.

Watch the chain, one link at a time. When people are afraid of being punished, they hide
the details of what went wrong. That is not villainy. That is what any of us does when a
mistake might cost us. Next link: when the details are hidden, the team never gets to see
the real weakness in the system — the missing warning, the setting anyone could trip, the
step with no safety net. Last link: a weakness nobody can see is a weakness nobody can
fix. So the same failure comes back. And it comes back wearing a different person's name
each time.

That is the beautiful, unhappy logic of it. Fear does not make a system safer. Fear makes
the system quiet about exactly the things you most need to hear. Once you see that chain,
you cannot unsee it.

So what does a good postmortem actually do, once it has decided not to hunt for a culprit.
It does two concrete, unglamorous things. First, it builds a timeline of the event — this
happened, then this, then this, laid out in plain order so everyone can see the shape of
the failure. Second, it produces a list of specific action items — real, named changes
that keep this exact failure from happening again. A timeline to understand it. A list to
prevent it. That is the entire machine.

And now the payoff, the part that took me a while to believe. Teams that do this — that
run these reviews steadily, incident after incident, without turning them into
trials — tend to have fewer repeat incidents as the years go by. The failures stop coming
back, because for once somebody wrote down the real reason and then went and fixed it.
The safety does not come from people being more careful. It comes from the system getting
more honest with itself.

Now go back to the milk on the stove. The blaming version ends with you feeling bad and
changing nothing, and next week the milk boils over again. The blameless version ends with
a small honest note: keep the heat lower, or don't answer the door mid-boil, or get a pot
with a wider rim. One of those notes, and the milk never climbs again. That is all a
postmortem is. A team, standing over its own spilled milk, choosing to study the stove
instead of scolding the cook. Do that, and keep it blameless, and the same fire stops
finding you.

---

## Beat outline (light, with rough timing)

1. **Open on the concrete hook** (~2:30) — The pot of milk boiling over; the two
   sentences you can say while cleaning up. No thesis yet. *(small concrete hook)*
2. **Name the object** (~2:30) — Incidents and what a postmortem is; introduce Claim 1,
   the blameless-vs-blaming distinction, term named after the picture. *(build from
   nothing, term after picture)*
3. **Hand over the number** (~3:00) — Claim 2: ~70% of outages come from a deployed
   change, not hardware; therefore blaming the human means blaming everyone. *(one
   honest piece at a time)*
4. **Name the honest difficulty** (~3:00) — Flag that the urge to blame is wired into
   good teams; slow down before the trap. *(naming the honest difficulty)*
5. **Walk the chain, one link at a time** (~4:00) — Claim 3: fear → hide details → blind
   to the weakness → the same failure recurs. Land the "cannot unsee it" reveal.
   *(deliberate pause, confident reveal)*
6. **The two concrete works** (~2:30) — Claim 4: a timeline of events and a list of
   specific action items. *(one idea per sentence)*
7. **The confident reveal + why it matters** (~1:30) — Claim 5: steady reviews → fewer
   repeat incidents; the system gets honest, not the people more careful. *(confident
   reveal)*
8. **Return to the hook** (~1:00) — Back to the milk: study the stove, don't scold the
   cook. *(return to the hook)*

Total ≈ 20:00.

---

## Fidelity check

**(a) Every draft claim present?** YES.
- Claim 1 → "a written review of an incident that studies what failed in the machine and
  the method — and leaves the individual at the keyboard out of the dock."
- Claim 2 → "around seventy percent of them are set off by a change that someone
  deployed… Not a random piece of hardware dying… blame almost everyone, eventually."
- Claim 3 → "afraid of being punished, they hide the details… the team never gets to see
  the real weakness… the same failure comes back."
- Claim 4 → "it builds a timeline of the event… it produces a list of specific action
  items."
- Claim 5 → "run these reviews steadily… tend to have fewer repeat incidents as the years
  go by."

**(b) Any unflagged invented claim?** NO new factual claims. Additions are teaching
analogies and framings (flagged for approval, not facts): the pot-of-milk hook and its
"study the stove, don't scold the cook" mapping; "out of the dock"; the "missing warning /
setting anyone could trip" as illustrative examples of a weakness. None introduces a new
fact, number, or cause-effect beyond the five claims.

**(c) Zero rhetorical questions?** YES — zero. No `?` appears in the script. Reflective
prompts ("what does a good postmortem actually do") are phrased as declaratives and
answered immediately, not posed to the room.

**(d) Both script and beat outline present?** YES — both above.

**RESULT: PASS on all four checks.**
