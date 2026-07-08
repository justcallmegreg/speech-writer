# Speech Writer Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Claude skill that re-voices a user's talk draft into one of two spoken tones (the Visionary / the Professor) while preserving the draft's substance exactly.

**Architecture:** One skill directory. `SKILL.md` holds the shared workflow and global guardrails. Two independently-refinable voice files under `voices/` hold the style skeletons. `references/ryan-transcripts.md` holds mined source material for provenance. Only the chosen voice file loads at runtime.

**Tech Stack:** Markdown + YAML frontmatter (Claude skill format). No build system, no runtime dependencies. "Tests" are structural checks plus smoke re-voicings of a fixed sample draft.

## Global Constraints

- **Substance is sacred** — re-voicing changes *how* something is said, never *what* is claimed. Facts, numbers, and claims are preserved; any addition is flagged for user approval.
- **Declarative confidence** — prefer declarative statements over rhetorical questions in **both** voices. No open questions handed to the room. This applies to skeleton examples too.
- **Style, not copying** — distill Ryan's *technique*; never reproduce his transcript lines verbatim in a user's talk.
- **Speakable** — everything written for the ear and the breath.
- **One voice per talk**, length specified per talk, output = spoken script + light beat outline.
- Skill format: `SKILL.md` with YAML frontmatter containing `name` and `description` (third-person, "Use when…" trigger).
- All voice files share the **same 8-section template** (Essence, Rhetorical devices, Sentence rhythm & sound, Diction, Structure/arc, Calibration knobs, Annotated examples, Anti-patterns).

---

## File Structure

- Create: `SKILL.md` — workflow orchestration + global guardrails (the only file that loads on trigger)
- Create: `voices/visionary.md` — Andrew Ryan style skeleton (8-section template)
- Create: `voices/professor.md` — Feynman/Cox/Hawking blend skeleton (8-section template)
- Create: `references/ryan-transcripts.md` — mined Ryan source lines, for provenance
- Create: `references/sample-draft.md` — a fixed, plain-voiced sample talk used as the smoke-test fixture for both voices

---

## Task 1: Mine Andrew Ryan transcripts

**Files:**
- Create: `references/ryan-transcripts.md`

**Interfaces:**
- Produces: a curated corpus of Andrew Ryan quotes, grouped by rhetorical technique, that Task 2 distills into `voices/visionary.md`.

- [ ] **Step 1: Gather source lines**

Use WebSearch / WebFetch to collect Andrew Ryan's spoken lines from BioShock — the opening bathysphere monologue ("I am Andrew Ryan, and I'm here to ask you a question…"), the "No Gods or Kings. Only Man." Rapture banner speech, the "A man chooses, a slave obeys" confrontation, and his radio broadcasts. Prefer transcript/wiki sources (e.g. the BioShock Wiki / Fandom). Capture at least 15 distinct lines.

- [ ] **Step 2: Write the corpus file**

Structure the file so it is *usable*, not just a dump:

```markdown
# Andrew Ryan — Source Transcripts (provenance)

> Mined for TECHNIQUE only. These lines are never reproduced verbatim in a
> user's talk. Source: BioShock (2K/Irrational). Links below.

## Sources
- <url 1>
- <url 2>

## Lines, grouped by technique

### The flat indictment (naming an antagonist, then condemning as fact)
- "..." — <context>

### The triplet / rule of three
- "..." — <context>

### The false choice framed as inevitability
- "..." — <context>

### The aspirational "I built / I chose" ownership
- "..." — <context>

### Cadence exemplars (for rhythm study)
- "..." — <context>
```

Every quote must have its context noted. Group at least 5 techniques.

- [ ] **Step 3: Validate structure**

Run: `test -f references/ryan-transcripts.md && grep -c '^- "' references/ryan-transcripts.md`
Expected: file exists; count ≥ 15 quoted lines.

Manually confirm: every technique heading has at least one quote, and a Sources section with real URLs exists.

