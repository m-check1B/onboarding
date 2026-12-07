# Talking to a Bot

> Start your first Talk, give a Bot your files, update its profile from a handout, and understand failed or repeated messages.

Each Bot has its own Talk. Type in the box at the bottom and press Enter to send; Shift+Enter starts a new line.

## How do I get started?
A new Talk shows a few ways to start, such as **What can you help me with?** Selecting one puts it in the message box; press Enter to send it, or change it first.

Under them, **Bot settings and capabilities** opens the Bot's settings, and **Help Center** opens this help.

## My Bot can't read a file on my Mac
A Bot that runs on the Server cannot open files on your Mac. When you ask it to, its reply offers:

- **Attach files**: pick the files to send with your message.
- **Switch this bot to Local**: run the Bot on a Local lab on this Mac instead.

A Bot on a Local lab works on this Mac directly.

## How do I update a Bot from its profile.json?
_Matching UI messages:_ `The profile was not saved. Try again.`

1. In the Bot's Talk, attach its **profile.json**.
2. Select **Review changes**. Each change shows the old and new value.
3. Untick anything you want to keep, then select **Save to profile**.

Nothing is saved before **Save to profile**. Written instructions are kept unless you tick them. Select **Not now** to send the file as a normal attachment.

## Not answered. The turn failed.
_Matching UI messages:_ `Not answered. The turn failed.`

This message reached Jack, but the Bot could not answer it, for example because its engine was unavailable. Send it again when you are ready. If it keeps failing, check the Bot's engine in its settings, or use **Retry on {model}** when Talk offers it.

## This message is already on its way
_Matching UI messages:_ `This message is already on its way. Jack sends it once.`

You sent the same text again while the first one was still waiting or being answered. Jack does not queue a second copy; it sends the message once. Messages with attachments are never merged.
