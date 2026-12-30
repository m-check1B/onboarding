# How Memory & Systems Work in Agent Jack

> A one-page cheat sheet. Where Jack keeps notes, company knowledge, tasks, code and files, and what each system is called.

Each kind of information has one home and one name. Some systems need a plan, a permission or a switch, so your Jack may not show all of them.

## Which memory does what?
- **Chat History**: the current conversation. Jack compacts it when it gets long.
- **Recent Context**: background Jack recalls by itself on a company's own server or your own computer, where the operator has switched it on. Never in the shared cloud.
- **Bot Memory**: one Bot's private notebook. See it in **Settings › Memory**.
- **Company Brain**: company knowledge shared by all Bots and people, such as procedures, pricing, clients and architecture. Bots at autonomy level 5 save and correct facts themselves, with backups. For other Bots, or after reading outside content, a person confirms. **Settings › Seat** can require that always.
- **Business Ontology**: the governed graph of company entities, their links and KPI definitions. It is a beta feature and off by default.

Company Brain is not **Local Lab (T3 Code)**. Company Brain stores knowledge. A Local Lab is a computer that runs work.

## Where is each memory kept?
It depends on where your Jack runs:

- **Shared cloud (app.agentjack.dev)**: Bot Memory is kept apart for every Bot, person and company, and each company has its own Company Brain. A company can also connect its own memory server. Recent Context is always off here, because it works from an index of source code.
- **Company Box (your company's own server)**: Bot Memory and Company Brain are stored on that server. Recent Context can index the company's own code there.
- **Your own computer**: Recent Context can index your local code there.

Chat History works everywhere.

## What is Business Ontology?
**Business Ontology** (Czech: Firemní ontologie) holds structured company truth in two systems. **Ocelot Atlas** keeps entities, their relationships and allowed actions. **Auto Ontology** keeps business terms, KPI formulas and where the data comes from.

Company Brain holds documents, such as procedures and price books. Business Ontology answers questions like "which products belong to this client?" or "how do we count active customers?". A Bot should ask it and not copy the answers into notes.

The organization owner connects it:

1. Turn on **Business Ontology (Atlas + Auto Ontology)** in **Settings › General › Beta features**.
2. Open **Settings › Memory** and fill in the server address and token under **Business Ontology**. Then choose **Save and check**.
3. Choose **Let Bots read**. Until then, Bots cannot use the server.

It works for Bots on the **Cloud Engine**, in Talks you start. Bots can only read. Turning the beta feature off stops their access at once and keeps your settings.

## Where does a Bot save a note?
Say "note this" or "remember this". The Bot should save it to **Bot Memory**, or suggest it for **Company Brain** when the whole company needs it.

It should not create a `notes.md` or `TODO.md` file unless you ask for a file. If memory is not available in this Talk, the Bot should say so.

## Where do tasks, code and files live?
- **Work Memory (Linear)**: the source of truth for tasks, bugs, priorities and plans.
- **Code & Release Memory (GitHub)**: the source of truth for shipped code, pull requests and releases.
- **Canvas & Work Files**: finished work for people, such as reports, code, HTML previews and contracts. They do not replace Bot Memory, Company Brain or Linear.

## How do Bots learn and clean up?
- **Memory Cleanup**: merges duplicate memories and suggests which to keep, without using a model. Run it in **Settings › Memory**.
- **Bot Coaching**: improves how one Bot works, using lessons from its mistakes. The Bot's settings show it as **Harness²**. Nothing applies until you approve it.
- **Core Shield**: the fixed safety rules that coaching cannot change.
- **Skills & Workflows**: step-by-step procedures that Bots can reuse and share.

## Where does the work run?
- **Local Lab (T3 Code)**: your paired Mac, Windows or Linux computer. It runs your own lab subscriptions and works in your repositories.
- **Cloud Engine**: runs on the server, so no computer of yours needs to be online. It uses your own provider key.
- **Skydive**: controls your desktop by voice, or through a Level 5 Bot you allow. Press Esc twice to stop it.
- **Known Places**: saved shortcuts to sites, folders and apps for Skydive.

## What do Routines, Vault, Mailroom and Calls do?
- **Routines**: runs on a schedule or after an event. **Bot Pause** holds new work for one Bot, including its routines, until you resume it.
- **Vault**: sealed keys and passwords. Bots use a handle and never see the secret.
- **Inbox / Mailroom**: incoming messages, and outgoing ones that wait for approval.
- **Jack Mesh**: signed messages between two Jacks. The receiver decides whom to trust.
- **Calls & Telephony**: live voice, phone calls and the Google Meet bridge.
