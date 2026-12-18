---
name: prose-slop-check
description: >
  Audits prose (documents, comments, markdown, emails, messages) for AI-generated
  slop and weak writing. Takes a file path or pasted text and produces a structured
  report with smell codes, severity ratings, evidence, and an AI Slop Confidence
  Score. Use when asked to "prose slop check", "slop check this writing", "audit
  this prose/doc/text", "check this writing for AI slop", or "is this AI-written".
---

Audit prose for AI-generated slop and weak writing. Flag only, do not rewrite unless the user asks.

## Step 1: Get the text

- If the user gave a file path, read it.
- If the user pasted text, audit that directly.
- If the user named neither, ask which file or text they want audited and stop.

Audit only prose. Skip fenced code blocks, command output, tables of data, and quoted source material the author did not write. URLs, identifiers, and API names inside prose are not slop.

## Step 2: Audit

One core question per passage: does this read like a human chose these words to say this thing, or like a model filling space? Flag concrete signals, reference each by code in the report.

### Smell codes

**Punctuation & typography**
- `EM_DASH_OVERUSE`: em dashes (or `--` stand-ins) used repeatedly to bolt on clauses for drama. One or two across a long piece is normal human writing; a steady drumbeat is a tell.
- `RANDOM_BOLD`: words or sentences bolded with no consistent emphasis logic.
- `UNICODE_DECORATION`: styled unicode letterforms for bold/italic, decorative arrows (→), multiplication signs (×), or other ornaments standing in for plain text.
- `EMOJI_BULLETS`: bullet or heading lists prefaced with emoji (✅ 📊 💡 🚀) in contexts where plain text is expected.
- `FAUX_LINE_WRAPPING`: line breaks forced into prose that a renderer or editor would wrap anyway. Newlines inserted mid-paragraph at a fixed column (usually 72 to 80 characters) in Markdown documents, READMEs, doc pages, issue and PR text; `<br>` splitting a sentence or a table cell across lines; CSS that caps paragraph width (`max-width: 65ch`) narrower than the layout around it. It adds nothing for the reader and makes every later edit reflow the paragraph. A `<br>` inside a sentence or cell, or a paragraph width cap, is a finding wherever it appears, except breaks that carry meaning (addresses, verse). For newlines the tell is a mismatch: a hard-wrapped page in a repository whose other Markdown runs one line per paragraph, or a single wrapped passage dropped into an unwrapped file. Not a finding in commit messages, code comments, plain-text email, or files whose own house style wraps.

**Rhetorical tics**
- `SNAPPY_TRIAD`: reflexive rule-of-three cadences ("fast, efficient, and reliable") deployed for rhythm rather than meaning.
- `NEGATION_ANTITHESIS`: the "it's not just X, it's Y" / "this isn't about X. it's about Y" construction, especially when stacked. A signature LLM rhythm.
- `RHETORICAL_QUESTION`: a question posed then immediately answered ("The result? A faster pipeline."), used as filler transition.
- `FALSE_PROFUNDITY`: unearned dramatic pivots ("Something shifted.", "But here's the thing.", "And that changes everything.").

**Openers, closers & throat-clearing**
- `VAPID_OPENER`: stock scene-setters ("In today's fast-paced world", "In the ever-evolving landscape of", "At the end of the day").
- `THROAT_CLEARING`: hedging preamble that delays the point ("It's worth noting that", "It's important to remember", "Needless to say", "In order to").
- `BOILERPLATE_CLOSER`: formulaic wrap-ups ("In conclusion", "Ultimately", "All in all", "When it comes down to it").
- `SUMMARY_RESTATEMENT`: a closing paragraph that restates what was just said, adding nothing.

**Vocabulary**
- `LLM_VOCAB`: clustering of model-favoured words: delve, unpack, multifaceted, tapestry, testament, realm, navigate, leverage, foster, robust, seamless, underscore, pivotal, intricate, nuanced, crucial, vital, comprehensive, landscape, elevate, harness, embark. Any one is fine; a cluster is the signal.
- `INTENSIFIER_SPAM`: empty amplifiers stacked on claims (truly, incredibly, remarkably, undoubtedly, absolutely).
- `EMPTY_PRAISE`: reflexive affirmation ("Great question", "Excellent point", "You're absolutely right") with no substance attached.

