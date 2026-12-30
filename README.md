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

**[Download ZIP](https://github.com/Muro-Testing/rage-prompt-translator/archive/refs/heads/main.zip)** · [Install](#install) · [Before and after](#before-and-after-from-my-tests) · [Test results](TESTS.md) · [See the xQc examples](EXAMPLES.md)

## Before and after, from my tests

Screenshots from the video where I built all of this: **[watch it on YouTube](https://youtu.be/w7cnaUG6aHc)**. These are my own runs. Yours will come out differently.

### A car game, from one sentence

<table>
<tr><td align="center" valign="top"><img src="images/game-1-first.jpg" alt="First version of the car game, flat 2D hills" width="100%"><br><sub>1. First version</sub></td><td align="center" valign="top"><img src="images/game-2-after.jpg" alt="Upgraded 2D game with a sunset and more systems" width="100%"><br><sub>2. After Wow mode</sub></td></tr>
<tr><td align="center" valign="top"><img src="images/game-3-3d.jpg" alt="3D version of the game in a desert" width="100%"><br><sub>3. Then 3D</sub></td><td align="center" valign="top"><img src="images/game-4-final.jpg" alt="Final game with a truck in a forest" width="100%"><br><sub>4. Final</sub></td></tr>
</table>

### An off-road website

<table>
<tr><td align="center" valign="top"><img src="images/site-1-first.jpg" alt="First website, Beyond the pavement" width="100%"><br><sub>1. First version</sub></td><td align="center" valign="top"><img src="images/site-2-after.jpg" alt="Second website, Get dirty" width="100%"><br><sub>2. After Wow mode</sub></td></tr>
<tr><td align="center" valign="top"><img src="images/site-3-3d.jpg" alt="Third website, Hell's Revenge with a 3D jeep" width="100%"><br><sub>3. Reimagined</sub></td><td align="center" valign="top"><img src="images/site-4-final.jpg" alt="Final website, Into the wild" width="100%"><br><sub>4. Final</sub></td></tr>
</table>

### A video edit, by complaining

<table>
<tr><td align="center" valign="top"><img src="images/edit-1-raw.jpg" alt="Raw footage of me sitting in the garden" width="100%"><br><sub>1. Raw footage</sub></td><td align="center" valign="top"><img src="images/edit-2-after.jpg" alt="First edit, a vertical ad with captions" width="220"><br><sub>2. First edit</sub></td><td align="center" valign="top"><img src="images/edit-3-final.jpg" alt="Edit with holographic dashboards around me" width="100%"><br><sub>3. After more complaining</sub></td></tr>
</table>

### A landing page for this translator

<img src="images/landing-page.jpg" alt="Landing page that says Type angry, prompt smart" width="100%">

## New: Selective mode and Wow mode

They come in a second skill in this repo, `rage-prompt-translator-selective`. Type `$rage-prompt-translator-selective` in Codex, or `/rage-prompt-translator-selective` in Claude Code, followed by what you want.

### Selective mode (the default)

It keeps your own words and changes only the parts where you describe something technical in everyday language.

```text
$rage-prompt-translator-selective Bro, when the music gets loud I can't hear myself. Make it go down when I talk and come back when I stop. Leave the voice exactly where it is.
```

> Bro, when the music gets loud I can't hear myself. Apply dialogue-triggered ducking to the music bed so it drops under my speech and returns to its previous level when I stop. Leave the voice exactly where it is.

### Wow mode

For when something looks boring and you don't know what to ask for. Add `wow`. It searches the web and gives you a numbered list of techniques people in that field use. It doesn't build anything yet.

```text
$rage-prompt-translator-selective wow This game looks so flat and boring, the car feels like a box sliding, make it crazy.
```

If something is already built, it first asks: **improve** it or **reimagine** it? Improve adds the techniques to what you have. Reimagine keeps what it is for and its real content, and is free to change the whole layout and style.

Delete the numbers you don't want, or say `more` or `wilder`. Then say `implement the prompt`.

`continue` explains what was changed. Say "start selective translator" to keep it on, and "stop translator" to switch it off. What comes back is different from run to run, so read it before you use it.

**Install:** download the ZIP and copy the folder `rage-prompt-translator-selective` to `~/.agents/skills/` for Codex or `~/.claude/skills/` for Claude Code. Then restart the app.

If it helps you, a star on this repo would mean a lot.

## All the commands

Each mode has its own command. Type `/name` in Claude Code or `$name` in Codex, then your request.

| Command | What you get |
| --- | --- |
| `rage-prompt-translator` | Normal: the full expert prompt |
| `rage-prompt-translator-reverse` | Your calm request as a rant |
| `rage-prompt-translator-wow` | The full expert prompt plus a researched list of techniques to add |
| `rage-prompt-translator-selective` | Your own words, with only the technical parts rewritten |
| `rage-prompt-translator-selective-reverse` | A rant, through the selective translator |
| `rage-prompt-translator-selective-wow` | Your words plus the researched list |
| `rage-prompt-translator-selective-wow-reverse` | A rant that demands every technique on the list |

**Install all of them:** download the ZIP and copy every `rage-prompt-translator*` folder to `~/.agents/skills/` for Codex or `~/.claude/skills/` for Claude Code, then restart the app. The five extra commands read the two main folders, so keep them side by side.

## Translate once or keep talking

In Claude Code, type `/rage-prompt-translator` followed by your request. In Codex, select Rage Prompt Translator from the skills menu or type `$rage-prompt-translator` followed by your request. Mode names and ordinary messages alone won’t switch it on. Examples below may omit the command for readability.

## Try the two words that started this

```text
$rage-prompt-translator SWARM IT
```

**Normal** uses my original Suggestopedic Prompt Architect instructions. There’s no word cap or fixed outline. **Short** is for when you want the same idea in a sentence or two.

In my first ChatGPT test I got ten specialist roles. Early on, the Codex version gave me a paragraph about dividing up the work. Now it asks who owns each part, what happens when two agents disagree and how to check the final result. [Compare two fresh runs](EXAMPLES.md#swarm-it).

## What if the request is already calm?

Try `$rage-prompt-translator Reverse: Build me a local website.` It pushes the agent to compare designs, test the first action on a phone and fix the weakest interaction. Normal looks for useful ideas you might have missed. Both keep exact limits. Short still works sentence by sentence.

[Compare both villa prompts, a five-minute maths lesson and a strict edit](CREATIVE-TESTS.md)

## Earlier tests with xQc’s actual words

[Watch xQc come up with the translator idea](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=874s) · [How my prompt generator works](#the-prompt-generator)

| What happened on stream | What came back |
| --- | --- |
| [He changed his mind about car blueprints](EXAMPLES.md#the-cars) | Keep the Blender models and paint. Drop the blueprint steps. |
| [He showed how he wanted the character to roll](EXAMPLES.md#the-roll) | Use his recording as the reference and return control after the roll. |
| [He’d heard Git could help](EXAMPLES.md#the-git-thing) | Check whether Git would help before setting it up. |
| [He wanted everything swarmed](EXAMPLES.md#swarming) | Split the work and have agents challenge important assumptions. |

[Read the exact replies and hear the clips](EXAMPLES.md)

## Can I call it halfway through a chat?

Yes. Say you’ve spent ten messages explaining that the camera snaps back behind your jet after a turn. Now type `$rage-prompt-translator Make it smoother without making it feel slow.` The prompt can name the chase camera and carry over your instruction to leave the aircraft physics alone.

Say the same thing while working on a photo gallery and it can focus on the transition between photos instead. All three modes use relevant messages still visible in this chat, including those from before you called the translator. If two things could fit and the choice matters, it asks which one you mean.

## What if you change your mind halfway through?

| What I said | What the skill gave me |
| --- | --- |
| cut the intro to 5 seconds wait no 3 and keep the bit where I say "How are you?" don't touch the music | Cut the intro to 3 seconds, keeping the part where I say “How are you?” Leave the music unchanged. |

It caught the **3 seconds**. It also understood that “How are you?” was the bit I wanted to keep in the video.

## Want to go the other way? 😂

Tell it what you want in the calmest way possible. Add `Reverse:` and see what comes back. **Reverse swears by default.** Add `clean language` if you’re showing it at work.

**What I typed**

> Reverse: Keep rendering until all 12 clips are done. If one fails, stop immediately and show me its filename. Leave the originals alone.

**What came back**

> Keep going, you bastard! Render all 12 clips unless one fails. If a single fucking clip fails, stop immediately and show me its filename.
>
> And leave the originals alone. I want the giga render marathon, not a blender full of source files.

The bit I checked first was the stop rule. If clip three fails, I still want to hear about clip three.

[See the other rants and the clean version](EXAMPLES.md#reverse)

## Which one should I use?

| You want | After the command | What you get |
| --- | --- | --- |
| A quick reply | `Short:` | One or two sentences per thought. Repeating “fix it” three times still counts as one request. |
| Help explaining a bigger job | `Normal:` | The full original method. The task determines the structure. This is the default. |
| A rant | `Reverse:` | A rant that keeps your limits. Ask for a short or clean version if you want one. |

<details>
<summary><strong>Earlier Normal test</strong> · I hit undo ONCE and the entire drawing disappears.</summary>

**What I typed**

> Normal: I hit undo ONCE and the entire drawing disappears. Undo just the last stroke. Keep the rest.

**What came back**

> Fix the drawing app’s undo behavior. Currently, pressing Undo once makes the entire drawing disappear. Each completed stroke should be one undoable action: pressing Undo once must remove only the most recently completed stroke and leave all earlier strokes exactly as they were.
>
> Inspect the existing drawing and history implementation, identify the cause, and fix it within the current architecture. Preserve the existing drawing behavior and any supported redo functionality.
>
> Verify that:
> - Drawing several strokes and pressing Undo once removes only the last stroke.
> - Repeated Undo removes strokes one at a time in reverse order.
> - Undo on an empty history leaves the canvas unchanged.
> - If redo is supported, it restores strokes one at a time, and drawing a new stroke after undo updates the redo history appropriately.
>
> Run relevant tests or add focused coverage for the history behavior, then report the cause, the fix, and how you verified it.

</details>

Sometimes you’re just venting. Here’s what happened when we tried that.

> **Me** · Bro I'm so tired of staring at this screen. Just venting.
>
> **Codex** · Sounds like you’ve had enough screen time for one day. Hope you can take a proper break.

## Install

Already installed? Back up your old skill folder outside your skills directory, then replace the folder with the fresh copy. Merging folders can leave old instructions behind.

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

The assistant writes the prompt in this chat without calling a subagent. Using the skill name alone is a one-time request.

For hands-free use, say **“Start translator”**. You can include the first task in the same breath. The translator stays on for task requests in this chat. If your app misses spoken commands, select the skill and say “Start translator” once.

- **Continue** explains the last translation while active.
- **Stop translator** switches it off without running anything.
- **Implement the prompt** switches it off and starts work on the latest draft.

## Why I tried this with xQc

I was watching [Matthew Berman’s video](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=810s). Lauren was explaining how knowing the right words helps you tell AI what you want. Then [xQc had an idea at 14:34](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=874s). What if he could say it his way and have a translator figure out the technical terms for him?

I’d already built something for that called **Suggestopedic Prompt Architect**. So I opened it and typed two words.

> **SWARM IT**

That was my test. I got ten roles back, including someone to challenge the plan. Then I wanted to see what would happen if I used [xQc’s](https://kick.com/xqc) actual words, especially when he changed his mind halfway through.

## The prompt generator

I call it [Suggestopedic Prompt Architect](rage-prompt-translator/references/architect.md). Say you’re making a game. You record yourself rolling on the floor because it’s easier to show the movement than explain it. You want the character to copy you when you press Shift.

The easy part is picking up the key. The part I care about is **does the character roll the way I showed you?** A roll can work perfectly when you press Shift and still look completely wrong.

That’s what the generator looks for. It works out what you’re trying to do, spots missing details, adds useful context, chooses how to approach the job and writes a prompt with a way to check the result. The full instructions are inside [the skill](rage-prompt-translator/SKILL.md). You don’t need my old ChatGPT plugin.

[Watch the roll at 15:41](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=941s) · [Compare the replies](EXAMPLES.md) · [Open the skill](rage-prompt-translator/SKILL.md)

Built by **Gyunay Aliev**. Independent project inspired by xQc’s streams. No affiliation or endorsement.
