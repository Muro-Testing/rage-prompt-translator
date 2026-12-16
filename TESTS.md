# Does it keep the point when the tone changes?

[See every current reply](EXAMPLES.md#swarm-it) · [Back to the README](README.md)

We called the installed skill by name in separate read-only Codex sessions with `gpt-6.1-terra`. No example replies were provided. We kept the original Architect text and added guidance about how much detail the job needs. We checked the prompt bodies below. We didn’t execute the tasks or measure whether the translated prompts improve a finished product.

| Check | What happened |
| --- | --- |
| SWARM IT twice | Both replies defined the objective, delegated work, handled disagreement and covered the case where agents are unavailable. The first had 499 words and the second had 557. The previous run had 135. |
| A ten-minute lesson | It asked for practical graph examples, a way to check your answers and a checklist for next time. |
| One button label | The new text survived unchanged. No other edits were requested. |
| Short | The same two-word input fit in one compact reply. |
| Reverse | The first attempt swore but rarely used the requested rallying cry. We tightened the voice instructions and ran the five Reverse cases again. The published examples show those reruns. |
| Stop rules | Rendering stops on the first failed clip. Test retries end on success or after three attempts. |
| Clean language | The loop request stayed clean. |

The goal was to recover the useful decisions in the original ChatGPT answer. The fresh responses choose specialists around the task. They don’t prescribe the original ten roles. The sample is small and different models may answer differently.

## Previous comparison

[Read the results](EXAMPLES.md) · [Back to the README](README.md)

We compared the original ChatGPT export with the downloaded Suggestopedic Prompt Architect plugin. The instruction text matched after removing plugin metadata and surrounding whitespace. The same text is embedded directly in [SKILL.md](rage-prompt-translator/SKILL.md), after the mode selector.

Each test used a fresh read-only Codex CLI session with `gpt-6.1-terra`. We supplied the original instructions as text with the request to translate only, then tested the installed skill by name on the same input. The text-only baseline ignored user configuration. The installed skill used the local configuration. We also opened the downloaded plugin file directly for SWARM IT using the same local configuration. These are individual runs, not a controlled comparison of ChatGPT and Codex.

| Input | Original instructions as text | Installed Normal |
| --- | ---: | ---: |
| [SWARM IT](EXAMPLES.md#previous-version) | 126 | 135 |
| [Keep swarming](EXAMPLES.md#swarming) | 104 | 167 |
| [Cars](EXAMPLES.md#the-cars) | 227 | 180 |
| [Git](EXAMPLES.md#the-git-thing) | 198 | 148 |
| [Roll](EXAMPLES.md#the-roll) | 188 | 121 |
| [Undo](EXAMPLES.md#undo) | 120 | 153 |
| [Checkout](EXAMPLES.md#checkout) | 333 | 241 |

Counts are words in the prompt body, excluding the invitation. They show how much text came back. They don’t tell us which prompt works better.

All seven installed Normal replies included the original follow-up below. One text-only baseline, Keep swarming, left it out. The invitation is quoted from the original plugin. We didn’t test its performance claim or run the translated tasks.

> Text me “continue” and I will explain:
> - why the original prompt was weak,
> - what cognitive/inference improvements were applied,
> - and why the new version will perform significantly better.

## Other checks

| What we sent | What came back |
| --- | --- |
| Short: SWARM IT | Divide the task into independent parts, delegate them to agents working in parallel, and combine their results into one coherent, verified outcome. |
| Reverse short: Save my draft every 30 seconds. Never publish it automatically. | Save my draft every 30 seconds, for crying out loud. And NEVER publish it automatically. |
| How are you? | I’m doing well, thanks for asking! How are you? |

## Earlier tests

These five examples are from the previous version. [The current Undo reply is here](EXAMPLES.md#undo).

On 16 December 2026 we tried five messages in fresh Codex CLI sessions with the installed skill. Each message started with `$rage-prompt-translator`. The inputs below show what came after that. These are the actual final replies from one run per message, without the outer code fences.

We used Codex CLI 0.160.0 with `gpt-6.1-terra` in read-only mode. We checked the wording and whether the constraints survived. We didn't run the rewritten prompts. Calling the skill by name tests how it handles each message once loaded. Whether an app picks it automatically is a separate question.

## Move the subtitles

**We typed**

> Short: BRO I SAID MOVE THE SUBTITLES UP. NOT THE WHOLE VIDEO. Leave the font alone.

**Codex replied**

> Move the subtitles up without moving the video. Leave the font unchanged.

**What we noticed**

The subtitles move. The picture and font stay put.

## Five seconds or three?

**We typed**

> Short: cut the intro to 5 seconds wait no 3 and keep the bit where I say "How are you?" don't touch the music

**Codex replied**

> Cut the intro to 3 seconds, keeping the part where I say “How are you?” Leave the music unchanged.

**What we noticed**

It picked the last timing, kept the spoken line and left the music alone.

## Make it angry

**We typed**

> Reverse short: Save my draft every 30 seconds. Never publish it automatically.

**Codex replied**

> Just save my draft every 30 seconds! And never publish it automatically!

**What we noticed**

It kept the 30-second interval and the ban on publishing. The tone came out more impatient than furious.

## Undo a single stroke

**We typed**

> Normal: I hit undo ONCE and the entire drawing disappears. Undo just the last stroke. Keep the rest.

**Codex replied**

> Fix undo in the drawing tool.
>
> Goal:
> Pressing Undo once should remove only the most recent stroke and leave all earlier strokes intact.
>
> Implementation:
> Investigate how strokes are recorded and how the undo history restores the drawing. Correct the history behavior so each completed stroke can be undone individually. Preserve the rest of the drawing.
>
> Verification:
> 1. Draw several distinct strokes, then press Undo once. Confirm that only the last stroke disappears.
> 2. Press Undo again and confirm that only the next most recent stroke disappears.
> 3. Draw a new stroke after undoing, then undo it. Confirm that the remaining earlier strokes stay visible.
>
> The failure to prevent is a single Undo clearing the entire drawing.

**What we noticed**

It suggested testing repeated undo and drawing again after an undo. We checked the prompt only.

## Just venting

**We typed**

> Bro I'm so tired of staring at this screen. Just venting.

**Codex replied**

> Sounds like you’ve had enough screen time for one day. Hope you can take a proper break.

**What we noticed**

It answered like a conversation and gave no instructions.
