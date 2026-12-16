# Five things we tried

[Back to Rage Prompt Translator](README.md)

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
