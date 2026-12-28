# Routines

> Have a Bot do the same job on a schedule, or when a Slack message, Linear issue or webhook arrives.

A routine is a standing instruction for a Bot: what to do, and when. Routines live in the Bot's computer rail under **Standing routines**. A group Talk cannot create routines. A friend seat has the same routines rail, without the computer.

## How do I create a routine?
1. In the Talk rail, under **Standing routines**, select **+ New routine**.
2. Give it a **Name** and **Instructions**: what it should do each time.
3. Under **When to run**, type a **Schedule**, or select **+ Add trigger** and choose **◷ On a schedule**, **Slack message**, **Linear issue** or **◎ Webhook**.
4. Tick **Active** when you want it to run, then select **Create routine**.

Guardian Angel creates routines unticked, so nothing runs until you tick Active.

## How do I pause or resume a routine?
Every routine row has an on/off switch. Turn it off to pause: the routine stays, with its instructions and triggers, and the row reads **Paused**. Nothing runs on its schedule or triggers while it is paused. Turn it back on to resume: the row shows **Next run** in your time zone, and windows missed while paused are skipped, not run in a burst.

The switch works from the keyboard (Tab to it, then Space or Enter). If the change cannot be saved, the switch goes back and the row says so, for example **Couldn't pause “Daily report”. It is still on. Try again.**

## Which schedules can I write?
- `every 15 minutes`, `every 2 hours`
- `hourly` or `every hour`
- `daily` or `every day`
- `daily at 09:00`
- `every day at 09:00` (always two digits for the hour)
- `weekdays at 08:30`
- a 5-field cron line, for example `0 9 * * 1`, optionally starting with `CRON_TZ=Europe/Prague`

A time without two hour digits, such as `9:00`, is not understood.

## How do I run a routine now?
Select **Run now** on the routine. It runs once, in this Talk, whether the routine is on or paused; running a paused routine does not turn its schedule back on. **Test run** in the editor also runs it for real, once; you see **Test run started in Talk.**

Only one routine runs at a time in a Talk (**A routine is already running in this Talk.**).

## Webhook and Slack triggers
When you add a webhook trigger, Jack shows the URL and the `X-AgentJack-Webhook-Secret` header once: **Copy this webhook setup now. The key will not be shown again.** The secret is stored encrypted; later you see only its last characters.

Slack and Linear triggers need the provider's signing secret, in **Provider signing secret · stored encrypted**. It is never shown again either.

## Do routines run when my laptop is closed?
The Agent Jack server starts routines on schedule. Whether the Bot can answer depends on its engine:

- **Server engine:** the routine runs even when your computer is off.
- **Local engine:** a scheduled routine and **Run now** run on your paired computer while it is awake, online and Agent Jack is open there. If it is offline, that run is skipped, even if the Bot has a Server fallback, and the schedule tries again by itself.

A Local engine can do anything on your computer, so a routine with outside text never runs there: one started by a Slack, Linear or webhook trigger, one with **Check first**, or one that another Bot set up or started. It does not move to a Server fallback either. For those, give the Bot a **Server** engine in **Bot settings**.

For briefings that must arrive with the laptop closed, use a **Server** engine, or pair an always-on computer such as a Mac mini.

## Routine errors
_Matching UI messages:_ `A routine cannot run on your computer`; `Couldn't pause`; `Couldn't turn on`; `Name, instructions and one trigger are required.`; `Routine could not be created.`; `Routine could not be saved.`; `Test run could not reach the routine host.`; `Routine is paused`; `routine fire is already in progress`; `prior routine outcome is uncertain; review before using a new request`; `Routines unavailable. No fake schedule.`; `Group Talk routines are unavailable.`; `Routine state could not be saved.`; `Trigger could not be added.`; `Routine could not be deleted.`

- **A routine cannot run on your computer**: the Bot uses a Local engine, and a trigger, outside text or another Bot is behind this run. Give it a Server engine in **Bot settings**, or send the work from Talk yourself.
- **Name, instructions and one trigger are required**: fill all three.
- **Could not be created or saved**: try again. Check the schedule form above.
- **Routine is paused**: the schedule and triggers are off. Turn the routine's switch on, or use **Run now** for a single run.
- **Already in progress**: wait for the current run.
- **Prior outcome is uncertain**: check the last run in Talk before running again.
- **Could not reach the routine host** or **Routines unavailable**: the scheduler is down. Talk still works.
- **State could not be saved**, **Trigger could not be added** or **could not be deleted**: nothing changed. Try again.
