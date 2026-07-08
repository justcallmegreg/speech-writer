# Speech Writer Skill — Design

**Date:** 2026-07-08
**Status:** Approved, ready for implementation planning

## Summary

A Claude skill that **re-voices an existing talk draft** into one of two distinct
spoken-delivery tones, while preserving the draft's substance exactly. The user
brings the content and controls it; the skill changes only *how* it is said.

This is a **style transformer, not a content generator** — in the same spirit as
the existing `consecrate-text` skill (transform style, preserve meaning).

### The two voices

- **The Visionary** — modeled on Andrew Ryan (BioShock): ambitious, ideological,
  rhetorically commanding orator. Distilled from his real transcripts as *technique*,
  never reproduced verbatim.
- **The Professor** — a scientist-teacher archetype (deep expertise, genuinely wants
  to *teach* not just present, contagious passion), seasoned with the styles of
  Richard Feynman, Brian Cox, and Stephen Hawking.

## Use context

- The talks are **real talks the user will deliver** — so output must be *speakable*
  (rhythm, breath, lines that land aloud) and substance-accurate.
- The user **always supplies a draft** and controls the content.
- One voice is **chosen per talk** (not both, not blended).
- Output length is **specified per talk** (lightning / standard / keynote).
- Output is the **spoken script + a light beat outline** (sections, beats, timing).

## Architecture (Approach 1: one skill, two voice files)

```
speech-writer/
  SKILL.md                      # the workflow (orchestration + global guardrails)
  voices/
    visionary.md                # Andrew Ryan style skeleton
    professor.md                # Feynman/Cox/Hawking blend style skeleton
  references/
    ryan-transcripts.md         # raw source lines mined for provenance
```

Rationale: workflow logic lives in one shared place, but each voice is an isolated
file that can be **refined independently** (the "build a skeleton, then refine it"
plan). Only the chosen voice file loads at runtime (token-cheap). Adding a third
voice later is trivial.

## Workflow (encoded in SKILL.md)

1. **Take input:** the draft + chosen voice + optional target length.
2. **Capture audience & context:** who's in the room — background, expertise level,
   what they care about, the setting (conference, internal, investors, students).
   If not supplied, the skill asks a couple of quick questions before writing.
   This calibrates both voices:
   - **Professor** → how much to teach from first principles vs. assume; which
     analogies will land.
   - **Visionary** → which values/aspirations to appeal to; what the stakes are for
     *this* room.
3. **Analyze the draft:** extract the *substance skeleton* — claims, facts, key
   points, argument structure. This is the contract: nothing dropped, nothing
   invented.
4. **Load only the chosen voice file** from `voices/`.
5. **Re-voice:** rewrite in that voice, mapping the user's points onto its
   rhetorical moves, tuned to the audience from step 2, kept *speakable*.
6. **Output:** the **spoken script** + a **light beat outline** (sections, beats,
   timing).
7. **Fidelity check:** confirm every substance point survived; flag anything the
   re-voicing *added* for the user's approval, so no flourish sneaks in an
   unclaimed fact.

## Voice skeleton template (shared by both voice files)

Both files use the same structure so they are comparable and independently
refinable:

1. **Essence** — 2–3 sentences: who this voice is and what it does to a listener.
2. **Rhetorical devices** — named moves, each with a one-line "how to deploy it."
3. **Sentence rhythm & sound** — how sentences are shaped for the ear (length
   variation, stress placement, cadence). This is what makes it speakable.
4. **Diction** — word choices, recurring motifs, and what this voice *never* says.
5. **Structure/arc** — how a talk in this voice opens, builds, and lands.
6. **Calibration knobs** — per-talk dials: Visionary intensity (measured →
   firebrand), Professor depth (accessible → rigorous), warmth, length.
7. **Annotated examples** — short before→after snippets (plain sentence → re-voiced)
   with notes on *why* it works. Visionary examples grounded in Ryan's real
   transcripts; Professor in the Feynman/Cox/Hawking blend.
8. **Anti-patterns** — how the voice fails / tips into parody, so we can avoid it.

## Global guardrails (enforced in SKILL.md, regardless of voice)

- **Substance is sacred** — voice changes *how*, never *what*. Facts, numbers, and
  claims are preserved; additions are flagged for approval.
- **Declarative confidence** — *prefer declarative statements over rhetorical
  questions in both voices.* State how things are as clear, unquestionable
  directives; do not hand the room an open question to argue with. The speaker
  handles criticism live. This sharpens both voices:
  - Visionary → **the flat indictment** ("It is not theft. It is the wage of the
    able.") instead of the accusing rhetorical question.
  - Professor → **the confident reveal** ("Once you see it, you cannot unsee it.")
    instead of "isn't that wonderful?"
- **Style, not copying** — mine Ryan's transcripts to distill *technique*; never
  reproduce his lines verbatim in the user's talk. Keeps the talk the user's own and
  clear of lifting copyrighted dialogue.
- **Speakable** — everything written for the ear and the breath.

## Bootstrapping the skeletons (first implementation work)

- **Visionary:** pull real Andrew Ryan transcripts from the web (Rapture speeches,
  radio broadcasts), save to `references/ryan-transcripts.md` for provenance, then
  distill the technique into `voices/visionary.md`.
- **Professor:** distill the Feynman / Cox / Hawking blend — explanatory habits,
  analogy style, cadence — into `voices/professor.md`, on the archetype base.
- Both begin as **skeletons we refine** by running real drafts through them and
  adjusting.

## Out of scope (YAGNI)

- Generating content/facts from scratch (user always brings the draft).
- Blending or dial-mixing the two voices (one voice per talk).
- Producing full slide decks or speaker-note packages (light beat outline only).
- A third voice (structure allows it later, but not built now).