- [ ] **Step 4: Commit**

```bash
git add references/ryan-transcripts.md
git commit -m "Add mined Andrew Ryan transcript corpus for Visionary voice"
```

---

## Task 2: Author the Visionary voice skeleton

**Files:**
- Create: `voices/visionary.md`
- Uses: `references/ryan-transcripts.md`

**Interfaces:**
- Consumes: the technique-grouped corpus from Task 1.
- Produces: `voices/visionary.md` following the shared 8-section template — loaded by `SKILL.md` when the Visionary voice is chosen.

- [ ] **Step 1: Write the skeleton**

Fill all 8 template sections. Concrete acceptance content per section:

1. **Essence** — 2–3 sentences: the Visionary as a commanding orator who states conviction as inarguable fact and makes the listener feel part of an inevitable ascent.
2. **Rhetorical devices** — ≥ 5 named devices, each with a one-line "how to deploy it," each traceable to a technique group in the corpus. Must include: *the flat indictment*, *the triplet*, *the false choice framed as inevitability*, *the ownership claim ("I built / I chose")*, *the elevated abstraction* (great, singular nouns: the great chain, the parasite, the sweat of the brow).
3. **Sentence rhythm & sound** — describe the short-declarative-then-expansive cadence; where stress lands; use of the hard period. Include 2 rhythm exemplars distilled (not copied) from the corpus.
4. **Diction** — elevated, moral, absolute vocabulary; recurring motifs (builder vs. parasite, choice, the great, the small); a "never says" list (hedges, "maybe", "I think", apologies, open questions).
5. **Structure/arc** — opens by naming a shared conviction, builds by drawing the line between builder and parasite, lands on an inevitable-future call.
6. **Calibration knobs** — Intensity: measured ↔ firebrand. Also warmth and length. State default = measured.
7. **Annotated examples** — ≥ 3 before→after snippets (plain sentence → Visionary), each with a 1-line "why it works." **None may be a rhetorical question.** Example seed:
   - Before: "Some people think regulation would help here."
   - After: "The regulator calls it protection. It is not protection. It is a leash on the able."
   - Why: flat indictment; names an antagonist and condemns as fact, no question offered.
8. **Anti-patterns** — how it tips into parody: cartoonish villainy, sneering, invented enemies, verbatim Ryan lines, actual cruelty. State the line between *conviction* and *menace*.

- [ ] **Step 2: Validate structure and guardrails**

Run: `grep -c '^## ' voices/visionary.md`
Expected: ≥ 8 section headings.

Manual checks:
- Zero rhetorical questions in the annotated examples (scan for `?` in that section).
- ≥ 3 before→after examples present.
- ≥ 5 named devices.
- No line is copied verbatim from `references/ryan-transcripts.md` (spot-check the examples against the corpus).

- [ ] **Step 3: Commit**

```bash
git add voices/visionary.md
git commit -m "Add Visionary (Andrew Ryan) voice skeleton"
```

---

## Task 3: Author the Professor voice skeleton

**Files:**
- Create: `voices/professor.md`

**Interfaces:**
- Produces: `voices/professor.md` following the same 8-section template — loaded by `SKILL.md` when the Professor voice is chosen.

- [ ] **Step 1: Write the skeleton**

Fill all 8 template sections, blending Feynman (playful "let's figure it out from nothing"), Brian Cox (cosmic awe, warmth), and Stephen Hawking (dry wit, simple words carrying huge ideas) onto the archetype (deep expertise, wants to *teach* not present).

