# What happened when we tried xQc’s prompts?

[Back to the skill](README.md) · [Watch Matthew Berman’s breakdown](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=874s) · [xQc on Kick](https://kick.com/xqc)

We listened to the clips, checked the captions against the audio and ran xQc’s words through Rage Prompt Translator in Codex. The short quotes below are excerpts. We’ve described the rest of each input in our own words and kept the actual replies below. We added the mode names ourselves.

## The cars

**Normal mode**

[2:53](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=173s) · [3:37](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=217s) · [3:58](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=238s)

**“Forget all about that.”**

He wants the AI team to build real cars in Blender. He starts describing how to find blueprints, turn them into parts and finish the cars with textures and paint. Then he takes back the blueprint idea. We joined his car instructions across the edits, leaving out the commentary and smoothing a few hesitations.

> Coordinate the available AI team to create high-quality 3D models of real cars in Blender.
>
> Goal
> Research real cars online and use reliable visual references to model them accurately. Produce finished models with textures, colors, and paint styles.
>
> Implementation
> - Select real cars and collect suitable reference images and information. Record the sources used for each car.
> - Create and assemble the cars in Blender, including their visible parts and distinguishing details.
> - Apply textures, materials, colors, and paint styles appropriate to each car.
> - Upload the finished assets to [destination], including the Blender files and any required texture files. If the destination or car selection is unclear, ask before uploading.
> - Do not use the previously proposed blueprint workflow; that instruction was withdrawn.
>
> Verification
> Compare each finished model with its references, checking proportions, recognizable details, materials, and paint. Open the delivered files to verify that geometry and textures are present and linked correctly. Flag missing references, textures, or unfinished details rather than presenting the model as complete.

**What stood out** was that it kept the cars and dropped the blueprint workflow. It suggested reference images instead. That’s the skill’s interpretation of what he still wanted. It didn’t know where the files should go, so it left a placeholder.

## The roll

**Normal mode**

[15:41](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=941s) · **“I want him to roll.”**

He’s recording a movement he wants the attacker to copy when he presses Shift. We supplied his spoken instructions through the start of the demonstration. The skill didn’t see the recording.

> Goal:
> Make the attacker character roll in the game when I press Shift. The roll should match the motion I demonstrate in my recording.
>
> Implementation:
> - Use my recording as the reference for the attacker’s roll.
> - Connect the Shift key to the roll action in the existing game.
> - Preserve the character’s existing controls and behavior.
> - If the recording is not available, ask me to provide it before choosing or creating the roll animation.
>
> Verification:
> - In the game, press Shift and confirm the attacker rolls in a way that matches the recording.
> - Check that normal movement and other existing controls still work.
> - Check that pressing Shift does not leave the character stuck in the roll or prevent control from returning afterward.

The useful bit here is the missing recording. Without it, an agent could make a working roll that looks nothing like the one he showed.

## The Git thing

**Short mode**

[13:06](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=786s) · **“Do the Git thing.”**

He’s heard Git could help with the load, but he isn’t sure what Git does. We left the muted words out.

**First run**

> Check whether Git is installed and install it if needed. Assess whether using Git would improve loading in this project, and configure or use it if appropriate.

That got ahead of him. We still didn’t know what was slow. So we changed the skill to check a proposed fix first when the speaker doubts it and the problem is unclear. We ran the same words again.

**After the change**

> Clarify what “the load” refers to and check whether Git would help before making changes. If it is relevant, install or run Git as appropriate and explain what you did in simple terms.

## Swarming

**Short mode**

[2:27](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=147s) · **“Keep swarming. I want everything swarmed.”**

We included the next line about his willingness to spend tokens.

> Keep using a swarm of agents throughout the work: delegate useful, distinct tasks in parallel whenever possible, within the available limits. I’m willing to spend the tokens needed; if agents aren’t available, continue the work yourself.

It kept the request for parallel work. It didn’t specify how many agents or set a spending limit.

## What we checked

On 16 December 2026 we used fresh read-only Codex CLI sessions with `gpt-6.1-terra` and called `$rage-prompt-translator` by name. The logs show the bundled [Suggestopedic Prompt Architect](rage-prompt-translator/references/architect.md) was read in all five runs, including both Git attempts. We checked the translations, not the effect on a finished game. Different runs can give different answers.

The examples below predate that check. We didn’t verify a separate reference read on those earlier runs.

## Earlier tests with the original plugin and the skill

I ran the original plugin instructions locally through Codex, then tried the new skill on the same inputs. The original test requested up to 120 words per rewrite. Below are the prompt bodies, without the plugin's follow-up invitation. These examples test the translation. We didn't run a swarm or build the game.

### Two words

My input was `SWARM IT`. Here’s what the original plugin returned on this run.

> Use parallel agents to tackle the task wherever work can be divided into independent, useful subtasks. First identify the objective, available context, and dependencies. Delegate distinct responsibilities with clear deliverables, then integrate the results into one coherent outcome. Resolve conflicts, check for gaps, and verify the final work against the original objective. Keep dependent steps sequential and avoid duplicate effort. If parallel agents are unavailable, proceed efficiently with the same division of work and state that limitation.

With the new skill in Short mode, I got this.

> Coordinate distinct useful tasks in parallel within the available limits; if only one worker is available, complete them sequentially.

### Keep swarming

[xQc at 2:23](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=143s) in Matthew Berman’s breakdown.

> Keep swarming. I WANT EVERYTHING SWARMED.

<details><summary>Original plugin output</summary>

> Continue using parallel agents throughout the task. Actively look for every meaningful opportunity to divide research, implementation, review, and verification into independent workstreams. Give each agent a specific scope and deliverable; coordinate dependencies and prevent unnecessary overlap. Integrate their findings as they arrive, resolve disagreements using evidence, and continue delegating until the objective is complete. Keep inherently dependent steps sequential. If agent capacity is limited, prioritize the highest-impact parallel work and use available capacity continuously.

</details>

**Normal mode**

> Continue the existing work and coordinate distinct, useful parts of the remaining task across available workers within the current limits. Give each worker a clear scope, reconcile their results, and integrate and verify the outcome. If additional workers are unavailable, continue with a single worker and report that limitation honestly rather than claiming the work was swarmed.

### The roll

[At 15:41](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=941s), xQc starts recording himself to show how his attacker should roll when he presses Shift. I used the longer spoken passage through 15:59, including the repeated words, as transcribed in the automatic captions. This is a summary of that input. The test used text alone.

<details><summary>Original plugin output</summary>

> Help me implement a player-controlled attacker character. I have a recorded roll motion that I want the character to perform when I press Shift during gameplay.
>
> First, explain how to capture or import the motion as an animation, attach it to the attacker character, and set it up in the game’s animation system. Then show how to bind Shift to play the roll animation, including any necessary movement or collision handling. Provide practical, step-by-step instructions and working code appropriate to my game engine.
>
> Ask which engine and motion-capture method I’m using if those details are needed before giving engine-specific steps. State any assumptions clearly.

</details>

**Normal mode**

> Goal: In the game, make my character roll when I press Shift, matching the motion I demonstrate in my recording. I am the attacker in the game.
>
> Implementation: Use the recording as the target for the roll's movement and timing. If the recording is not available, ask me to provide it before choosing or changing the animation. Connect the demonstrated roll to the Shift key while preserving existing game controls and behavior outside this change.
>
> Verification: Test in the game as the attacker: press Shift and confirm the character rolls. Compare the resulting motion and timing against the recording. A roll that triggers successfully but looks different from the demonstration does not meet the goal; adjust it and check again.

### Does Short work on a longer rant?

Here’s a 100-word checkout example from our own test.

> Bro the checkout is driving me insane. Every time I hit pay twice it sends the order twice and now people get two receipts. Fix the problem, please. Do not just hide the button. Keep the design exactly as it is, keep keyboard checkout working, and please don't change the payment provider. I need you to test slow connections, double clicks and retries after a timeout. Show me what was happening, which files you touched and how I can reproduce it locally. Use fake payments only. Don't deploy anything. I want to see the tests pass before we go live.

**Short mode · five sentences**

> Fix checkout so repeated payment attempts create only one order and one receipt; do not merely hide the button. Keep the design exactly as it is, preserve keyboard checkout, and do not change the payment provider. Test slow connections, double clicks, and retries after a timeout using fake payments only. Explain what was happening, list the files changed, and provide local reproduction steps. Do not deploy; show that the tests pass before going live.
