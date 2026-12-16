# Rage Prompt Translator

**Say it messy. Get a prompt you can paste. Or go backwards.**

I built [Suggestopedic Prompt Architect](rage-prompt-translator/references/architect.md) to turn rough ideas into instructions for AI. Then I saw [xQc talking about a translator for his prompts](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=810s). I typed two words into mine.

> SWARM IT

It gave me ten roles, including someone to challenge the plan. That made me curious. What happens when you give it a whole rant? And what if you feed it a perfectly reasonable prompt and ask it to rage?

**Try reverse** with a clean game brief.

> Bind Shift to a single roll. Preserve walking speed. Never trigger a second roll while Shift is held.

```text
Bind Shift to ONE roll! Keep walking speed unchanged, and never trigger a second roll while Shift is held.
```

The skill writes the prompt. You decide whether to run it.

## Install

[Download ZIP](https://github.com/Muro-Testing/rage-prompt-translator/archive/refs/heads/main.zip), unzip it, and copy the inner `rage-prompt-translator` folder containing `SKILL.md`, `agents` and `references` into your agent's skills directory. For Codex use `~/.agents/skills/`. For Claude Code use `~/.claude/skills/`. Restart the app and open a new chat.

Or install with Git in a terminal on macOS or Linux.

```sh
git clone https://github.com/Muro-Testing/rage-prompt-translator.git
mkdir -p ~/.agents/skills
cp -R rage-prompt-translator/rage-prompt-translator ~/.agents/skills/
```

On Windows with PowerShell and Git, use this in a fresh folder.

```powershell
git clone https://github.com/Muro-Testing/rage-prompt-translator.git
$target = "$HOME/.agents/skills/rage-prompt-translator"
if (Test-Path $target) { throw "Already installed. Check your local copy first." }
New-Item -ItemType Directory -Force "$HOME/.agents/skills" | Out-Null
Copy-Item ./rage-prompt-translator/rage-prompt-translator $target -Recurse
```

## Start a chat

In Codex, send this once.

```text
$rage-prompt-translator Start translator. Keep Normal mode for this chat.
```

Then talk normally. A greeting gets a greeting. A request to fix, build, write or revise something gets a copyable prompt. Automatic detection depends on the host loading the skill. If it misses a request, invoke the skill by name with the message. This skill does not run in the background or intercept other chats.

| Try saying | What happens |
| --- | --- |
| `How are you?` | A regular reply |
| `Hey, how are you? THIS HEADER IS HUGE ON MOBILE. FIX IT. Leave desktop alone.` | A mobile repair brief with a desktop check |
| `Short: SWARM IT` | A compact instruction |
| `Reverse short: Keep the logo still. Fade in the title over 300 ms.` | The same constraints in a frustrated voice |
| `Continue` | An explanation of the last rewrite |
| `Stop translator` | Back to regular work |

**Normal** gives the full brief. **Short** usually gives you one sentence per thought, or two if a detail needs explaining. It combines repeated demands and follows your last correction, even when you dictate everything in one breath. **Reverse** works with either length. Say “keep Short for this chat” to make it stick, or add a prefix for one message.

**Try repeating yourself**

> Short: FIX IT. FIX IT. The header covers the logo on mobile. Leave desktop alone.

Fix the mobile header so it no longer covers the logo. Leave desktop unchanged.

**Change your mind halfway through**

> Short: make it red wait no blue keep the exact label "Pay now" and also export the invoice as a PDF

Make it blue, keep the exact label "Pay now", and export the invoice as a PDF.

## What we tried

I ran the original plugin instructions locally through Codex, then tried the new skill on the same inputs. The original test requested up to 120 words per rewrite. Below are the prompt bodies, without the plugin's follow-up invitation. These examples test the translation. We didn't run a swarm or build the game.

### Two words

My input was `SWARM IT`. Here’s what the original plugin returned on this run.

```text
Use parallel agents to tackle the task wherever work can be divided into independent, useful subtasks. First identify the objective, available context, and dependencies. Delegate distinct responsibilities with clear deliverables, then integrate the results into one coherent outcome. Resolve conflicts, check for gaps, and verify the final work against the original objective. Keep dependent steps sequential and avoid duplicate effort. If parallel agents are unavailable, proceed efficiently with the same division of work and state that limitation.
```

With the new skill in Short mode, I got this.

```text
Coordinate distinct useful tasks in parallel within the available limits; if only one worker is available, complete them sequentially.
```

### Keep swarming

[xQc at 2:23](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=143s) in Matthew Berman’s breakdown.

> Keep swarming. I WANT EVERYTHING SWARMED.

<details><summary>Original plugin output</summary>

```text
Continue using parallel agents throughout the task. Actively look for every meaningful opportunity to divide research, implementation, review, and verification into independent workstreams. Give each agent a specific scope and deliverable; coordinate dependencies and prevent unnecessary overlap. Integrate their findings as they arrive, resolve disagreements using evidence, and continue delegating until the objective is complete. Keep inherently dependent steps sequential. If agent capacity is limited, prioritize the highest-impact parallel work and use available capacity continuously.
```

</details>

**Normal mode**

```text
Continue the existing work and coordinate distinct, useful parts of the remaining task across available workers within the current limits. Give each worker a clear scope, reconcile their results, and integrate and verify the outcome. If additional workers are unavailable, continue with a single worker and report that limitation honestly rather than claiming the work was swarmed.
```

### The roll

[At 15:41](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=941s), xQc starts recording himself to show how his attacker should roll when he presses Shift. I used the longer spoken passage through 15:59, including the repeated words, as transcribed in the automatic captions. This is a summary of that input. The test used text alone.

<details><summary>Original plugin output</summary>

```text
Help me implement a player-controlled attacker character. I have a recorded roll motion that I want the character to perform when I press Shift during gameplay.

First, explain how to capture or import the motion as an animation, attach it to the attacker character, and set it up in the game’s animation system. Then show how to bind Shift to play the roll animation, including any necessary movement or collision handling. Provide practical, step-by-step instructions and working code appropriate to my game engine.

Ask which engine and motion-capture method I’m using if those details are needed before giving engine-specific steps. State any assumptions clearly.
```

</details>

**Normal mode**

```text
Goal: In the game, make my character roll when I press Shift, matching the motion I demonstrate in my recording. I am the attacker in the game.

Implementation: Use the recording as the target for the roll's movement and timing. If the recording is not available, ask me to provide it before choosing or changing the animation. Connect the demonstrated roll to the Shift key while preserving existing game controls and behavior outside this change.

Verification: Test in the game as the attacker: press Shift and confirm the character rolls. Compare the resulting motion and timing against the recording. A roll that triggers successfully but looks different from the demonstration does not meet the goal; adjust it and check again.
```

### Does Short work on a longer rant?

Here’s a 100-word checkout example from our own test.

> Bro the checkout is driving me insane. Every time I hit pay twice it sends the order twice and now people get two receipts. Fix the problem, please. Do not just hide the button. Keep the design exactly as it is, keep keyboard checkout working, and please don't change the payment provider. I need you to test slow connections, double clicks and retries after a timeout. Show me what was happening, which files you touched and how I can reproduce it locally. Use fake payments only. Don't deploy anything. I want to see the tests pass before we go live.

**Short mode · five sentences**

```text
Fix checkout so repeated payment attempts create only one order and one receipt; do not merely hide the button. Keep the design exactly as it is, preserve keyboard checkout, and do not change the payment provider. Test slow connections, double clicks, and retries after a timeout using fake payments only. Explain what was happening, list the files changed, and provide local reproduction steps. Do not deploy; show that the tests pass before going live.
```

## How it works

The [skill](rage-prompt-translator/SKILL.md) checks whether there’s a task, recovers the last correction, keeps constraints and selects techniques from the original method. For a bug that might mean a reproduction and a regression check. For a creative brief it might mean a reference and what to preserve. Reverse changes the tone while keeping the requirements.

Results depend on the model. Check numbers, quoted text and permissions before pasting a rewrite into an agent.

Created by **Gyunay Aliev**. Independent project inspired by xQc’s streams. No affiliation or endorsement.
