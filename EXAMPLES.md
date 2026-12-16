# What did we get from SWARM IT?

[Back to the README](README.md) · [Watch xQc describe his idea](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=874s) · [How we tested it](TESTS.md)

I first typed `SWARM IT` into my Suggestopedic Prompt Architect in ChatGPT. It gave me a full protocol with ten roles, independent review and a way to decide between competing solutions. I wanted to see what the same two words would give me in Codex.

We removed the 120-word cap from our old test. The skill contains the original plugin instructions and no sample answers. We didn’t tell it how many sections to write.

## SWARM IT

**Normal in Codex**

> Use a coordinated team of agents to complete the task in the current conversation.
>
> 1. Identify the desired outcome, constraints, and work already completed. If the task is unclear or missing, ask for it before assigning work.
> 2. Divide the work into independent, well-defined subtasks. Assign each agent a clear objective, relevant context, and expected deliverable.
> 3. Run independent work in parallel where the available tools and permissions allow. Keep dependent decisions sequential.
> 4. Coordinate findings, resolve conflicts, and integrate the results into one coherent deliverable. Do not duplicate work unnecessarily.
> 5. Verify the integrated result against the original task and report the outcome, supporting evidence, and any remaining limitations.
>
> If agent delegation is unavailable, say so and complete the work using the available capabilities. Do not claim agents performed work they did not perform.

**Short in Codex**

> Divide the task into independent parts, delegate them to agents working in parallel, and combine their results into one coherent, verified outcome.

<details>
<summary>Same two words with the downloaded plugin opened directly in Codex</summary>

> Act as the lead coordinator for a focused team of specialist agents. Swarm the task or problem established in this conversation.
>
> First, identify the desired outcome, relevant context, constraints, and what a successful result would look like. If the task is unclear, make the most reasonable interpretation from the conversation and state your assumptions briefly. Ask a clarifying question only if the answer is essential to making progress.
>
> Break the work into independent, meaningful subtasks. Assign each one to the specialist best suited to it, with a clear objective and expected deliverable. Run independent work in parallel when actual agent tools are available. Coordinate dependencies and avoid assigning duplicate work unless an independent review would materially improve the result.
>
> If agent tools are unavailable, carry out the specialist perspectives yourself and make clear that the work was performed sequentially rather than by separate agents.
>
> Bring the findings together into one coherent result. Resolve contradictions, check important claims against the available evidence, and identify any remaining uncertainty. Where execution is requested and tools permit it, complete the work and verify the outcome rather than stopping at a plan.
>
> Deliver:
> 1. The completed result or recommended solution.
> 2. The key findings and decisions that support it.
> 3. Any material limitations, unresolved questions, or next actions.

</details>

<details>
<summary>Same two words with the original instructions supplied as text</summary>

> Use a coordinated team of specialist agents to complete the task in the conversation. Identify the desired outcome and divide the work into independent, clearly scoped subtasks where parallel work will help.
>
> Assign each agent a specific responsibility and deliverable. Give each the relevant context and constraints, and avoid duplicating work unless independent verification is useful. Continue any work that does not depend on their results while they operate.
>
> Integrate their findings into one coherent result. Resolve contradictions, verify consequential claims and changes, and address any gaps before delivering. Follow all existing instructions and tool permissions; do not invent agent capabilities or claim delegation occurred if it is unavailable. If the task is unclear, use the available context and ask only for information essential to proceed.

</details>

<details>
<summary>Same skill with higher reasoning effort and verbosity requested</summary>

> Use a coordinated team of agents to tackle the task in the surrounding conversation.
>
> First, identify the objective, constraints, available context, and what a successful result must deliver. Break the work into distinct, parallelizable subtasks. Assign each agent a clear scope, expected deliverable, and relevant context. Keep dependent work in sequence and avoid redundant investigation unless independent verification would be valuable.
>
> Act as the lead coordinator: continue useful work yourself, share material findings between agents, resolve conflicts using evidence, and integrate their results into one coherent outcome. If agents disagree, investigate the underlying issue rather than simply choosing a majority view.
>
> Use the available tools and permissions to complete the task, verify the result with checks appropriate to its nature, and address any failures. Do not invent findings or claim that an agent performed work it did not perform. If agent delegation is unavailable or restricted, carry out the work directly and state that limitation.
>
> Deliver the completed result, the key evidence or checks, and any material limitations. Ask for clarification only if missing information prevents meaningful progress; otherwise, make reasonable assumptions and proceed.

