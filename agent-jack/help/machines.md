# Computers & labs

> Pair this Mac so agents can use its labs, see your other computers, and run one safe, fixed action on a Mac.

**Settings › Computers & labs** shows where your agents run. Agents run on labs. Labs live on your Macs (**Local**) or on Jack's server (**Server**). **Jack's Computer** is separate: a sandbox Jack uses as a tool.

## What is pairing, and what gets paired?
Pairing lets agents run on the labs installed on a Mac or a headless Linux server, such as Codex CLI, Claude Code CLI or Grok CLI.

- **This Mac** is the Mac you are using. Pair it from the desktop app on it: **Pair this Mac so agents can use its labs**. macOS asks you to approve once. Your files and logins stay on the Mac.
- **Other computers** are your other paired Macs, paired from the desktop app on each Mac.
- **Headless Linux / Server** machines pair via CLI from **Settings › Computers & labs**.
- **Server labs** run on Jack's server. There is nothing to pair.
- **Jack's Computer** is a cloud sandbox Jack uses as a tool. It is not a lab and is never paired. You can only open it.

In the web app Macs are read only; only headless servers are paired and managed from the web app.

## How do I pair a headless Linux or server machine?
A Linux server or VM without a screen does not need the desktop app.

- In **Settings › Computers & labs**, select **Pair a headless Linux / Server machine (CLI)**, name it, confirm it is yours, and run the shown commands on that server.
- The pairing code works once and expires after ten minutes. Keep the final pairing command running.
- Approve, stop, remove, or assign a Bot to the server from the same page. Signing out of Jack ends your approval.

## What do the This Mac states mean?
_Matching UI messages:_ `An earlier pairing of this Mac is still open. Remove it under Other computers, then pair again.`; `Jack's server does not list this Mac as paired.`; `Your computers could not be loaded.`

- **Not paired**: Bots can't use the labs on this Mac yet.
- **Paired · ready**: Bots can use its labs.
- **Paired · waiting for your approval**: select **Approve on this Mac…** and choose Allow in the macOS dialog.
- **Paired · set to Never**: the Mac stays paired but Bots can't use it.
- **Pairing needs repair**: the line underneath says why. Select **Repair now** when offered; it retries this Mac's connection and macOS may ask you to allow it. Otherwise select **Pair this Mac again**. If an earlier pairing is still open, remove it under **Other computers** first.
- A first lab run asks you to **Approve lab use on this Mac**.

**When an agent wants to use this Mac's labs** chooses **Ask me each time**, **Always allow** or **Never**.

**Actions on this Mac** is separate from labs. It lets Jack do a short list of actions on the Mac, and macOS asks you each time.

## An agent says its computer isn't connected
_Matching UI messages:_ `That lab's computer isn't connected right now. Choose another lab.`; `That switch did not save. Try again, or open the agent settings.`

The agent is set to a Local lab on a Mac that Jack can't reach right now. The Talk names the lab and, when it is one of your Macs, the Mac.

- Open the desktop app on that Mac and check **Settings › Computers & labs**, or
- choose where the agent runs instead: **Use (lab) on (computer)** or **Use Server · (lab)**. Each button names its lab and its computer. In the desktop app, the computer you're on reads **this Mac** (or **this computer** on Windows and Linux). **Choose another lab…** opens the agent's settings.

Switching starts a new session on that lab. The Talk keeps its messages. Jack never switches labs on its own.

## T3 or Jack Pilot needs attention on this computer
_Matching UI messages:_ `T3 is not answering`; `Mac Keychain locked — unlock screen`

In the desktop app, **Settings › Computers & labs** checks two helpers on this computer. Each shows **Healthy**, **Needs attention** or **Degraded**, a chip for each part, and a line that says what is wrong. Buttons appear when useful.

**T3 Engine Care** looks after T3, which runs your Local labs. A lab's chip shows its number of models when ready, or the reason it is not, such as **Not signed in** or **Not warmed up**.

- Jack warms up labs after a T3 restart. If a T3 update breaks working labs, Jack can put the last working T3 back. The state then reads **Rolled back**.
- **Repair** fixes what Jack can fix. When one step is enough, it reads **Warm up** or **Restart T3**.
- **Rollback T3** returns to the last working T3. **Clear quarantine** lets you use a blocked T3 version again.
- **Mac Keychain locked — unlock screen**: unlock the Mac. The lab is still signed in.

## Jack Pilot needs attention on this computer
_Matching UI messages:_ `Accessibility is not allowed`; `Screen Recording is not allowed`; `The Esc×2 brake is not armed`; `Jack Pilot stopped working`; `Jack Pilot keeps crashing`

**Jack Pilot (Skydive Edge)** lets Jack see and control this computer. Its chips cover the helper, the frame core and, on a Mac, **Accessibility** and **Screen Recording**.

- If the helper stops, Jack restarts it by itself. After 3 restarts in 10 minutes it stops trying. Select **Restart Jack Pilot**.
- **Not allowed** on a permission chip: select **Open macOS Permissions** and allow Agent Jack. If both are missing, each has its own button. Accessibility lets Jack click and type. Screen Recording lets Jack see the screen, and macOS may ask you to reopen the app.
- **The Esc×2 brake is not armed**: pressing Esc twice stops Jack, and Jack does not drive the computer without it. Allow **Accessibility** if it is missing, then select **Restart Jack Pilot**.
- If a part is **Missing**, or a restart does not help, install Agent Jack again.

