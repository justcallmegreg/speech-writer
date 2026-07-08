# Delivery Marks — Design

**Date:** 2026-07-08
**Status:** Approved (via iterative experiment), implementing
**Extends:** the speech-writer skill (`docs/superpowers/specs/2026-07-08-speech-writer-skill-design.md`)

## Summary

Add an optional **delivery score** output to the skill: a parallel layer of
performance notation set *over the words* of a re-voiced script, telling the speaker
how to deliver each line — **speed, pitch, stress, pauses** — plus a **sentiment**
color/label per beat and a one-line director's note.

The marks encode delivery ONLY. They never change the words, the facts, or the
argument — the existing "substance is sacred" guardrail still holds.

## Notation (custom hybrid — music + IPA)

Marks placed over meaningful words (not every word):

- `«` slower / drawn out · `»` quicker
- `↗` pitch lifts · `↘` pitch falls
- `•` stress — hit this word
- Combinations allowed: `↘•`, `↗•`, `«↘`

Pause glyphs between words (inline, not over a word):

- `|` short pause / breath · `‖` full stop — hold the silence

Sentiment (per beat/stanza — a hue + label + director's note):

- warm · indicting · resolute · grave · clear · rising (extensible)

**Density rule:** ~1–3 marks per line. Mark only tempo shifts, pitch turns, stresses,
and pauses. Never mark every word — density is noise.

## Output modes

The delivery score is **opt-in** (produced when the user asks for delivery marks / a
score, or accepts the offer). Three render forms, chosen to fit the medium:

1. **Inline delivery track (Markdown)** — under each line: `▸ Speed · Tone · Sentiment
   — note`. Terminal-friendly default.
2. **Monospace stave (Markdown code block)** — a marks row aligned above each line.
   True over-the-word in fixed-width; offer when the user wants marks literally above
   words but not an artifact.
3. **HTML ruby score (artifact)** — marks sit over each word via HTML `<ruby>`, with
   sentiment color per stanza and a director's note. The richest, shareable form.
   Canonical template lives in `references/delivery-notation.md`.

## Voice-characteristic delivery

The notation is voice-agnostic, but each voice has a default delivery fingerprint,
captured as a short "Delivery marks" note in each voice file:

- **Visionary** — frequent hard `‖` at climaxes; `↘` on indictments; `«` to open
  ceremonially; measured default uses few marks, firebrand adds `•` and clipped `‖`.
- **Professor** — `|` breath and `«` before the payoff; `↘•` on the confident reveal;
  gentler overall, fewer hard `‖`.

## Architecture / files

- Create `references/delivery-notation.md` — the single source of truth: glyph legend,
  sentiment palette, density rule, the three output modes, and the HTML ruby template.
- Modify `SKILL.md` — add delivery-score as an optional output in step 6, load
  `references/delivery-notation.md` only when producing it, and restate that marks
  never alter substance.
- Modify `voices/visionary.md` and `voices/professor.md` — add a short "Delivery
  marks" section with the voice's default fingerprint.

## Guardrails (unchanged, reaffirmed)

- Marks are delivery-only; words/facts/numbers unchanged.
- Declarative confidence still holds — no rhetorical questions introduced by scoring.
- The score is opt-in; the default output remains script + beat outline.

## Out of scope

- Auto-generating audio / TTS (SSML export is a possible later add, noted only).
- A fourth voice or any change to the two existing voices' content.
