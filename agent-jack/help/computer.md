# Jack's Computer

> Your Bots work on one isolated guest computer that you can watch and, when needed, take control of.

Jack's Computer is the Bots' screen: a sandbox in the cloud that Jack uses as a tool, separate from your Mac. It is not a lab and is never paired. It appears when this seat has the Computer capability.

## Which computer is which?
There are two computers.

- **The guest** is the isolated Linux computer shown in the rail. Bots with **Browser & web** turned on browse and click there. **Take control** means the guest's mouse and keyboard only.
- **This Mac** is your own computer. Bots touch it only through actions you confirm, such as Desktop files and opening Chrome. Pairing a Mac is about its labs; see Computers & labs.

You never need Take control for something on your Mac's Desktop.

## Consent: what do my Bots share on the guest?
All your Bots share one guest, including its files, browser sessions and logins. Other Jack users get their own.

A login you make there with Take control is available to every one of your Bots.

## How do I watch or take control?
Select **Expand** to watch the guest full screen. Select **Take control** to click and type on it yourself. The screen then says **You have control**. **Release** hands it back, and **Close computer** closes the full-screen view.

If **Take control** is greyed out, its tooltip says **Jack's Computer is not ready**.

Take control is a separate 10 minute lease on the guest. While you hold control, the Bot cannot click until you release it.

Guardian Angel never takes control for you.

## Why won't my Bot browse the web?
_Matching UI messages:_ `This bot isn't allowed to use the browser or web fetch. Open this Bot in Settings → Capabilities and enable Browser & web. Or give this bot a task without those tools.`; `This seat does not allow Computer access. Browser & web cannot be enabled here. Ask your administrator about seat access.`

Each Bot needs **Browser & web** turned on. Open the Bot's settings, select **Capabilities**, tick **Browser & web**, and select **Save**. It applies from the next message.

Without it, a request to browse, search or fetch a link gets a plain refusal, and the turn stops at the first refusal. The reply offers **Open Browser & web settings**.

If your seat does not include Computer access, you can still tick the box: the Bot can then read public web pages (read-only web fetch), and the interactive browser stays off. A note under the box says what is available right now.

## Computer is unavailable or unattached
_Matching UI messages:_ `Computer is not ready.`; `Computer unavailable.`; `Computer status missing. No fake desktop.`; `Computer status missing. No fake desktop or controls.`; `Guest Computer unattached. This Mac still works for Desktop and Chrome when they say Mac.`

- **Jack's Computer is unavailable**, **Not ready** or **asleep**: the guest is starting or sleeping. The reason is shown underneath. Wait a moment, then open it again.
- **Unattached**: no guest is attached to this seat yet. Your Mac commands still work.
- **Status missing**: Jack could not read the guest's status. Jack never shows a fake desktop or fake controls instead.

## How do I use the /workspace files?
The rail's **/workspace** list shows files on the guest. You can open, **Save** (up to 8000 characters) or **Delete** a file, and **Run** a short command (up to 500 characters) there.

These actions touch the guest only, never your Mac.
