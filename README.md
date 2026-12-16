# Rage Prompt Translator

Ever asked AI to move the subtitles and somehow the whole video moved? 😂

```diff
- BRO I SAID MOVE
- THE SUBTITLES UP.
- NOT THE WHOLE VIDEO.
- Leave the font alone.

+ Move the subtitles up
+ without moving the video.
+ Leave the font unchanged.
```

That’s a real **Short** reply. You tell it what went wrong in your own words. It gives you a prompt you can check and paste into the AI doing the work.

**[Download ZIP](https://github.com/Muro-Testing/rage-prompt-translator/archive/refs/heads/main.zip)** · [Install](#install) · [See all five tests](TESTS.md) · [See the xQc examples](EXAMPLES.md)

## We tried it with xQc’s actual words

[Watch xQc come up with the translator idea](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=874s) · [How my prompt generator works](#the-prompt-generator)

| What happened on stream | What came back |
| --- | --- |
| [He changed his mind about car blueprints](EXAMPLES.md#the-cars) | Keep the Blender models and paint. Drop the blueprint steps. |
| [He showed how he wanted the character to roll](EXAMPLES.md#the-roll) | If the recording is missing, ask for it before picking an animation. |
| [He’d heard Git could help](EXAMPLES.md#the-git-thing) | Our first try jumped straight to installation. We changed the skill and tried again. |
| [He wanted everything swarmed](EXAMPLES.md#swarming) | Split up useful work. If there’s one worker, carry on. |

[Read the exact replies and hear the clips](EXAMPLES.md)

## What if you change your mind halfway through?

| What I said | What the skill gave me |
| --- | --- |
| cut the intro to 5 seconds wait no 3 and keep the bit where I say "How are you?" don't touch the music | Cut the intro to 3 seconds, keeping the part where I say “How are you?” Leave the music unchanged. |

It caught the **3 seconds**. It also understood that “How are you?” was the bit I wanted to keep in the video.

## And yes, you can go backwards 😂

| A perfectly reasonable request | Reverse + Short |
| --- | --- |
| Save my draft every 30 seconds. Never publish it automatically. | Just save my draft every 30 seconds! And never publish it automatically! |

## Which one should I use?

| You want | Start with | What you get |
| --- | --- | --- |
| Something quick to paste | `Short:` | One or two sentences per thought. Repeating “fix it” three times still counts as one request. |
| Help explaining a bigger job | `Normal:` | The goal, what to change and how to check it worked. This is the default. |
| A rant with the same instructions | `Reverse short:` or `Reverse normal:` | The tone changes. Your numbers and limits should stay put. |

<details>
<summary><strong>See Normal in action</strong> · I hit undo ONCE and the entire drawing disappears.</summary>

**What I typed**

> Normal: I hit undo ONCE and the entire drawing disappears. Undo just the last stroke. Keep the rest.

**What came back**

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

</details>

Sometimes you’re just venting. Here’s what happened when we tried that.

> **Me** · Bro I'm so tired of staring at this screen. Just venting.
>
> **Codex** · Sounds like you’ve had enough screen time for one day. Hope you can take a proper break.

## Install

1. [Download the ZIP](https://github.com/Muro-Testing/rage-prompt-translator/archive/refs/heads/main.zip) and unzip it.
2. Open `rage-prompt-translator-main`. Copy the **inner** `rage-prompt-translator` folder, including `SKILL.md`, `agents` and `references`.
3. Put that folder in the location below, then restart your app and open a new chat.

| App | Where the folder goes |
| --- | --- |
| Codex | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |

<details>
<summary>Prefer Git? Show the Codex install commands</summary>

On macOS or Linux, start in a fresh folder.

```sh
git clone https://github.com/Muro-Testing/rage-prompt-translator.git
mkdir -p ~/.agents/skills
test ! -e ~/.agents/skills/rage-prompt-translator && cp -R rage-prompt-translator/rage-prompt-translator ~/.agents/skills/
```

On Windows with PowerShell and Git, use this in a fresh folder.

```powershell
git clone https://github.com/Muro-Testing/rage-prompt-translator.git
$target = "$HOME/.agents/skills/rage-prompt-translator"
if (Test-Path $target) { throw "Already installed. Check your local copy first." }
New-Item -ItemType Directory -Force "$HOME/.agents/skills" | Out-Null
Copy-Item ./rage-prompt-translator/rage-prompt-translator $target -Recurse
```

</details>

## Try it in Codex

Copy this whole block into a new chat.

```text
$rage-prompt-translator Short:
BRO I SAID MOVE THE SUBTITLES UP.
NOT THE WHOLE VIDEO.
Leave the font alone.
```

Want to keep talking without typing the skill name every time? Send this once.

```text
$rage-prompt-translator
Start translator.
Keep Short mode for this chat.
```

Say `Continue` to ask why it rewrote something, or `Stop translator` to go back to regular work. The setting stays in that chat. If your app misses a request, call the skill by name again.

## Why I tried this with xQc

I was watching [Matthew Berman’s video](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=810s). Lauren was explaining how knowing the right words helps you tell AI what you want. Then [xQc had an idea at 14:34](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=874s). What if he could say it his way and have a translator figure out the technical terms for him?

I’d already built something for that called **Suggestopedic Prompt Architect**. So I opened it and typed two words.

> **SWARM IT**

That was my test. I got ten roles back, including someone to challenge the plan. Then I wanted to see what would happen if I used [xQc’s](https://kick.com/xqc) actual words, especially when he changed his mind halfway through.

## The prompt generator

I call it [Suggestopedic Prompt Architect](rage-prompt-translator/references/architect.md). Say you’re making a game. You record yourself rolling on the floor because it’s easier to show the movement than explain it. You want the character to copy you when you press Shift.

The easy part is picking up the key. The part I care about is **does the character roll the way I showed you?** A roll can work perfectly when you press Shift and still look completely wrong.

That’s what the generator looks for. It works out what you’re trying to do, spots missing details, adds useful context, chooses how to approach the job and writes a prompt with a way to check the result. Rage Prompt Translator reads those instructions from the included file. You don’t need my old ChatGPT plugin.

[Watch the roll at 15:41](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=941s) · [Read the four results](EXAMPLES.md) · [Open the skill](rage-prompt-translator/SKILL.md)

Built by **Gyunay Aliev**. Independent project inspired by xQc’s streams. No affiliation or endorsement.