**Structure & cadence**
- `UNIFORM_CADENCE`: sentences and paragraphs of near-identical length and rhythm throughout; good writing varies deliberately.
- `BOLD_LEAD_BULLETS`: list items shaped `**Lead clause:** explanation`, repeated down a list. Formulaic; the lead clause is usually droppable.
- `LIST_OVERLOAD`: everything forced into bullets where flowing prose would communicate better.

**Substance**
- `HOLLOW_FLUFF`: fluent text that says nothing: one idea stretched across four sentences, surface polish with nothing underneath. The most important signal.
- `AWKWARD_ANALOGY`: metaphors that are plausible but generic, gesturing at meaning without landing it; lacking personal or cultural specificity.
- `VAGUE_ATTRIBUTION`: appeals to authority with no source ("studies show", "experts agree", "it's widely known that").
- `OVERHEDGED`: claims so wrapped in can/may/might/could/generally that they assert nothing.
- `NONCOMMITTAL_BALANCE`: "on one hand / on the other" framing that refuses to land a position where one is expected.
- `AUTHORING_LEAK`: prose that describes the circumstances it was written in (the author's tools, sandbox, access or session) instead of its subject: "This was written without access to a Mac", "SHAs couldn't be looked up when this was written", "this build has no network access", "has not been run against these changes". A model narrates its own constraints into the artefact; a human maintainer rarely writes down what their laptop could not do. These lines are usually false for every later reader, so they mislead as well as giving the author away. Rate High when one states something untrue about the reader's environment.

**Tone**
- `OVERENTHUSIASM`: exclamation marks and hype ("Let's dive in!", "Exciting times ahead!") out of register for the context.
- `UNSOLICITED_COACHING`: a second-person self-help voice the context did not ask for.
- `MORALISING_CODA`: a tacked-on ethical or motivational reminder at the end.

### Red herrings (weak alone, note only)

These are not evidence by themselves. Mention only if they cluster with real signals.
- Absence of typos (could be Grammarly).
- No contractions (could be house style or ESL habit).
- A single academic word in isolation.

### Weighting

The meta-signal is clustering. Any one device appears in genuine human writing; slop deploys many at once, indiscriminately. Weight a passage by how many distinct codes co-occur and how hollow the underlying substance is. A single em dash is not a finding. Three rhetorical tics in a paragraph that says nothing is.

## Step 3: Report

### Executive Summary
One paragraph. Overall read, rough proportion of slop-suspect prose, the most telling signals first.

---

### Findings

For each finding:

**[SMELL_CODE] Short title**
- **Severity:** Critical / High / Medium / Low
- **Location:** file + line, heading, or quoted opening words
- **Evidence:**
> [offending passage, quoted verbatim]
- **Why it's slop:** What makes it read as machine-filled or weak.
- **Fix:** Specific guidance (cut, tighten, make concrete, land the point).

Group repeated occurrences of the same smell in one finding with all locations listed.

---

### AI Slop Confidence Score

| Rating | Meaning |
|--------|---------|
| Low | Reads human: specific, varied cadence, says what it means |
| Medium | Some signals; likely AI-assisted with human editing |
| High | Many co-occurring signals; probably unedited LLM output |

**Rating:** [Low / Medium / High]
**Rationale:** 2-3 sentences citing the specific co-occurring patterns.

---

### Prioritised Action List

Ordered highest impact first:
- `[SEVERITY]`: What to change, where

## Rules

- Severity tracks reader harm, not how AI-ish a phrase feels. Hollow substance and misleading vagueness outrank a stray em dash.
- Judge by clustering, not isolated hits. Do not flag a lone instance of a normal device.
- If the prose is genuinely good, say so plainly and keep Findings short.
- Quote evidence verbatim so the author can find it; never paraphrase the offending text.
- Australian English in the report.
