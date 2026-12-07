# Teach a task

> Show Jack a task once on the guest computer, review the steps, and save them as a draft skill.

Teach turns one demonstration on the guest computer into a draft skill that a Bot can replay later. It sits in the Bot's computer rail when this seat has the Teach capability.

## How do I teach a task?
1. Type the result in **Result to demonstrate**, then select **Teach a task**.
2. Demonstrate it with **Take control** on the guest. Each successful click, key or scroll becomes a step.
3. Select **Stop and review draft**.
4. Tick the steps to keep and select **Save draft skill ({n} steps)**.
5. Optionally **Test once on safe example**.

You review a draft skill before anything is saved. The (i) next to **Teach a task** lists the consent facts.

## Consent: what does Teach capture?
Starting Teach is your consent for one capture, for this Bot and this Talk only.

- It lasts at most 10 minutes.
- Guest screen only. This Mac's display is never captured.
- No microphone. Audio is not recorded.
- Nothing is captured outside this session, and nothing after you stop.
- Each successful guest step keeps one guest screen frame. The guest is also sampled at most once every 5 seconds, up to 120 samples.
- Typed values are never kept. They become placeholders such as `{{input_1}}`.
- Frames are dropped when you save. The saved skill keeps only digests.

## Does saving run the skill?
_Matching UI messages:_ `Provide a printable safe-example value for {name} (1–80 characters).`

No. Saving never runs the skill, and nothing is scheduled. After saving you see **Reviewed skill saved. It has not run; use the safe-example test explicitly.** and **Not scheduled**.

Test it with **Test once on safe example**. That runs the reviewed steps once on your isolated guest. Fill each placeholder with a harmless example value, 1 to 80 printable characters.

To run it again on a schedule, add a paused routine in Routines yourself. See Routines.

## How do I replay a saved skill?
Before you start a new capture, each saved skill shows **Replay {skill}**. Select it, enter a safe example for each input, then select **Replay once with these inputs**. It runs once on your isolated guest and is not retried.

Guardian Angel never saves, tests or replays a Teach skill.

## Nothing was saved after I stopped
_Matching UI messages:_ `No steps captured. Nothing saved.`; `No successful guest controls were captured, so no draft skill was saved. Start over and demonstrate at least one guest step; stopping alone did not save a skill.`; `The unfinished capture was not retained after the server restarted. Nothing was saved.`

Only successful guest controls become steps. Stopping alone saves nothing, and watching the preview is not a step.

Select **Start over** and demonstrate at least one step with **Take control**. If the server restarted mid-capture, that capture is gone. Start again.

## Teach is already running or full
_Matching UI messages:_ `Teach a task is already running for this authenticated seat. Return to that capture or stop it before starting another.`; `Teach a task session capacity is temporarily full.`; `Describe the result you are about to demonstrate.`; `Describe the result first.`

- **Already running for this seat**: one capture at a time per seat. Return to it or stop it.
- **Capacity is temporarily full**: try again in a few minutes.
- **Describe the result…**: **Result to demonstrate** is empty.

## Capture ended or step limit reached
_Matching UI messages:_ `Teach capture ended after 10 minutes. Save the recorded draft.`; `Teach a task recorded the maximum demonstrated steps.`; `Teach a task save window expired.`

The 10 minute limit or the step limit was reached. Stop and review what you have, then save.

The save window is limited too. If it expired, the review is gone. Teach the task again.

## A test or replay stopped
_Matching UI messages:_ `Teach test stopped after a guest step failed. It was not retried.`; `Teach replay stopped after a guest step failed. It was not retried.`; `Teach test is already in progress; do not retry an ambiguous replay.`; `Teach replay is already in progress; do not retry an ambiguous replay.`; `Save the reviewed Teach skill before testing it.`

A guest step failed, so Jack stopped and did not retry. Look at the guest screen, fix what changed, and test again.

If a test is still in progress, wait. Retrying an unclear replay could repeat steps. Only saved, reviewed Teach drafts can be tested or replayed.