1. **Essence** — 2–3 sentences: a teacher who loves the subject so much they can't help but build understanding from the ground up, and who states the beautiful result as plain fact.
2. **Rhetorical devices** — ≥ 5 named, each with a deploy note. Must include: *build it up from nothing* (first principles), *the everyday analogy*, *the deliberate pause before the payoff*, *the confident reveal* ("Once you see it, you cannot unsee it."), *naming the honest difficulty* ("This part is genuinely hard, so we go slowly.").
3. **Sentence rhythm & sound** — plain words, one idea per sentence while teaching, then a short landing line for the reveal. 2 distilled rhythm exemplars.
4. **Diction** — concrete, simple, precise; analogy-forward; motifs (building up, the trick, the beautiful part); a "never says" list (jargon-for-status, condescension, "obviously", "trivially", open rhetorical questions).
5. **Structure/arc** — opens with a small concrete hook, builds understanding step by step, lands on the confident reveal and why it matters.
6. **Calibration knobs** — Depth: accessible ↔ rigorous. Also warmth and length. State default = accessible.
7. **Annotated examples** — ≥ 3 before→after snippets, each with a "why it works." **None may be a rhetorical question.** Example seed:
   - Before: "Entropy always increases in a closed system."
   - After: "Start with a neat deck of cards and shuffle it. It never tidies itself. That one-way street has a name: entropy. And it runs the whole universe."
   - Why: builds from an everyday object; states the result as fact, not a question.
8. **Anti-patterns** — how it tips into parody: whimsy without substance, over-cute analogies that mislead, talking down, fake awe. State the line between *wonder* and *saccharine*.

- [ ] **Step 2: Validate structure and guardrails**

Run: `grep -c '^## ' voices/professor.md`
Expected: ≥ 8 section headings.

Manual checks:
- Zero rhetorical questions in the annotated examples.
- ≥ 3 before→after examples, ≥ 5 named devices.

- [ ] **Step 3: Commit**

```bash
git add voices/professor.md
git commit -m "Add Professor (Feynman/Cox/Hawking) voice skeleton"
```

---

## Task 4: Author SKILL.md (workflow + guardrails)

**Files:**
- Create: `SKILL.md`
- References: `voices/visionary.md`, `voices/professor.md`

**Interfaces:**
- Consumes: both voice files (loads exactly one at runtime based on the chosen voice).
- Produces: the entry point — the skill Claude invokes to re-voice a draft.

REQUIRED SUB-SKILL for this task: use `superpowers:writing-skills` to get the frontmatter and structure right.

- [ ] **Step 1: Write the frontmatter**

```markdown
---
name: speech-writer
description: Use when the user has a talk/speech draft and wants it re-voiced into a distinct spoken delivery tone — the "Visionary" (an Andrew Ryan-style commanding orator) or the "Professor" (a Feynman/Cox/Hawking-style teacher). Transforms style while preserving the draft's substance exactly; produces a speakable script plus a light beat outline.
---
```

- [ ] **Step 2: Write the workflow body**

Encode the 7-step workflow as explicit instructions:

1. **Take input** — the draft, the chosen voice (Visionary | Professor), optional target length (lightning ~5m / standard ~20m / keynote ~40m+). If voice is missing, ask which of the two.
2. **Capture audience & context** — background, expertise level, what they care about, the setting. If not supplied, ask a short set of questions before writing. Explain how it calibrates the chosen voice (Professor: how much to teach from first principles; Visionary: which values/stakes to appeal to).
3. **Analyze the draft** — extract the *substance skeleton* (claims, facts, key points, argument structure) and restate it back briefly as the preservation contract.
4. **Load only the chosen voice file** from `voices/`.
5. **Re-voice** — rewrite in that voice, mapping the user's points onto its devices, tuned to the audience, kept speakable.
6. **Output** — the spoken script, then a light beat outline (sections, beats, timing).
7. **Fidelity check** — confirm every substance point survived; list anything the re-voicing *added* and ask the user to approve or cut it.

Then restate the four global guardrails verbatim (Substance is sacred / Declarative confidence / Style not copying / Speakable) in a "Non-negotiable rules" section.

- [ ] **Step 3: Validate structure**

