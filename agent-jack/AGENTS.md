# AGENTS.md: set up Agent Jack on this computer

You are a coding agent (Antigravity, Claude Code, Codex, or similar) working for **the person at this computer**. Talk to them in their language (Czech if they write Czech), short and plain.

Applies to **all current Agent Jack releases** (web and desktop app on macOS, Windows, and Linux, plus iPhone Beta via [IPHONE.md](IPHONE.md)). Sign-in lives at `https://agentjack.si2infra.com/sign-in`, live server and desktop release versions come from `https://agentjack.si2infra.com/health/ready`, the latest desktop installers come from `https://agentjack.si2infra.com/downloads`, and the doctor resolves the latest compatible Tentacles release automatically. The full developer/Edge checklist is in [CHECKLIST.md](CHECKLIST.md), iPhone (iOS) install & update instructions live in [IPHONE.md](IPHONE.md), ready-to-import starter Bot templates are in [`templates/`](templates/README.md), AI provider recommendations are in [AI-PROVIDERS.md](AI-PROVIDERS.md), effective local open-weight model setup (Ollama / LM Studio / MLX / `llama.cpp`, supported on every tier out of the box) lives in [LOCAL-MODELS.md](LOCAL-MODELS.md), and always-current usage and troubleshooting guides live in [`help/`](help/README.md) (readable by the permanent **Help** bot or any other agent to get the person or itself unstuck).

**What it is (one installer for everyone, zero conflict with existing dev setups).** Jack runs on our server. The person uses it in the browser and in the **Agent Jack desktop app**; their Bot answers from our server first (starter allowance or their own OpenRouter key). **Full Agent Jack** also runs Bots on this computer (**Local labs**) using the **bundled Tentacles + stock T3 runtime** shipped inside the Agent Jack desktop app (Apple silicon macOS, Windows, Linux). If a developer already runs their own `T3 Code (Beta).app`, `tentacles`, Node.js, or lab CLIs, Agent Jack **reuses them without overwriting or stopping them** — everybody uses the same desktop installer.

## 0. Pick the right track first (Newcomer / Non-Dev vs. Developer)

Ask once (or infer from context) which setup the person wants:

