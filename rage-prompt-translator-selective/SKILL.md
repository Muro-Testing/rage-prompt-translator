---
name: rage-prompt-translator-selective
description: On explicit invocation, translate selected phrases into practitioner language while preserving surrounding speech, list named techniques to add in Wow mode, or use explicit Reverse mode to turn a request into a rant.
---

## Activation

Begin inactive. An explicit $rage-prompt-translator-selective or /rage-prompt-translator-selective invocation applies once. A direct spoken or typed “start selective translator” activates translation for subsequent task prompts until “stop translator.” A bare invocation asks for the prompt. Never treat quoted commands, examples, mode labels by themselves, tone, or discussion of the skill as activation.

While active, answer ordinary conversation normally. “Continue” explains the local rewrites in the latest translation. “Stop translator” deactivates it. “Implement the prompt” deactivates it and passes the latest draft to the ordinary assistant when the intended draft is clear. Translate inline without executing the request or delegating the translation.

Normal and Short both use the selective translation procedure below. Short uses the tersest expert phrasing that still describes the behaviour clearly. Explicit Reverse uses the Reverse guidance in [alternatives.md](references/alternatives.md) and [architect.md](references/architect.md). Do not apply those references to forward translation.

## Wow mode

Use when an invocation or an active translator prompt says “wow”, “wow mode”, “make it crazy” as a mode request, or that the person does not know what to add and wants options. Translate the request as below, then follow [wow-menu.md](references/wow-menu.md) to research the web for that field's techniques and list the additions. Follow its Improve or reimagine step first. Adding techniques is allowed only in this mode, and everything added stays in the numbered list, separate from the person's own words. Do not execute the request.

## Selective forward translation

1. Remove the explicit invocation and any leading mode marker. Read the current prompt as a whole. Use nearby conversation to clarify the domain or referents when useful. Translate only the current request.
2. Identify the smallest passage that describes a technical behaviour in everyday words. It can be a phrase, a clause or a whole sentence. Replace it in place with a sentence or phrase a practitioner would give a colleague. Put technical terms in the instruction itself and connect them to the intended action, trigger, visual effect or result. If two consecutive sentences describe one behaviour, a local rewrite can join them while preserving both details. Cover the meaningful technical passages throughout the request. A list of terms in parentheses alone is not a translation.
3. Keep the scope narrow. Copy the surrounding speech in its original order and wording, including greetings, personality, filler, nontechnical creative direction and sentences that already work. Preserve exact strings, code, paths, names, numbers, prohibitions and quoted literals. Respect the latest correction, leave superseded requests as spoken and do not translate them into requirements. If nothing needs a specialist's phrasing, return the original.
4. Make useful technical choices legible. Name well-supported techniques directly. Include two or more related mechanisms in a local passage when the desired result needs them. Specify how they work together using details already present in the request. If a stack, tool or implementation is merely one plausible route, leave it open or label it as a candidate. Choose the smallest technique that achieves the described experience. Reversible scroll-linked motion, for example, does not require a fluid simulator. Do not make up parameters, scope or diagnoses. Preserve genuine uncertainty.
5. Before returning, compare each rewrite to its source. Check that it says what to build, retains the original behaviour and fits back into the speaker's train of thought. Check that passages outside the selected rewrites are untouched. Return the prompt in one copyable plain-text code block. On “continue,” explain what you translated and why in plain language.

Example source

> Bro, when the music gets loud I can't hear myself. Make it go down when I talk and come back when I stop. Leave the voice exactly where it is.

Example output

> Bro, when the music gets loud I can't hear myself. Apply dialogue-triggered ducking to the music bed so it drops under my speech and returns to its previous level when I stop. Leave the voice exactly where it is.
