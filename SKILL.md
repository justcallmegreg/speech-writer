---
name: speech-writer
description: Use when the user has a talk/speech draft and wants it re-voiced into a distinct spoken delivery tone — the "Visionary" (an Andrew Ryan-style commanding orator) or the "Professor" (a Feynman/Cox/Hawking-style teacher). Transforms style while preserving the draft's substance exactly; produces a speakable script plus a light beat outline.
---

# Speech Writer

## Overview

Re-voice a speech draft into one of two spoken delivery tones without changing what
it claims. The user brings a draft and picks a voice; you keep every fact and
argument intact and rewrite only *how* it is delivered, tuned to the room. Output is
a script written for the ear plus a light beat outline.

**Two voices** (load exactly one at runtime):

- **Visionary** — a commanding orator in the Andrew Ryan mold. States conviction as
  settled fact. File: `voices/visionary.md`.
- **Professor** — a scientist-teacher blending Feynman, Cox, and Hawking. Builds an
  idea from nothing until the room assembles it. File: `voices/professor.md`.

## Workflow

Follow these seven steps in order.

### 1. Take input

Collect three things:

- **The draft** — the raw talk to re-voice.
- **The chosen voice** — Visionary or Professor. If the user did not say which, ask
  which of the two before going further. Do not guess.
- **Target length (optional)** — lightning (~5 min), standard (~20 min), or keynote
  (~40 min+). If unspecified, keep the draft's existing length and note that you did.

### 2. Capture audience & context

Establish who is in the room and the setting: their background, their expertise
level, what they care about, and where/why the talk is given. If the user did not
supply this, ask a short set of questions before writing — do not invent an audience.

Explain that this calibrates the chosen voice:

- **Professor** — how much to teach from first principles versus assume as known;
  which everyday analogies will land for this room.
- **Visionary** — which values and stakes to appeal to; where to set the intensity
  and warmth knobs for this room and topic.

### 3. Analyze the draft (preservation contract)

Extract the **substance skeleton**: every claim, fact, number, key point, and the
argument's structure. Restate this skeleton back to the user briefly as the
**preservation contract** — the fixed set of things the re-voicing must carry through
unchanged. This is what you check against in step 7.

### 4. Load only the chosen voice file

Read **only** the one voice file for the chosen voice from `voices/` — `visionary.md`
for the Visionary, `professor.md` for the Professor. Do not load both. The unchosen
voice is irrelevant to this talk and only dilutes the one you are writing.

### 5. Re-voice

Rewrite the draft in the chosen voice. Map each point from the preservation contract
onto that voice's named rhetorical devices, structure/arc, and cadence, tuned to the
audience from step 2. Keep every line speakable — written for the ear and the breath,
not the page. Honor the voice file's "Never says," anti-patterns, and calibration
knobs.

### 6. Output

Produce two things:

- **The spoken script** — the full re-voiced talk, ready to read aloud.
- **A light beat outline** — the sections and beats in order with rough timing, so the
  speaker can see the shape of the arc at a glance.

**Optional — a delivery score.** If the user asks for delivery marks, a "score," or
help with *how to say it*, add a third output that sets performance marks (speed,
pitch, stress, pauses) over the words, plus a sentiment and a one-line director's note
per beat. When you do this, load `references/delivery-notation.md` for the glyph
legend, the density rule (~1–3 marks per line), and the render modes — inline track,
monospace stave, or an HTML ruby artifact. Score the script *after* it is written; the
marks annotate delivery and never change a single word, fact, or number. Apply the
chosen voice's delivery fingerprint (see its "Delivery marks" section).

### 7. Fidelity check

Confirm that every point in the preservation contract survived the re-voicing intact
— same facts, same numbers, same claims. Then list anything the re-voicing *added*
that was not in the original draft (a framing, an analogy, an example, a stake) and
ask the user to approve it or cut it. Nothing invented ships without approval.

## Non-negotiable rules

These four rules are absolute and apply to every talk, in both voices.

- **Substance is sacred** — re-voicing changes HOW something is said, never WHAT is
  claimed. Facts, numbers, and claims are preserved; any addition is flagged for user
  approval.
- **Declarative confidence** — prefer declarative statements over rhetorical questions
  in both voices. No open questions handed to the room; the speaker handles criticism
  live.
- **Style, not copying** — distill technique; never reproduce a source figure's
  distinctive lines verbatim in the user's talk — not Ryan's transcript lines for the
  Visionary, nor Feynman/Cox/Hawking's for the Professor.
- **Speakable** — everything written for the ear and the breath.