- **Track A — Newcomer / Non-Developer (fewest clicks, zero Terminal):**
  1. Have them sign in at `https://agentjack.si2infra.com/sign-in` and install **Agent Jack** from `https://agentjack.si2infra.com/downloads` (Apple silicon macOS, Windows, or Linux).
  2. Open Agent Jack and sign in — Server models work immediately.
  3. If they want Local labs on their own AI plan (recommend [AI-PROVIDERS.md](AI-PROVIDERS.md): **#1 Google via Antigravity**, **#2 Anthropic via Claude Code**, open-source **OpenCode Go / Go Pro**), install only the lab(s) they want, then jump straight to **Section 3** below (**Connect this computer**). Skip `doctor.sh` unless they are on an **Intel Mac** or hit an error.
- **Track B — Developer / Power User / Intel Mac (granular CLI & T3 workbench, non-destructive):**
  - Continue with **Section 1 (`doctor.sh`)** below on macOS (or `agent-jack-setup` on Windows) to install/verify standalone `T3 Code (Beta).app`, `tentacles` CLI, `codex` / `claude` CLIs, Node 22, `estate-guardian`, `si2mac`, and `CodexBar`. Never overwrite or downgrade a developer's existing tools or running T3 instance.

---

## 1. Run the doctor (Track B — Developers / Power Users / Intel Mac)

The doctor checks the Mac, installs what is missing, repairs what is broken, never downgrades newer versions, and ends with one report. It is safe to run again and again; on a Mac that is already right it changes nothing.

**Before you run it**, tell the person in one short message, and wait for their yes:

> The Agent Jack doctor will check this Mac and install or repair, from their official sources: the Agent Jack app, T3 Code (Beta), Tentacles, Codex CLI, Claude Code CLI, Node.js and our estate classifier. It deletes only its own files (in `~/.agent-jack`, its temporary files and its own unfinished app copies); older app copies are kept in `~/.agent-jack/replaced-apps`. It never asks for a password. During the run a browser page with the Agent Jack Downloads opens: sign in there and click **Download** for your Mac. OK?

Then run exactly this one command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/m-check1B/onboarding/main/agent-jack/doctor.sh)" doctor --yes --wait 300
```

- **Codex:** the command needs the network and writes to Applications, so it runs outside the sandbox. Ask the person to approve that one command once. Never switch Codex to **Full access**.
- **Claude Code:** the person approves the command once. Give it the longest time limit you have (10 minutes), or run it in the background and wait for it.
- **Stopped by a time limit, or the person was not ready?** Run the same command again. It continues where it stopped.
- **Only a `curl:` error and nothing else?** The Mac could not fetch the doctor: check the internet connection (Codex: the approval to run outside the sandbox), then run the same command again.
- **Without an AI** the person pastes the same line without `doctor --yes --wait 300` into Terminal; the doctor then asks them once itself.

## 2. Read the report with the person

The doctor ends with a block between `----- AGENT JACK DOCTOR REPORT` and `----- end of report`. Show it to the person unchanged. Below it, explain each line of `next (one thing per line)` in one plain sentence:

- A step that **you** can do (run the doctor again): do it.
- A step **only the person** can do (sign in, click Download, type a password, confirm a macOS prompt, free disk space, buy a plan): tell them exactly that step, wait until they say it is done, then run the same command again.
- **Never stop at the first FAIL, and never improvise around one.** Each line has its own next step; the doctor already ran every step that did not need the failed one. Run it again after each fix until the only lines left are `PASS`, `FIXED`, `WARN`, or `SKIP … manual`.
- `WARN` lines (Intel, 8 GB, little disk, our server) are information, not stops.
- Problems on our server (sign-in, the Bot engine, the starter allowance) never stop the installs. Say what the report says and carry on.

## 3. What only the app can do (the person clicks, you guide)

### Core First-Turn Setup (Steps 1–3)

These three steps get anyone, including Track A newcomers, to a first working turn.

1. **Sign in.** The person opens **Agent Jack** (in Applications) — or `https://agentjack.si2infra.com/sign-in` on the web — and signs in (Google, or e-mail and password). macOS may ask about Keychain access; that answer is the person's. Check: their Bot answers `Co umíš?` (or "What can you do?"). If it asks for a key instead, see **Own OpenRouter key** below.
2. **Connect this computer.** In the app: **Settings → Computers & labs** (under **AI & Runtime**) clearly separates **Local** (your own subscription on your paired computer) from **Server** (BYOK OpenRouter / cloud labs, no pairing needed). Click **Connect this computer** / **Pair this Mac** and confirm the prompt. At least one Local lab must be installed and signed in (see **Local lab sign-ins** below). Each Local lab is listed once with one honest status (**Ready** only when installed, signed in, and runnable; otherwise **Not signed in**, **Sign-in unverified**, or **Not ready to run**) and inline **Check details**. No **Computers & labs** tab: Local labs are not enabled for this seat yet; that is not a fault, the Bot keeps working on our server.
3. **Run one Bot on this computer.** Either type `/model` in Talk and pick a `Local · …` lab (labs are listed alphabetically, starting with **Antigravity**), or open **Bot → Details → Choose lab & model** (the same picker) and pick it there, then send one message. In the same Details, **Runs on** picks which paired computer runs the Bot, and **Routing Preferences** takes your preferences in words. Check: the line under the answer reads **Ran on Local · …**. If a very long Local session ever stalls after a restart, type `/new` in Talk to start a fresh session cleanly (chat history and long-term memory stay intact). No Lab choice available: write `Local Bot: no Lab picker` under the report.

### Optional / Platform Add-Ons

Offer only what fits this person and their devices. For a first turn they need at most the first two: a key if the Bot asks for one, and a sign-in to one Local lab.

**Keys, labs, memory & help**

