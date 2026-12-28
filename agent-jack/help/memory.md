# Memory

> What Jack remembers, how to ask it to remember a fact, and which memory features are switched on.

**Chat History** is the current Talk. **Bot Memory** is one Bot's private notebook. **Company Brain** is knowledge the whole company shares. **Business Ontology** is the governed graph of company entities and KPI definitions, where it is connected. For every name on one page, open **How Memory & Systems Work in Agent Jack** in Help.

## How do I make Jack remember something?
Start a line of your message with **Remember:**, **Remember that** or **Fact:**, then the fact. For example: `Remember: invoices go to finance@example.com`.

- Up to 3 facts per message. A fact longer than 280 characters is skipped, and repeats are stored once.
- If the message says "don't remember" or "do not save" anywhere, nothing from it is stored.
- Marked lines inside code blocks, block quotes or quoted text are ignored.
- A fact that mentions a password, token, key, cookie or other secret, or looks like one, is never stored.

Marked lines go to this Bot's **Bot Memory**. You can also just ask the Bot to remember something, and it can save a short note there itself. Bot replies, attachments and the rest of your message are not stored automatically.

## Is long-term memory switched on?
**Bot Memory** recall and saving marked facts are on by default, but the operator can switch them off for this Jack. Personality templates and heartbeat are off until the operator switches them on. These are server settings for the whole instance, and Guardian Angel cannot change them. Heartbeat also needs a chosen business.

A Bot with no memory yet shows **Turn on memory** in **Settings › Memory**. **Company Brain** works only where your business has one connected.

If memory is off, marked facts are not stored. Talk still works.

## Persistent memory is unavailable in this Talk
_Matching UI messages:_ `This Talk’s persistent-memory write access is unavailable.`; `This Talk's persistent-memory write access is unavailable.`

The fact was not saved. Persistent memory is isolated by seat and Bot, and this Talk does not currently have a valid write binding.

Keep the fact in a marked **Remember:** line and try again after memory is available for this Talk. Do not move it to another seat or paste a secret to work around the error.

## What do the memory cards mean?
_Matching UI messages:_ `Memory tool missing. No remembered fact.`; `{Label} is unavailable. No remembered fact.`

- **Remembered**: your fact was saved to this Bot's Bot Memory. Talk does not repeat it back. **Copy details** copies the ids support may ask for.
- **Recalled**: saved facts from Bot Memory matched this request.
- **Company Brain · searched**: shared company knowledge was searched. Older apps call it Central Brain, and Bot Memory Agent Brain.
- **Company fact · saved**: a cited fact was stored in Company Brain.
- **missing** or **unavailable**: that memory is not connected. Nothing was remembered, and Jack does not invent a memory.

## Can recalled memory change what a Bot is allowed to do?
No. Recalled memory is given to the Bot as untrusted notes for your seat. It cannot override Jack's safety rules or approvals.

## The memory write outcome is uncertain
_Matching UI messages:_ `Jack couldn't confirm this memory was saved. Retry the same request.`; `Company memory write is not bound`

The save may or may not have happened. **Retry same request** repeats it safely with the same request, so the fact is not stored twice. **Dismiss** leaves it.

**Company memory write is not bound** means company fact saving is not set up on this seat yet.
