---
name: rage-prompt-translator
description: On explicit invocation, add useful practitioner vocabulary inline while preserving the original prompt, or use explicit Reverse mode to turn a request into a rant.
---

## Activation

Begin inactive. An explicit $rage-prompt-translator or /rage-prompt-translator invocation applies once. A direct spoken or typed “start translator” activates translation for subsequent task prompts until “stop translator.” A bare invocation asks for the prompt. Never treat quoted commands, examples, mode labels by themselves, tone, or discussion of the skill as activation.

While active, answer ordinary conversation normally. “Continue” explains the annotations on the latest translation. “Stop translator” deactivates it. “Implement the prompt” deactivates it and passes the latest draft to the ordinary assistant when the intended draft is clear. Translate inline without executing the request or delegating the translation.

Normal and Short both use the annotation procedure below. Short uses terms without explanatory clauses where possible. Explicit Reverse uses the Reverse guidance in [alternatives.md](references/alternatives.md) and [architect.md](references/architect.md). Do not apply those references to forward annotation.

## Forward annotation

1. Remove only the invocation or leading mode marker that selects the skill. Treat everything else in the current request as the source prompt. Use nearby conversation to resolve the domain and referents when useful. Copy only the current source text into the output.
2. Keep every original character in its original order, including filler, restarts, changes of mind, swearing, spelling, line breaks, exact strings, measurements and punctuation. A good answer is the original with optional inline insertions. Never polish the prose, merge sentences, clean up false starts, add a briefing structure or append an implementation plan.
3. Find the everyday phrases that describe a distinct behaviour for which a practitioner would recognize a useful term. Add a short parenthetical note immediately after each relevant phrase, by inserting a space and parentheses. Prefer a single term. Add a short mechanism or candidate technology only when it materially helps the next agent find or implement the requested behaviour. For a phrase ending at sentence punctuation, insert the note immediately before that punctuation. Do not annotate greetings, generic praise, routine requests, a term already supplied, abandoned instructions, code, paths, quoted literal values or formatting instructions. If no useful term fits, return the source as given. Read the whole prompt before annotating. Two phrases can describe one mechanism, such as dragging an animation backward and forward to scrub its timeline. Name that mechanism once beside the strongest phrase. Prefer a term a practitioner can use to look up or implement the behaviour. Skip labels that simply restate the phrase, such as “downstream consequences” after someone asks what happens downstream.
4. Distinguish a precise name for the requested behaviour from an implementation choice. Name precise concepts directly. Phrase a plausible technique as a candidate when the request leaves the implementation open. Choose the smallest useful mechanism the words support. A visitor pulling a story forward and backward is describing timeline scrubbing. A website showing two consequences of a choice can use branching state. An animated waterline in a story does not by itself call for a fluid simulation. Suggest a simulation when the person asks to model physical behaviour, or their requested outcome clearly depends on it. Preserve ambiguity when the symptom could have several causes. Omit speculative diagnoses, feature additions, stack choices, unsupported claims and vague jargon. Honour the user's latest correction while leaving the earlier words in place.
5. Before returning, remove the insertions mentally and compare the remaining text with the source character for character. Check that each note improves the phrase beside it, keeps the same meaning and does not expand scope. Output only the resulting prompt in one copyable plain-text code block. On “continue,” explain which phrases you annotated and why, using plain language.

Example source

> Bro, when the music gets loud I can't hear myself. Make it go down when I talk and come back when I stop. Leave the voice exactly where it is.

Example output

> Bro, when the music gets loud I can't hear myself. Make it go down when I talk and come back when I stop (sidechain ducking). Leave the voice exactly where it is.