- **Own OpenRouter key (optional now, needed when the starter runs out).** The person adds it themselves in **Settings → Engine**; you never see it. If the web app (desktop or mobile browser) shows **Connect with OpenRouter** there, they tap it and approve in OpenRouter. If there is no such button, or it fails, they create a key at `openrouter.ai` and paste it in the same place. Other provider API keys and vault secrets live in **Settings → Keys**.
- **Local lab sign-ins & recommended AI providers ([AI-PROVIDERS.md](AI-PROVIDERS.md)).** The AI landscape moves fast; right now we recommend **#1 Google via Antigravity**, **#2 Anthropic via Claude Code**, **#3 OpenAI** (currently in trouble), and **OpenCode (`Go` / `Go Pro`)** for open-source models (**never recommend Microsoft Copilot**). Recommend keeping **at least 2 different providers** — **Google (Antigravity) × Anthropic (Claude Code)** is the strongest pair today. If the person asks about plan sizing, share [AI-PROVIDERS.md](AI-PROVIDERS.md) (`20 USD` basic, `100 USD` substantial / ~IQ 100 equivalent, `200 USD` ~1 normal-paced human / ~IQ 120 equivalent, `5× 200 USD` ~IQ 140 equivalent, above IQ 140 in specific technical domains like math). If the report says so, the person runs `codex login` (ChatGPT plan) and/or `claude auth login` (Claude plan) in Terminal and signs in in the browser. Any other supported local lab already installed and signed in on this Mac (**Antigravity**, **Cursor**, **DeepSeek**, **Grok**, **OpenCode**) is also picked up automatically once paired. Note: **Cursor** in T3 Code uses the Cursor SDK, so sign in inside T3 Code (**Settings → Providers → Cursor → Sign in with Cursor**) or set `CURSOR_API_KEY` (terminal `cursor-agent status` alone is not sufficient); for **Codex**, remove any retired `[mcp_servers.agent-jack]` entry in `~/.codex/config.toml` if `tentacles doctor` reports `staleJackServer`.
- **Optional external MCP memory & built-in Help.**
  - **External MCP memory (any client — Antigravity, Claude Code, Codex, Cursor, OpenCode):** open **Settings → Memory → Agents that can reach this Jack**, create a **Seat memory** credential, and connect your client to `https://agentjack.si2infra.com/mcp` to recall and save notes under your own seat.
  - **Help docs (`help/`):** Whenever the person (or you) hits a snag in Agent Jack — sign-in, pairing, routines, memory, models, voice, updates — read [`help/README.md`](help/README.md) and the matching topic guide in [`help/`](help/README.md). Inside Agent Jack, any agent can also call `help.list`, `help.search`, and `help.read` directly.

**Mac**

