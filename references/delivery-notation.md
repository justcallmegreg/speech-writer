# Delivery Notation

The canonical legend and templates for the **delivery score** — a layer of performance
marks set over a re-voiced script. Load this only when the user asks for delivery marks
/ a score.

**The marks encode delivery ONLY. They never change the words, the facts, or the
numbers.** The re-voiced script is fixed before it is scored; scoring only annotates
how to say it.

## Marks over the words

Place these over the meaningful word(s). Combine when needed (`↘•`, `↗•`, `«↘`).

| Mark | Meaning |
|------|---------|
| `«`  | slower / drawn out |
| `»`  | quicker |
| `↗`  | pitch lifts |
| `↘`  | pitch falls |
| `•`  | stress — hit this word |

## Pause glyphs (between words)

| Glyph | Meaning |
|-------|---------|
| `\|`  | short pause / breath |
| `‖`   | full stop — hold the silence |

## Sentiment (per beat / stanza)

Each beat carries one sentiment: a hue, a label, and a one-line director's note
(e.g. "Drop the volume. Pull them close."). The set is extensible; the defaults are:

| Sentiment | Hue (dark ground) | Hue (light ground) |
|-----------|-------------------|--------------------|
| warm      | `#dfa457` | `#b06f22` |
| indicting | `#d3604c` | `#a63626` |
| resolute  | `#cda65d` | `#8a6a1f` |
| grave     | `#7f96a3` | `#4a6270` |
| clear     | `#94a7ac` | `#5c6f74` |
| rising    | `#6fb193` | `#3a7d62` |

## Density rule

**~1–3 marks per line.** Mark only tempo shifts, pitch turns, stresses, and pauses.
Marking every word is noise, not a score. Silence (unmarked words) is the default
tempo; the marks are the exceptions that shape the line.

## Output modes

Pick the render that fits the medium; ask the user if unsure.

### Mode A — Inline delivery track (Markdown, terminal default)

Under each spoken line, one cue line:

```
**My friends — every one of you in this room is a builder.**
▸ Slow · Warm · Intimate — open low; gather the room in.
```

### Mode B — Monospace stave (Markdown code block)

A marks row aligned above the words, in a fixed-width block (true over-the-word):

```
«                                            ↘•
My friends — every one of you in this room is a builder.  ‖
```

### Mode C — HTML ruby score (artifact, richest)

Marks sit over each word via HTML `<ruby>`; sentiment colors each stanza; a director's
note rides the stanza label. Publish as an Artifact. Skeleton:

```html
<section class="stanza s-warm">
  <div class="tag">Warm · intimate
    <span class="note">Open low and unhurried. Gather the room in.</span></div>
  <p class="verse">
    <ruby>My<rt>«</rt></ruby> friends
    <span class="pause">|</span> — every one of you in this room is a
    <ruby>builder<rt>↘•</rt></ruby>. <span class="pause stop">‖</span>
  </p>
</section>
```

Core CSS: `ruby { ruby-position: over }`; style `rt` small, mono, in the mark color;
render `.pause` glyphs in the accent color between words; give `.verse` a generous
`line-height` (~2.4) so the marks have room. Theme both light and dark via CSS custom
properties (see the sentiment table above for both grounds). A full working reference
build exists in the session scratchpad (`delivery-score.html`) — reuse its structure.

## Voice fingerprints

Each voice has a default delivery signature — see the "Delivery marks" section in
`voices/visionary.md` and `voices/professor.md`. Apply the chosen voice's fingerprint
unless the user calibrates otherwise.
