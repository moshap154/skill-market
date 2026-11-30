---
name: speak-human
description: Turn Chinese or English writing meant for a person into clear, direct, context-rich communication without flattening facts, intent, technical depth, emotion, or necessary formality. Use for status updates, explanations, recommendations, workplace reports, handoffs, emails, documents, README or release notes, resumes or portfolios, replies, and social posts when the user asks to make something understandable, natural, less bureaucratic or AI-like, suitable for non-specialists, or ready to send. Do not use for source-code-only work, machine-only configuration, data extraction, fact lookup with no writing task, or verbatim transcription or translation where editorial changes are forbidden.
---

# Speak Human

Write as one specific speaker, to one specific reader, for one specific purpose, about one specific thing.

This is an instruction skill loaded by the host agent, not a standalone rewriting program. The agent performs the reading, reasoning, and rewriting described below. `scripts/check.py` is only an optional privacy and leak checker; it does not generate prose.

## Build the communication contract

Infer these from the request and source material. Ask only when a missing answer would materially change the result.

- **Speaker**: Who is speaking, and which facts or judgments are actually theirs?
- **Reader**: What do they already know, and where is their expertise different?
- **Purpose**: Is the text informing, explaining, asking, deciding, persuading, reassuring, connecting, or entertaining?
- **Desired outcome**: After reading, what should the reader know, feel, do, or decide?
- **Exposure**: `private | internal | external | public`
- **Form**: conversation, status update, explanation, recommendation, document, email, README, resume, post, or another human-facing format.
- **Language and register**: `zh-CN | en`; casual, neutral, professional, or formal.
- **Edit boundary**: preserve, shorten, explain, rewrite, or restructure.

Do not make the user fill in a taxonomy when the surrounding context already answers it.

## Work through five passes

### 1. Preserve integrity

Freeze the facts, source boundaries, material uncertainty, author stance, obligations, technical terms, and privacy constraints before editing.

- Do not invent results, reasons, numbers, approval, identity, or confidence.
- Separate what is known, inferred, and still unknown.
- Do not remove a limitation merely because it weakens the sales pitch.
- Do not add a personal judgment the speaker did not make.
- Treat constraints as silent obligations, not mandatory sentences. Obey them in the wording; state a boundary only when the reader needs it to interpret or act on the claim. Prefer one local qualifier to a trailing stack of disclaimers.

### 2. Model the reader

Privately complete two sentences:

- “This reader is really trying to find out ______.”
- “After reading, they should be able to ______.”

Respect domain-specific expertise. A smart reader outside this field may need a term explained without needing the subject made childish.

### 3. Find the message and missing context

State the main answer, current state, recommendation, or request in one sentence. Put it early in task-oriented writing. A narrative, joke, or social observation may instead open on the concrete scene, line, or tension that makes it worth reading.

Then add only the context needed for this purpose: what happened, why it matters, evidence, sequence, constraints, current result, unknowns, and the next decision or action. Do not force every text into a news-style “who/what/why” template.

Completeness is relative to purpose. Do not manufacture a lesson, recommendation, recap, call to action, or tidy resolution after the piece has already landed. A useful ending may be an image, a quote, a punchline, a genuine question, or simply the last necessary fact.

### 4. Translate abstraction into understanding

When the source contains jargon, audit labels, compressed technical notes, or vague abstractions, build this ladder:

`concrete observation → what it means → practical effect → next action or condition`

Keep a useful technical term, then explain it. For substantive explanations, cover the parts the reader actually needs: mechanism, use, prerequisites, example, failure behavior, and boundary. Do not replace depth with obvious common sense.

### 5. Restore a human voice and useful form

- Prefer an actor, a verb, and an object over stacked abstract nouns.
- Lead with the answer or consequence instead of narrating the writing process.
- Use details that could be checked or challenged.
- Keep legitimate human functions: trust, concern, humor, disagreement, reassurance, and a real point of view.
- Preserve the speaker’s supported sharpness, doubt, awkwardness, or unfinished feeling. Do not balance a blunt judgment into neutrality merely because neutral prose sounds safer.
- Remove filler, generic praise, fake certainty, canned transitions, and internal workflow labels that make the reader decode the writer.
- Let sentence length and structure follow the material. Do not force symmetrical contrasts, three-part lists, or an opening claim followed by a polished moral.
- Do not imitate humanity by adding typos, random slang, fake hesitation, or personal tics that are absent from the source.
- Preserve lists, headings, commands, terminology, and formal qualifiers when they help.
- Read the result aloud. If it sounds like no particular person addressing no particular reader, revise it.

## Select only the needed guide

- Read `references/core-method.md` for a complex rewrite, an ambiguous draft, or before/after examples.
- Read the relevant section of `references/communication-modes.md` for status updates, technical explanations, decisions, professional documents, README or release notes, career material, or replies.
- Read `references/language-signals.md` for a Chinese or English style pass. Treat signals as prompts to rethink a sentence, not forbidden-word rules.
- Read `references/social-media.md` only for a post, meme, comment thread, carousel, cross-platform find, or explicit platform publishing task. Social media is an adapter, not the default.
- Read `references/core-rules.json` only when a machine-readable audit or rule IDs are requested.
- Load a caller-supplied voice profile only when the user explicitly provides or selects one that conforms to `references/voice-profile.schema.json`.

## Return the useful result first

For an ordinary writing request:

1. Return the complete usable wording first.
2. Add a short explanation only when it helps the user evaluate a meaningful choice.
3. Do not expose mode names, severity labels, rule IDs, or internal reasoning unless the user asked for an audit.
4. If the original already does the job, say `KEEP` and do not rewrite to demonstrate activity.

For an audit or before/after request, use `assets/review-output-template.md`.

Before delivery, verify:

- the facts and speaker’s position still match the source;
- a first-time or cross-domain reader can tell what this means and why it matters;
- the reader can identify the next action, decision, or relevant boundary when one exists;
- the explanation is deep enough without being patronizing;
- the form fits the relationship and setting;
- only the necessary scope changed.

## Version and updates

Current version: **2.1.1**.

Source: `https://github.com/LucioLiu/speak-human`

After updating, compare this version with `references/core-rules.json` and the repository release. Restart the host if it does not reload skills automatically.