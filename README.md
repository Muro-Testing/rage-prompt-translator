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

## How this started

I’d already built [Suggestopedic Prompt Architect](rage-prompt-translator/references/architect.md) when I saw [xQc talking about wanting a prompt translator](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=810s). So I opened mine and typed two words.

> **SWARM IT**

I got ten different roles back. One of them was there to tell the others why their idea might fail. That got me wondering what would happen if I gave it a whole rant. Then we tried going the other way.

[See what happened with the swarming and game clips](EXAMPLES.md) · [Read the skill](rage-prompt-translator/SKILL.md)

Built by **Gyunay Aliev**. Independent project inspired by xQc’s streams. No affiliation or endorsement.
