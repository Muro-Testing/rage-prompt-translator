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

**[Download ZIP](https://github.com/Muro-Testing/rage-prompt-translator/archive/refs/heads/main.zip)** · [Install](#install) · [Test results](TESTS.md) · [See the xQc examples](EXAMPLES.md)

## Try the two words that started this

```text
$rage-prompt-translator SWARM IT
```

**Normal** uses my original Suggestopedic Prompt Architect instructions. There’s no word cap or fixed outline. **Short** is for when you want the same idea in a sentence or two.

In my first ChatGPT test I got ten specialist roles. Early on, the Codex version gave me a paragraph about dividing up the work. Now it asks who owns each part, what happens when two agents disagree and how to check the final result. [Compare two fresh runs](EXAMPLES.md#swarm-it).

## What if the request is already calm?

Try `Reverse: Build me a local website.` It pushes the agent to compare designs, test the first action on a phone and fix the weakest interaction. Normal looks for useful ideas you might have missed. Both keep exact limits. Short still works sentence by sentence.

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

| You want | Start with | What you get |
| --- | --- | --- |
| A quick reply | `Short:` | One or two sentences per thought. Repeating “fix it” three times still counts as one request. |
| Help explaining a bigger job | `Normal:` | The full original method. The task determines the structure. This is the default. |
| A rant | `Reverse short:` or `Reverse normal:` | Swearing and exaggeration. Check that your limits survived. |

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
Keep Normal mode for this chat.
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

That’s what the generator looks for. It works out what you’re trying to do, spots missing details, adds useful context, chooses how to approach the job and writes a prompt with a way to check the result. The full instructions are inside [the skill](rage-prompt-translator/SKILL.md). You don’t need my old ChatGPT plugin.

[Watch the roll at 15:41](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=941s) · [Compare the replies](EXAMPLES.md) · [Open the skill](rage-prompt-translator/SKILL.md)

Built by **Gyunay Aliev**. Independent project inspired by xQc’s streams. No affiliation or endorsement.

## Ambitious prompting

For open-ended work both voices now consider what the result should let someone do, what evidence could test it and which other field might have a useful technique. Adapted from [Felix Rieseberg’s article](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/). Keep your usual brief or explicitly request a stronger push.

- `Ambitious: Design an interactive exhibit about sound.`
- `Reverse Ambitious: Design an interactive exhibit about sound.`
- `Lens: Regret | Design an interactive exhibit about sound.`

Try one [experimental lens](rage-prompt-translator/references/ambition.md) at a time. Obsession, Rivalry, Alien, Regret, Discovery, Legacy, Impossible, Evolutionary and Taste are directions to test. Their effectiveness is unproven. Short still respects the sentence limit. The translator writes a prompt for another agent to execute.

### What counts as faster?

Try `Ambitious: The export takes 13 seconds. Make it faster.`

The default stretch goal for a measurable speedup is 10,000×. Here that means 1.3 ms for the same export, including the same work. A 12.9-second run is an improvement and still misses the goal. Give your own number to override it. Both voices ask for evidence of what was achieved. When a ratio would mislead, such as “10,000× more engaging”, the prompt proposes a measurable audience test instead. These are targets, never promised gains.

## Test a technique on its own

Use `Pure: Rivalry | Create a 30-second 3D animated advertisement for a bakery.`

Pure sends one [standalone method](rage-prompt-translator/references/pure) and your request to a fresh worker without inherited chat history. The parent returns its answer unchanged. Use Plain for a verbatim control. Only Suggestopedic uses the original Architect. The existing Lens mode still builds on the shared translator. Fresh sessions can still receive host instructions. This is context isolation, not a filesystem sandbox. A host without independent workers must disclose that limitation.
