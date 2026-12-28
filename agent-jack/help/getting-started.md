# Getting started

> The first steps after you sign in: the Welcome to Jack guide, your own key, pairing your Mac, and where help is.

These are the first steps after you sign in. Each one also has its own Help page.

## How do I get started?
1. **Sign in** with Google or with email. Hosted Jack is by invitation; see Signing in.
2. **Open Welcome to Jack.** When this instance has the guide, it is pinned at the top of your Bot list. It asks four short questions; you can skip any of them.
3. **Add your own key** in **Settings › Engine**.
4. **Pair this Mac** from the Agent Jack desktop app, so agents can use its labs. See Computers & labs.

The guide keeps a checklist of these steps. You can also follow it in **Settings › Onboarding**.

## Local computer vs. Server fallback
_Matching UI messages:_ `Configured Local computer is unavailable`

Paired **Local** labs run directly on your Mac or PC, so they only work while that computer is awake, online, and running the Agent Jack desktop app. On macOS, **KeepingYouAwake** keeps an open Mac awake, but it cannot run anything once you close a laptop lid or shut the machine down.

If a Bot is pinned to a Local engine with **no fallback**, replies from iOS or the web fail with **Configured Local computer is unavailable** whenever your computer is closed or offline.

A scheduled routine runs on a Local engine only while your computer is on. A Bot whose routines must always run, or start from a trigger, needs a **Server** engine.

To keep Bots working while you are away from your desk, add your own OpenRouter key in **Settings › Engine** and set a **Server fallback** in the Bot's settings (or leave automatic routing on).

## How do I hide or bring back the guide?
Hide **Welcome to Jack** like any other Bot. **Settings › Onboarding** then says **Guide done** with **Reopen guide**, and **Settings › Help** has **Restore guide**.

## Settings › Onboarding says No guide here
_Matching UI messages:_ `No guide here. This instance has not turned one on yet.`; `No guide is installed in this instance yet.`

This Jack has not turned on the guide. You can still set up without it: select **Add your own key: Engine** or **Pair this computer**, then follow the steps above.

If the guide stops with **This step is no longer available here**, select **Reload guide**. If it says **The guide did not load**, select **Try again**.
