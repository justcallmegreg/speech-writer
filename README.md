# Speech Writer

A Claude Code skill that re-voices a talk or speech **draft** into one of two
distinct spoken delivery tones — without changing what it says.

## What it does

Speech Writer is a **style transformer, not a content generator**. You bring a
draft; Claude rewrites *how* it's delivered while keeping every fact, number, and
argument exactly as you wrote them. It outputs:

- a **spoken script**, written for the ear and ready to read aloud, and
- a **light beat outline** — the sections and beats in order with rough timing, so
  you can see the shape of the arc at a glance.

You control the content. The skill controls the delivery.

## The two voices

Exactly one voice is used per talk.

- **The Visionary** — a commanding orator in the Andrew Ryan (BioShock) mold.
  States conviction as settled, inarguable fact; divides the room into builders and
  doubters; closes on a future presented as a foregone conclusion. Distilled as
  *technique* from a mined transcript corpus — never a copy of Ryan's actual lines.
  See `voices/visionary.md`.
- **The Professor** — a scientist-teacher blending Feynman, Cox, and Hawking.
  Builds an idea from first principles until the room assembles it themselves, then
  simply names it. Warm, patient, and a little astonished by the material. See
  `voices/professor.md`.

Each voice file documents its rhetorical devices, sentence rhythm, diction, a
four-beat structure/arc, calibration knobs (e.g. intensity/warmth or
depth/warmth), annotated before → after examples, and anti-patterns to avoid.

## How to invoke it

Give Claude:

1. **The draft** — the raw talk to re-voice.
2. **Which voice** — Visionary or Professor. If you don't say, Claude will ask; it
   won't guess.
3. **Target length** (optional) — lightning (~5 min), standard (~20 min), or
   keynote (~40 min+). If you skip this, the draft's existing length is kept.

Claude will then ask a short set of **audience questions** (who's in the room,
their background/expertise, what they care about, and the setting) to calibrate
the voice — e.g. how much the Professor should teach from scratch, or which
stakes the Visionary should lean on.

From there, Claude extracts a **preservation contract** (every claim, fact, and
the argument's structure) from your draft, re-voices it, and — before handing back
the final output — runs a **fidelity check**: confirming nothing from the contract
was lost, and flagging anything the rewrite *added* (a framing, an analogy, an
example) for you to approve or cut.

## Guardrails

- **Substance is sacred** — re-voicing changes HOW something is said, never WHAT
  is claimed. Any addition is flagged for your approval before it ships.
- **Declarative confidence** — both voices prefer statements over rhetorical
  questions. No open questions handed to the room; the speaker handles criticism
  live.
- **Style, not copying** — techniques are distilled from source material (e.g. the
  Ryan transcripts), never reproduced verbatim.
- **Speakable** — every line is written for the ear and the breath, not the page.

## Installation

For Claude Code to discover this skill, the skill directory — `SKILL.md`,
`voices/`, and `references/` — needs to live somewhere Claude Code looks for
skills, such as `~/.claude/skills/`.

Symlink this repo in (recommended, so updates here are picked up automatically):

```bash
mkdir -p ~/.claude/skills
ln -s /Users/greg/Workspaces/Personal/speech-writer ~/.claude/skills/speech-writer
```

Or copy it instead if you'd rather have an independent snapshot:

```bash
cp -r /Users/greg/Workspaces/Personal/speech-writer ~/.claude/skills/speech-writer
```

Once discoverable, the skill triggers automatically whenever you have a talk or
speech draft you want re-voiced — just share the draft and say which voice you
want (or let Claude ask).

## Reference material

- `references/ryan-transcripts.md` — the mined transcript corpus behind the
  Visionary voice.
- `references/sample-draft.md`, `references/smoke-visionary.md`,
  `references/smoke-professor.md` — a sample input draft and its two end-to-end
  smoke-test outputs, one per voice.

## Design docs

- Design spec: `docs/superpowers/specs/2026-07-08-speech-writer-skill-design.md`
- Implementation plan: `docs/superpowers/plans/2026-07-08-speech-writer-skill.md`