## How do I connect my own account or key to a lab?
_Matching UI messages:_ `Only an owner or admin of this business can change lab logins.`; `That was not accepted. Check it and try again.`; `This login changed elsewhere. Refresh and try again.`; `That file is larger than 64 KB.`; `That is not a credentials file.`; `A key has no spaces or line breaks. Paste it again.`; `Unavailable right now. Try again in a moment.`

When a lab offers it, its row in **Settings › Computers & labs** has **Sign in**, **Enter key** or **Upload file**. A lab without these buttons cannot be connected from here yet.

- **Server labs** belong to the business. Only an owner or admin can change them. A login or key is stored encrypted for the business.
- **Local labs on this Mac** sign in from the desktop app. The login stays on the Mac and is never sent to the server.
- **Sign in** shows a short code and a sign-in page. Open the page, enter the code, and wait until it finishes.
- **Disconnect** (Server) or **Sign out** (Local) asks first, then removes the login.

Jack never shows a key, a file or a finished code again. Do not paste keys into Talk.

**Included with your seat** needs no login of yours. **ready** or **not ready yet** says whether the lab itself answers.

## What can I run on a machine?
Four commands, nothing else:

- **desktop.list** lists item names on the Desktop.
- **desktop.cleanup_sorted** moves eligible Desktop files into a `_sorted` folder.
- **chrome.open** opens Google Chrome.
- **desktop.write_text** creates one text file on the Desktop. You type the file name and the text.

Every command runs inside the workspace path you choose. There is no free-form shell.

## How do I run a command?
1. Open **Settings › Computers & labs**, then **Advanced**, and find **Run a test action**. Pick a computer row.
2. Choose a **Command** and type the exact **Workspace** path.
3. Select **Review dispatch**. A card asks **Run this command?** and shows what will run and where.
4. Select **Run**.

On a Mac, the desktop app then asks **Allow AgentJack once?** Choose **Approve once** or **Deny**.

Each row shows when the machine was last seen, and **Audit** opens the record of a sent command.

## Consent: when does a command actually run?
Nothing runs on a machine until you confirm it. Nothing runs until you select **Run**.

On a Mac there is a second, native approval, and it applies to that one command only. Every Mac action needs its own approval.

When a Bot wants a command, it can only propose it. A **Bot request** card in the Talk's right panel shows the method, machine and workspace, and nothing runs until you select **Run**. Guardian Angel can fill in the form for you, but it never presses Run or Approve.

## How do I add or remove a machine?
_Matching UI messages:_ `Use the Sphere machine id (czm_…). A hostname or IP is not a machine id.`; `Give the machine a name of 1 to 80 characters.`; `That machine is registered to another seat, or this seat is full.`; `Use the Sphere machine id (czm_…) and a one-line name.`; `The machine could not be registered.`; `That machine is not registered for this seat.`; `The machine could not be removed.`

1. Open **Settings › Computers & labs**, then **Advanced**, and select **Add a computer by ID**.
2. Enter its **Sphere machine id** (it starts with `czm_`) and a **Name**, then select **Add computer**.

A hostname or IP address is not a machine id. **Remove** on a row unregisters that machine from this seat.

If a machine is registered to another seat, or this seat is full, it cannot be added here.

## What do online, offline, unpaired and stale mean?
_Matching UI messages:_ `Computer status is not current.`; `Computer status could not be loaded.`

- **online**: the machine answered the last health check.
- **offline**: the relay answered, the machine did not. Wake the Mac and open the desktop app.
- **unpaired**: no machine is paired to this seat.
- **stale**: the last health check is older than 5 minutes. The list refreshes every 60 seconds.

If health could not be loaded, the panel keeps the last snapshot. Try again in a minute.

## The command outcome is unknown. Should I retry?
_Matching UI messages:_ `The dispatch outcome is unknown. Retry sends the same command.`; `If the lost request already ran, a new command may run a second time.`

The request reached the network but no answer came back. The button now reads **Send again**. It sends the same command with the same request ID, so it cannot run twice.

**Discard** forgets that request. A new command after Discard may run a second time if the lost one already ran. Check the Mac first.

## Other Machines errors
_Matching UI messages:_ `Computers could not be loaded.`; `Choose a computer and the exact workspace path.`; `Type the file text before confirming this command.`; `That command is no longer waiting for confirmation.`; `The dispatch was not recorded.`

- **Computers could not be loaded.** The list request failed. Reopen Settings.
- **Choose a computer and the exact workspace path.** Pick a row and fill Workspace before Review dispatch.
- **Type the file text before confirming this command.** desktop.write_text needs text.
- **That command is no longer waiting for confirmation.** Someone already confirmed or it expired. Nothing new ran.
- **The dispatch was not recorded.** The server refused the request. Nothing ran.

## Device Bridge is unavailable on the Mac
_Matching UI messages:_ `Device Bridge sign-in is missing or expired; no Mac action ran.`; `Device Bridge disconnected after pairing; a Mac action may already have run.`

- **Sign-in is missing or expired; no Mac action ran.** Sign in again in the desktop app, then retry.
- **Disconnected after pairing; a Mac action may already have run.** Check the Mac first. Retry only when repeating the action is safe. The retry still asks for its own approval.

If Sphere has not enabled this seat, an administrator must enable it first.