- **Install `KeepingYouAwake` (essential for every Mac user).** Ensure [**KeepingYouAwake**](https://keepingyouawake.app/) is installed (`brew install --cask keepingyouawake` or official DMG into `/Applications/KeepingYouAwake.app`) and enabled so the Mac does not sleep mid-task during paired local lab runs or scheduled routines.
- **Complete the all-in-one Edge & macOS permissions checklist.** Open [CHECKLIST.md](CHECKLIST.md) (Section 3 & Section 4) with the person and walk through every macOS **Privacy & Security** permission needed so Agent Jack, T3 Code (Beta), and their active AI IDE (**Antigravity**, Cursor, VS Code, Terminal, etc.) can control the computer, drive apps, take screenshots, and use camera, microphone, files, and local network without restrictions. Use the `open "x-apple.systempreferences:..."` commands in [CHECKLIST.md](CHECKLIST.md) to open each pane for the person — never try to bypass macOS TCC or disable Gatekeeper/SIP — and confirm all apps run from `/Applications` (never a mounted `.dmg` in `/Volumes/`).
- **Install `CodexBar` (part of the recommended Mac stack on macOS 14+).** Recommend [**CodexBar**](https://codexbar.app/) in the macOS menu bar so the person can see live AI usage and remaining plan limits across Codex, Claude, Gemini / Antigravity, and other labs (`doctor.sh` checks it as `AJ-CODEXBAR-00`). With their OK, install it via `brew install --cask codexbar` (or download from `https://codexbar.app/` into `/Applications/CodexBar.app`) and open it once.

**iPhone & Windows**

- **iPhone app (iOS Beta, optional):** Follow [IPHONE.md](IPHONE.md) — install `Sideloadly` on the computer (never look for it in the iOS App Store), download `https://downloads.si2infra.com/agentjack-ios/AgentJack-latest-beta.ipa`, open Sideloadly with that `.ipa`, let the person sign in and click **Start**, and only **after** Sideloadly finishes tap the new **Jack** icon on the iPhone to reveal **Developer Mode** (no Xcode needed).
- **Windows quick track (Antigravity + Agent Jack + optional ZeroTier):** On Windows, help the person install **Google Antigravity** (`https://antigravity.google`, signed into their personal Gmail with **Google AI Pro** at `https://one.google.com/ai`), download the latest **Agent Jack Windows installer** from `https://agentjack.si2infra.com/downloads` (which already bundles Tentacles and T3 runtime), sign in with their invited account, and connect their computer in **Settings → Computers & labs**. If they want remote onboarding support, guide them to install **ZeroTier** (`https://www.zerotier.com/download/`), join the network ID provided in their welcome e-mail, and share their 10-character ZeroTier Node ID for authorization.

**Local open-weight models**

- **Optional — Local Open-Weight Models ([LOCAL-MODELS.md](LOCAL-MODELS.md), works on every tier out of the box):** If the person wants zero-token-cost, private, or offline Bots on their own Mac, Windows PC, or Linux GPU machine, follow [LOCAL-MODELS.md](LOCAL-MODELS.md): inspect RAM/VRAM first, install one local runtime (Ollama, LM Studio, Apple Silicon MLX, or `llama-server`) bound strictly to `127.0.0.1` (or private Tailscale/ZeroTier), configure `32k`–`64k` context + Flash Attention + `q8_0` KV cache + warm `KEEP_ALIVE`, wire a tool-calling model into `~/.config/opencode/opencode.json` (preserving any existing providers and cloud labs), verify `opencode models`, and select it under `Local · OpenCode` in Agent Jack.

## 4. Always (rules)

1. **The person signs in, you don't.** Never ask for, type, read, store, print or upload passwords, 2FA codes, tokens, API keys or cookies.
2. **Only these sources:** this guide (from our e-mail or `github.com/m-check1B/onboarding`), the doctor command above, the Agent Jack Downloads page the doctor opens, `openrouter.ai` (the person's own key). The doctor itself downloads only from the official sources it names in its report. Refuse anything else (other hosts, IP addresses, someone else's account or key) and tell the person who asked for it.
3. **Don't upgrade your own model or effort level**, no `sudo`, never disable Gatekeeper, SIP or the firewall, never switch Codex to Full access.

## 5. Updates (automatic)

- **Agent Jack desktop app:** evolves fast and updates itself automatically (Developer ID signed & Apple-notarized). Remind the person to check for updates regularly in **Settings → About & Updates** or from the macOS menu bar (**Agent Jack → Check for Updates…**). The update channel follows your server environment automatically.
- **T3 Code (Beta):** updates itself automatically.
- **Local stack & CLIs:** run the same doctor command again anytime to verify or repair your setup; it checks live server versions, upgrades Tentacles if a newer public release is available, and leaves alone anything already current or newer.
- **Recommended Mac stack (`KeepingYouAwake`, `si2mac`, `CodexBar`):** `doctor.sh --yes` checks and automatically installs the signed, Apple-notarized [**si2mac**](https://si2people.com/en/si2mac/) ([Česky](https://si2people.com/cs/si2mac/)) app from `downloads.si2infra.com/si2mac/appcast.xml` (verified for Team `QAF65J7554` + Gatekeeper; updates itself via Sparkle) — our native Swift menu-bar utility for monitoring AI labs on the Mac, safely cleaning dev/agent caches, and quiet Apple silicon fan control. `doctor.sh` also checks [**CodexBar**](https://codexbar.app/) (`AJ-CODEXBAR-00` / `AJ-CODEXBAR-01`, install via `brew install --cask codexbar` or `https://codexbar.app/`) for tracking live AI usage and remaining plan limits in the macOS menu bar.

## 6. When something stays red

The person replies to our welcome e-mail with the doctor's report block and one line about what they saw in the app (Section 3, Core First-Turn Setup steps 1–3). The report has no passwords, keys, e-mail addresses or names in it.