</details>

The Normal reply covered delegation and verification. It didn’t give me the original ten roles or a way to score competing solutions. Opening the downloaded plugin directly in Codex didn’t reproduce that first ChatGPT response either.

## Four clips from xQc

We checked the speech against the audio in [Matthew Berman’s breakdown](https://www.youtube.com/watch?v=I_DQY3v5Hfo). The links point to xQc speaking. We used the spoken requests in our tests and give short excerpts or summaries here. The first two words above were my own test.

## Swarming

[2:27](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=147s) · **“Keep swarming. I want everything swarmed.”**

We included his comment about having the money for tokens. The reply added independent review. It didn’t set a spending limit.

**Normal**

> Use a multi-agent swarm throughout this task. I have the budget for the tokens, so favor thorough parallel work over minimizing token usage.
>
> Break the work into independent subtasks wherever possible and delegate them to agents with clear objectives, relevant context, and concrete deliverables. Use agents for research, implementation, independent review, testing, and verification as appropriate to the task. Continue looking for opportunities to delegate as new work or uncertainties emerge.
>
> Coordinate the agents actively: track their assignments, share relevant findings, resolve conflicting conclusions, and integrate their results into a coherent outcome. Have independent agents challenge important assumptions and review consequential work when useful. Keep dependent steps sequential, and avoid assigning multiple agents conflicting edits to the same files.
>
> Do not stop at a plan or partial result. Continue until the requested work is complete, the results have been checked, and any remaining limitations are clearly reported. If the environment limits the number of agents or prevents delegation, use all available capacity and explain the constraint briefly.

<details>
<summary>Compare with the original instructions supplied as text</summary>

> Use parallel sub-agents throughout this task wherever they can make meaningful independent progress. I’m willing to spend the tokens needed for thorough work.
>
> First, identify the workstreams that can run concurrently, then delegate them with clear objectives, relevant context, and expected deliverables. Use additional rounds of delegation as new independent questions, implementation tasks, or review needs emerge. Assign independent verification or critique where it will improve confidence.
>
> Coordinate the agents’ work, reconcile conflicting findings, and integrate their results into a coherent final outcome. Avoid duplicating work unless independent checking is useful. Handle dependencies in the necessary order, and continue until the task is complete.

</details>

## The cars

[2:53](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=173s) · [3:37](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=217s) · [3:58](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=238s)

We joined his car instructions across the cuts, leaving out the commentary and smoothing some hesitations. He asks for Blender models with different paint finishes, then takes back the idea of using blueprints. The prompt kept the paint and dropped the blueprint steps. It still assumes there’s somewhere to upload the files.

**Normal**

> Act as a team of automotive researchers, 3D artists, and Blender specialists. Create textured, colored 3D models of real cars.
>
> 1. Research real cars online and select suitable reference vehicles. Record each car’s make, model, year, and links to the references used.
> 2. Use the references to model each car in Blender, paying attention to its recognizable proportions, body shape, and distinguishing details. Build the models from separate parts where practical.
> 3. Create and apply materials and textures, including paint, glass, lights, tires, wheels, and interior details where visible. Develop paint and color variants that suit each vehicle.
> 4. Render clear views that show the finished models and their materials. Review the renders for proportion, surface quality, and visual consistency, then refine any obvious issues.
> 5. Organize the Blender files, textures, and renders so each car and its variants are easy to identify. Upload the finished assets to the available destination.
>
> Work with the tools and access available. Report which vehicles and assets were completed, link to the outputs, and identify any limitations or steps that could not be completed.

<details>
<summary>Compare with the original instructions supplied as text</summary>

> Assemble and coordinate a team of AI specialists to create detailed 3D car models in Blender, using real cars as references.
>
> Research real cars online and select suitable examples. For each car, gather and catalog reliable visual references, noting the make, model, year, variant, source, and any uncertainties. Use those references to model the car’s body and recognizable parts in 3D, then apply materials, textures, colors, and paint finishes that suit the chosen vehicle.
>
> Organize the work as a practical production pipeline:
>
> 1. Assign clear responsibilities for research, reference cataloging, 3D modeling, materials, rendering, and quality review.
> 2. Choose an initial car and explain why it is a good starting point. If I have already provided car choices, use those instead.
> 3. Build and organize the Blender project, keeping major parts and materials editable.
> 4. Create polished renders that show the finished model from useful angles.
> 5. Review the model against the references, correct visible inaccuracies, and document any limitations.
> 6. Provide the Blender project, renders, reference catalog, and any texture assets needed to open the project correctly. Upload the deliverables if an upload destination is available; otherwise, provide their file locations and ask where they should be uploaded.
>
> Use available tools to carry out the work, and report progress and completed deliverables accurately. Do not use or research blueprints; I withdrew that part of the request.

</details>

## The Git thing

[13:06](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=786s) · **“Do the Git thing.”**

He’s heard Git could help with the load. We left the muted words out. The reply asks the agent to check whether Git would help and keeps uploads and commits behind approval.

**Normal**

> Help me determine whether Git is useful for this project and set it up if appropriate. I’m unfamiliar with Git, and I’ve heard it might help with “the load,” but I don’t know what that means.
>
> First, inspect the project and check whether Git is installed and whether the project already uses it. Explain briefly what Git does and whether it would help with the kind of load you find here; don’t assume it improves performance.
>
> If Git is suitable, install it only if needed, then set up or use a local repository while preserving existing files and any existing Git history. Review files that should be excluded before creating a commit. Don’t connect to a remote service, upload files, or create a commit without explaining those steps and getting my approval.
>
> Tell me what you found, what you did, and any practical next step in plain language.

<details>
<summary>Compare with the original instructions supplied as text</summary>

> You are a software engineer helping a nontechnical user who has been told that Git might improve “the load.” Investigate what they mean in the context of the current project, then take the appropriate action.
>
> 1. Inspect the project and its existing setup. Check whether Git is installed and whether the project is already a Git repository.
> 2. Determine whether Git is relevant to the loading problem or whether the advice may refer to something else, such as Git LFS, deployment, or retrieving project files. Do not assume Git itself will make the application load faster.
> 3. If Git is needed and available, use it for the specific task that benefits the project. If it is missing, install it only if installation is supported and authorized in the current environment; otherwise, provide the exact next step needed.
> 4. Preserve existing work. Do not overwrite files, discard changes, commit, push, or modify a remote repository without clear authorization.
> 5. Verify the result and explain in plain language what you did, what Git is, and whether it addresses the loading issue. If the intended task remains unclear after inspecting the project, ask one concise question that identifies the available options.

</details>

## The roll

[15:41](https://www.youtube.com/watch?v=I_DQY3v5Hfo&t=941s) · **“I want him to roll.”**

He’s recording the movement he wants the attacker to copy. We used his words through the start of the demonstration. We didn’t give the model a video. The reply kept the recording as the target and included the return to normal control.

**Normal**

> Help me add a roll action to my game’s attacker character.
>
> I’ll record myself performing the motion and provide the recording as the reference. When I press Shift during gameplay, I want the attacker to roll in the same way.
>
> Inspect the existing game project and the recording first. Then implement the action using the project’s current engine, input system, character controller, and animation workflow. Match the recorded motion as closely as the available tools and footage allow.
>
> Make sure pressing Shift triggers one complete roll, the character returns smoothly to normal control afterward, and the action works with the existing movement and animations. Test it in the game and explain any limitations or missing assets that prevent a faithful match.

<details>
<summary>Compare with the original instructions supplied as text</summary>

> Act as a game development assistant. Help me make my player character perform a roll when I press the Shift key during gameplay.
>
> The motion I demonstrate in my recording is the reference for how the roll should look. Use the recording to identify the intended movement if it is available; otherwise, ask me to provide it or describe the movement.
>
> First, identify the game engine, the player character setup, and whether a roll animation already exists. If that information is unavailable, ask the fewest questions needed or clearly state your assumptions.
>
> Then give me practical, step-by-step instructions and any required code to:
>
> 1. Detect a Shift key press.
> 2. Trigger the character’s roll animation and movement.
> 3. Prevent the roll from repeatedly triggering while the key is held or another roll is already in progress.
> 4. Return the character to normal control when the roll finishes.
> 5. Test the result in the game and adjust its speed, distance, and timing to match the demonstrated motion.
>
> Explain where to put each script or setting, and keep the instructions suitable for someone who may be new to game development.

</details>

## Two everyday tests

These last two are our own examples.

## Undo

> I hit undo ONCE and the entire drawing disappears. Undo just the last stroke. Keep the rest.

**Normal**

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

<details>
<summary>Compare with the original instructions supplied as text</summary>

> Fix the drawing editor’s undo behavior.
>
> When I press Undo once, remove only the most recent completed stroke. Every earlier stroke must remain visible and unchanged. Repeated Undo actions should remove strokes one at a time, in reverse order.
>
> Inspect how strokes are stored and how undo history is recorded. Fix the underlying history or state update so a single stroke is one undoable action, rather than clearing or replacing the entire drawing. Preserve the existing drawing behavior and avoid unrelated changes.
>
> Verify the fix by drawing several strokes, pressing Undo once, and confirming that only the last stroke disappears. Also check that repeated Undo actions work correctly and that Undo on an empty drawing does not cause an error.

</details>

## Checkout

> Bro the checkout is driving me insane. Every time I hit pay twice it sends the order twice and now people get two receipts. Fix the problem, please. Do not just hide the button. Keep the design exactly as it is, keep keyboard checkout working, and please don't change the payment provider. I need you to test slow connections, double clicks and retries after a timeout. Show me what was happening, which files you touched and how I can reproduce it locally. Use fake payments only. Don't deploy anything. I want to see the tests pass before we go live.

**Normal**

> Act as a senior software engineer fixing a duplicate-order defect in an existing checkout.
>
> Customers can submit payment twice, resulting in duplicate orders and receipts. Investigate the checkout and payment flow, reproduce the cause, and implement a fix that prevents duplicate processing. Do not assume the duplicate submissions originate only from mouse clicks; consider keyboard submission, concurrent requests, retries, and uncertain outcomes after a timeout.
>
> Requirements:
> - Preserve the existing design and keyboard checkout behavior.
> - Keep the current payment provider.
> - Do not rely solely on hiding or disabling the pay button. Ensure duplicate requests are handled safely in the server and payment flow, using the existing provider’s capabilities where appropriate.
> - Handle retries after a timeout without creating a second order, payment, or receipt when the original attempt succeeded.
> - Use fake payments only. Do not deploy or make live payment requests.
>
> Add and run meaningful tests covering slow connections, rapid double clicks or submissions, and retries after a timeout. Include concurrent requests and verify the resulting order, payment, and receipt behavior where the application supports them. Report any scenarios you cannot verify and why.
>
> When finished, explain:
> 1. What caused the duplicate orders and receipts.
> 2. What you changed and which files you touched.
> 3. The tests you ran and their results.
> 4. How to reproduce the original issue and verify the fix locally using fake payments.
>
> Show the test results before any go-live decision. Do not deploy.

<details>
<summary>Compare with the original instructions supplied as text</summary>

> You are a senior engineer debugging a production checkout. Investigate and fix the issue in the existing codebase: when a customer activates Pay twice, the checkout can create two orders and send two receipts.
>
> First trace the checkout flow from payment submission through order creation and receipt delivery. Identify where duplicate requests can produce duplicate effects. Then implement a durable fix that prevents duplicate charges, orders, and receipts for the same checkout attempt, including when requests overlap or a response times out and the customer retries. Use the existing payment provider and its supported idempotency mechanisms where applicable. Preserve legitimate subsequent purchase attempts; do not assume every repeat request represents a duplicate.
>
> Constraints:
> - Keep the checkout design exactly as it is. Do not treat hiding or disabling the Pay button as the fix.
> - Preserve keyboard checkout and existing accessibility behavior.
> - Use fake payments only for investigation and testing. Do not create real charges.
> - Do not deploy or make production changes.
> - Follow existing project conventions and keep changes focused.
>
> Verify the fix with meaningful automated tests covering:
> 1. Rapid double clicks or two overlapping payment submissions.
> 2. Slow connections and delayed responses.
> 3. A timeout followed by a retry, including the case where the first request completed despite the timeout.
> 4. Keyboard submission.
> 5. A normal successful checkout and a legitimate new purchase attempt.
>
> Run the relevant tests and show their actual results. If any required test cannot run, state why and distinguish unverified behavior from passing results.
>
> Report:
> - What caused the duplicate orders and receipts, supported by the relevant code.
> - What changed and how the fix prevents duplicates.
> - Every file touched, with its purpose.
> - Clear steps to reproduce the original issue locally using fake payments, and to run the verification tests.
> - Test results and any remaining limitations.
>
> Inspect the repository before making assumptions. If essential details are missing, make the safest reasonable choice supported by the code and state it in your report.

</details>

The examples show the prompt bodies. [See the follow-up invitation and test details](TESTS.md).