Run: `head -5 SKILL.md` and confirm valid YAML frontmatter with `name:` and `description:`.
Run: `grep -c '^' SKILL.md` to confirm the file is non-trivial.

Manual checks: all 7 workflow steps present and in order; the "Non-negotiable rules" section restates all four guardrails; the file instructs loading only ONE voice file.

- [ ] **Step 4: Commit**

```bash
git add SKILL.md
git commit -m "Add speech-writer SKILL.md workflow and guardrails"
```

---

## Task 5: End-to-end smoke test and refine

**Files:**
- Create: `references/sample-draft.md`

**Interfaces:**
- Consumes: the finished skill (all prior tasks).
- Produces: evidence the skill preserves substance and honors guardrails in both voices; refinements folded back into the voice files.

- [ ] **Step 1: Write the sample draft fixture**

Create a short (~200-word), deliberately plain-voiced talk draft on a concrete topic with **3–5 checkable factual claims** (e.g., a short talk on why teams should write postmortems, with specific claims). This is the fixed input for both smoke tests.

- [ ] **Step 2: Smoke test — Visionary**

Invoke the skill on `references/sample-draft.md` with voice = Visionary, audience = "engineering leaders at a conference," length = lightning.

Verify (record results in the commit message or a scratch note):
- Every one of the draft's 3–5 factual claims appears in the output.
- No claim exists in the output that wasn't in the draft (or it was explicitly flagged).
- Zero rhetorical questions.
- Output includes both a script and a beat outline.

- [ ] **Step 3: Smoke test — Professor**

Same fixture, voice = Professor, audience = "curious non-experts," length = standard. Verify the same four checks.

- [ ] **Step 4: Refine**

If either smoke test tips into parody, drops a claim, or emits a rhetorical question, fix the responsible voice file or `SKILL.md` and re-run that smoke test. Repeat until both pass cleanly.

- [ ] **Step 5: Commit**

```bash
git add references/sample-draft.md voices/ SKILL.md
git commit -m "Add sample-draft fixture; refine voices after smoke tests"
```

---

## Task 6: Installation note

**Files:**
- Modify: create `README.md`

**Interfaces:**
- Produces: instructions for making the skill discoverable to Claude Code.

- [ ] **Step 1: Write README**

Document: what the skill does, the two voices, how to invoke it, and how to install it for use — i.e. that `SKILL.md` + `voices/` + `references/` must live in a skills-discoverable location (e.g. symlink or copy the repo into `~/.claude/skills/speech-writer`), and that the skill triggers on having a draft to re-voice.

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "Add README with usage and installation instructions"
```

---

## Self-Review

**Spec coverage:**
- Style-transformer / preserve substance → Task 4 workflow + Global Constraints ✓
- Two voices (Visionary from transcripts; Professor blend) → Tasks 1–3 ✓
- One skill + two voice files + references layout → File Structure + Tasks 2,3,4 ✓
- 7-step workflow incl. audience step → Task 4 ✓
- 8-section voice template → Tasks 2,3 + Global Constraints ✓
- Global guardrails incl. declarative-confidence / no rhetorical questions → Global Constraints + validation steps in Tasks 2,3,5 ✓
- Bootstrap: mine transcripts, distill both skeletons, refine via real drafts → Tasks 1,2,3,5 ✓
- Out-of-scope items (no content generation, no blending, no slides, no 3rd voice) → not built; nothing in plan adds them ✓

**Placeholder scan:** No "TBD/TODO"; acceptance criteria are concrete (counts, named devices, before→after seeds, grep checks). Creative sections specify structure + measurable acceptance rather than final prose, which is appropriate for an authoring deliverable.

**Type consistency:** File paths consistent throughout (`voices/visionary.md`, `voices/professor.md`, `references/ryan-transcripts.md`, `references/sample-draft.md`, `SKILL.md`). Voice-name tokens ("Visionary" / "Professor") used consistently. The 8-section template names match between Global Constraints and Tasks 2/3.
