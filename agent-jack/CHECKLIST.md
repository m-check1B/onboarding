# Agent Jack — All-in-One Local & Edge Readiness Checklist (macOS)

> **Who this paper is for:**
> - **Newcomers / Non-Developers:** You only need **Section 1** (install Agent Jack from `/downloads`, sign in) plus **Section 4** (**Connect this computer**) — Agent Jack already bundles both **Tentacles** and the stock **T3 runtime** on Apple silicon macOS, Windows, and Linux with zero Terminal steps.
> - **Developers, Power Users & Intel Macs:** Follow top-to-bottom for the full granular CLI / standalone `T3 Code (Beta).app` / Edge permissions workbench. Installing Agent Jack never overwrites an existing developer setup (running external `T3 Code (Beta).app`, Node, PATH, `~/.t3`, or manual CLIs are preserved and reused).
>
> **Release-universal:** Exact patch numbers and commit hashes are never hardcoded here, so this paper stays accurate across every Agent Jack and Tentacles release.

- **Web sign-in:** `https://agentjack.si2infra.com/sign-in`
- **Current live server & desktop release:** `https://agentjack.si2infra.com/health/ready` (`product_version`, `min_client_version`)
- **Latest desktop installers (macOS signed & notarized, Windows, Linux AppImage / `.deb`):** `https://agentjack.si2infra.com/downloads` (signed in)
- **Recommended AI providers & plan sizing:** [AI-PROVIDERS.md](AI-PROVIDERS.md)
- **Effective local open-weight models (Ollama / LM Studio / MLX / `llama.cpp`, every tier out of the box):** [LOCAL-MODELS.md](LOCAL-MODELS.md)
- **Latest compatible Tentacles release:** bundled inside Agent Jack Desktop and resolved automatically from `https://github.com/m-check1B/t3-code-tentacles` tags (compatibility floors live in `stack-lock/stack.lock.json` and `stack-lock/versions.env` next to the doctor)

On Apple silicon macOS, Windows, and Linux, Agent Jack Desktop ships bundled Tentacles and the stock T3 runtime out of the box (and automatically reuses an already-running external `T3 Code (Beta).app` without conflict). For developers who want the standalone CLI/T3 workbench — or on Intel Macs — the **Agent Jack doctor** ([AGENTS.md](AGENTS.md) step 1) installs and verifies the full stack in one run and never downgrades anything already current or newer.

---

## Quick Verification Command (changes nothing)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/m-check1B/onboarding/main/agent-jack/doctor.sh)" doctor --check
```

Expected: zero `FAIL` lines. Two lines always say `SKIP … manual`: `AJ-PAIR-00` and `AJ-LOCAL-00` (verified in Section 4 below). Every other non-`PASS` line names its own next action.

---

## Section 1 — Base Mac & Account (Required on Every Mac)

With Section 1 checked, the person can sign in and their Bot answers from our server.

| Done | # | Requirement | Source | How to verify (human or agent) |
|---|---|---|---|---|
| [ ] | 1 | **macOS 14 or newer** (Apple silicon recommended; Intel supported; 16 GB+ RAM & 20 GB+ free disk recommended) | System Settings → General → Software Update | `sw_vers -productVersion` |
| [ ] | 2 | **Agent Jack desktop app** installed in `/Applications/Agent Jack.app` (or `~/Applications`), at or above server minimum, signed & notarized | `https://agentjack.si2infra.com/downloads` (signed in; never GitHub or third-party mirrors) | `defaults read "/Applications/Agent Jack.app/Contents/Info" CFBundleShortVersionString` · `spctl -a -t exec -vv "/Applications/Agent Jack.app"` (bundle `com.verduona.agentjack`, Team `QAF65J7554`) |
| [ ] | 3 | **Clean `/Applications` install hygiene** — every app (`Agent Jack`, `T3 Code (Beta)`, `Antigravity` / other IDE, `si2mac`, `CodexBar`, `Google Chrome`) runs from `/Applications` (or `~/Applications`), **never** from a mounted `.dmg` under `/Volumes/` | Eject mounted DMGs and remove installer `.dmg` files from `~/Downloads` after copying to `/Applications` | `ls /Volumes/` shows no leftover installer volumes; `pgrep -fl "/Volumes/"` returns nothing |
| [ ] | 4 | **Signed in & Keychain allowed** — signed in to `https://agentjack.si2infra.com` in Agent Jack desktop; clicked **Always Allow** on the macOS Keychain prompt (`AgentJack Safe Storage`) | In-app Google / email sign-in | Bot replies to a test message (`Co umíš?` / `What can you do?`) |

---

## Section 2 — Local Stack, CLIs & Companion Apps (Required for Local / Edge Bots)

Run `doctor.sh --yes --wait 300` ([AGENTS.md](AGENTS.md)) to install and check items 5–13 automatically.

| Done | # | Component | Requirement | Source | How to verify |
|---|---|---|---|---|---|
| [ ] | 5 | **Node.js** | 22 or newer, writable global `bin` | Existing Node 22+, or doctor installs verified Node 22 LTS into `~/.agent-jack/node` | `node --version` (`AJ-NODE-00`) |
| [ ] | 6 | **Shell `PATH` wired everywhere** | `~/.agent-jack/node/bin` and `~/.local/bin` on `PATH` in **both** `~/.zprofile` (GUI apps / login shells) and `~/.zshrc` (interactive Terminal windows) | Added automatically by `doctor.sh --yes` | Open a fresh Terminal: `command -v node tentacles codex claude agy` (`AJ-PATH-00`) |
| [ ] | 7 | **T3 Code (Beta)** | Official unmodified release at or above compatibility floor (auto-updates itself) | `github.com/pingdotgg/t3code` (SHA-256 & bundle id verified) | `defaults read "/Applications/T3 Code (Beta).app/Contents/Info" CFBundleIdentifier` = `com.t3tools.t3code` (`AJ-T3-00`) |
| [ ] | 8 | **Tentacles** | Latest public release at or above compatibility floor (never downgraded) | `github.com/m-check1B/t3-code-tentacles` (plus matched copy bundled in Agent Jack desktop) | `tentacles --version`; `tentacles doctor` shows `T3: reachable`, `T3 authentication: valid`, `talkTurnResult: v1` (`AJ-TENT-00`) |
| [ ] | 9 | **At least one signed-in Local Lab** | Signed in and `ready` in `tentacles doctor` (Codex CLI, Claude Code CLI, **Antigravity IDE + `agy` CLI in `~/.local/bin/agy`**, Cursor, DeepSeek, Grok, or OpenCode) | Official vendor installers; for **Antigravity**, install `Antigravity.app` + `agy` CLI and sign in with Google in T3 Settings → Providers; for **Cursor**, sign in inside T3 Code (Settings → Providers → Cursor → **Sign in with Cursor**) or set `CURSOR_API_KEY` (terminal `cursor-agent status` alone does not authenticate T3's Cursor SDK); remove any legacy `[mcp_servers.agent-jack]` entry from `~/.codex/config.toml` if `tentacles doctor` flags `staleJackServer` | `tentacles doctor` lists lab under `Ready on this machine:`; `tentacles doctor --responds <lab>` returns `responds` |
| [ ] | 10 | **Python** | 3.11 or newer | `python.org` or Homebrew | `python3 --version` |
| [ ] | 11 | **estate-guardian (`classify`)** | Official release installed in `~/.agent-jack/venv` | `github.com/m-check1B/estate-guardian` | Doctor line `AJ-EC-00` |
| [ ] | 12 | **Google Chrome** | Current release (recommended for browser control & official lab extensions) | `google.com/chrome` | `ls "/Applications/Google Chrome.app"` (`AJ-CHROME-00`) |
| [ ] | 13 | **`si2mac` (recommended Mac companion)** | Signed & Apple-notarized native Swift menu-bar utility (auto-updates via Sparkle) for monitoring AI labs, safe cache cleanup, MCP server, and quiet Apple silicon fan control | `https://downloads.si2infra.com/si2mac/appcast.xml` (installed automatically by `doctor.sh --yes` after verifying signed bundle ID, Team `QAF65J7554` + Gatekeeper) | `ls "/Applications/si2mac.app"` (`AJ-SI2MAC-00`) |
| [ ] | 14 | **`CodexBar` (recommended Mac stack)** | macOS 14+ menu-bar app showing live AI coding usage and remaining limits across Codex, Claude, Gemini / Antigravity, and other providers | `https://codexbar.app/` or `brew install --cask codexbar` (ask Agent Jack or your AI IDE to install it) | `ls "/Applications/CodexBar.app"` (`AJ-CODEXBAR-00`) |

**Must not be on the Mac:** `T3 Code TPLUS`, `T3 Code (Alpha)`, or any modified T3 fork. The doctor parks legacy T3 forks in `~/.agent-jack/replaced-apps` and deletes nothing.

**Apps in `~/Applications`:** When `/Applications` is not writable, Agent Jack and T3 Code live in `~/Applications` (Agent Jack also recognizes the older filename `AgentJack.app`).

---

## Section 3 — macOS Privacy & Security Permissions (ALL Levels for Full Edge Control)

> **Agent rule:** macOS Privacy & Security (TCC) permissions **cannot and must never be bypassed** programmatically. The coding agent opens each System Settings pane for the person (using the exact `open` commands below), explains which apps to toggle **ON**, waits for the person to confirm, and never disables SIP, Gatekeeper, or the firewall.

**Which apps need permissions below?**
Enable every app you actually use on Edge:
- **Core Jack stack:** `Agent Jack`, `T3 Code (Beta)`, `si2mac`, `Terminal` (or your shell app such as iTerm2/Ghostty)
- **Your AI IDE(s) / Labs:** `Antigravity`, `Cursor`, `Visual Studio Code`, `Codex` (whichever IDE/agent controls your Mac)
- **Browser (if using browser automation / voice / video):** `Google Chrome`

| Done | # | macOS Permission (Privacy & Security) | What breaks if left OFF | Apps / IDEs to toggle **ON** | Command to open exact Settings pane |
|---|---|---|---|---|---|
| [ ] | 15 | **Accessibility** | Agents & IDEs cannot control the computer, click buttons, type text, focus windows, or drive UI workflows | `Agent Jack`, `T3 Code (Beta)`, `Antigravity` (or active AI IDE), `Terminal`, `si2mac` | `open "x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility"` |
| [ ] | 16 | **Screen & System Audio Recording** | Agents & IDEs cannot take screenshots, read window titles, or visually inspect apps & browsers | `Agent Jack`, `T3 Code (Beta)`, `Antigravity` (or active AI IDE), `Terminal`, `Google Chrome` | `open "x-apple.systempreferences:com.apple.preference.security?Privacy_ScreenCapture"` |
| [ ] | 17 | **Full Disk Access** | Agents hit `Operation not permitted` reading project folders, Mail/Thunderbird/Safari/app state, or system diagnostics | `Agent Jack`, `T3 Code (Beta)`, `Antigravity` (or active AI IDE), `Terminal`, `si2mac` | `open "x-apple.systempreferences:com.apple.preference.security?Privacy_AllFiles"` |
| [ ] | 18 | **Files & Folders** | Repeated macOS popups or failures touching Desktop, Documents, Downloads, or Network Volumes | Allow Desktop, Documents, Downloads, and Network Volumes for `Agent Jack`, `T3 Code (Beta)`, `Antigravity` (or active AI IDE), `Terminal` | `open "x-apple.systempreferences:com.apple.preference.security?Privacy_FilesAndFolders"` |
| [ ] | 19 | **Automation** | Agents cannot control other apps via AppleScript/macOS scripting (System Events, Finder, Chrome, Safari, Mail/Thunderbird, Calendar, Notes, Terminal) | Expand each of `Agent Jack`, `T3 Code (Beta)`, `Antigravity` (or active AI IDE), and `Terminal` and toggle target apps **ON** | `open "x-apple.systempreferences:com.apple.preference.security?Privacy_Automation"` |
| [ ] | 20 | **Microphone** | Live voice chat, voice commands, and speech-to-text fail or record silence | `Agent Jack`, `Antigravity` (or active AI IDE), `Google Chrome` | `open "x-apple.systempreferences:com.apple.preference.security?Privacy_Microphone"` |
| [ ] | 21 | **Camera** | Camera capture / video input in Agent Jack, Chrome, or AI IDEs fails | `Agent Jack`, `Antigravity` (or active AI IDE), `Google Chrome` | `open "x-apple.systempreferences:com.apple.preference.security?Privacy_Camera"` |
| [ ] | 22 | **Local Network** | Agent Jack, T3 Code loopback/LAN bridges, local MCP servers, or ZeroTier/Tailscale peers fail to connect | `Agent Jack`, `T3 Code (Beta)`, `Antigravity` (or active AI IDE), `si2mac`, `Google Chrome`, `Terminal` | `open "x-apple.systempreferences:com.apple.preference.security?Privacy_LocalNetwork"` |
| [ ] | 23 | **Developer Tools & App Management** | Local CLIs, toolchains, or self-updating companion apps get blocked or slowed down by macOS checks | `Terminal`, `Antigravity` (or active AI IDE), `T3 Code (Beta)`, `Agent Jack` | `open "x-apple.systempreferences:com.apple.preference.security?Privacy_DevTools"` |
| [ ] | 24 | **Restart apps after granting permissions** | macOS does not apply new Screen Recording / Full Disk Access / Accessibility grants to already-running processes | Quit & reopen any app whose permission was just toggled ON | Reopen `Agent Jack`, `T3 Code (Beta)`, and `Antigravity` / IDE |

> **Tip for macOS dialogs:** Some permissions (like **Automation**, **Microphone**, and **Camera**) only add an app to the list the first time that app requests them. When macOS pops up *"… would like to access/control …"*, click **Allow**.

---

## Section 4 — In-App Pairing, Edge Routing & End-to-End Sign-Off

Every item below must pass before declaring a Mac **100% Edge-ready**.

| Done | # | Check | Done looks like |
|---|---|---|---|
| [ ] | 25 | **Computer paired in Agent Jack** | **Settings → Computers & labs** (under **AI & Runtime**) distinguishes **Local** (your subscription) vs **Server** (BYOK / cloud), shows this computer as **Paired · ready** or **Connected** (`AJ-PAIR-00`), and lists each Local lab once with an honest status (**Ready** only when signed in & runnable) and inline **Check details** |
| [ ] | 26 | **Local labs live & responding** | `tentacles doctor --responds <lab>` prints `responds` (e.g. `antigravity`, `codex`, or `claudeAgent`) |
| [ ] | 27 | **`/model` shows Local labs** | Typing `/model` in Talk lists **Local** labs alphabetically (starting with **Antigravity**) alongside allowed **Server** models |
| [ ] | 28 | **Real Local turn & `/new` recovery** | Pick a `Local · …` lab/model via `/model` (or **Bot → Details → Choose lab & model** / **Routing Preferences**), send one message, and verify the footer under the reply reads **Ran on Local · …** (`AJ-LOCAL-00`); `/new` cleanly starts a fresh session without losing chat history or memory |
| [ ] | 29 | **Computer, screenshot, app & audio smoke check** | Ask your Local Bot (or IDE) to capture a test screenshot, inspect an open app window, and test mic/voice input in Agent Jack — zero macOS permission errors |
| [ ] | 30 | **Optional: External MCP (`seat_memory`), custom HTTPS MCP & Google Workspace** | External MCP clients (Antigravity, Claude Code, Codex, Cursor, OpenCode) connect to `https://agentjack.si2infra.com/mcp` via a **Seat memory** credential in **Settings → Memory → Agents that can reach this Jack**; custom HTTPS MCP servers work in Settings; for Google Workspace (Gmail, Calendar, Drive), connect it in your own lab or add Google's official Workspace MCP server (built-in Google connectors are retired) |

---

## Section 5 — Good to Know & How This Paper Stays Universal

- **Automatic updates:** Agent Jack desktop is evolving rapidly and updates itself in-app (**Settings → About & Updates** or **Agent Jack → Check for Updates…** — check regularly to stay on the latest fixes). T3 Code (Beta), `si2mac`, and `CodexBar` update themselves too.
- **Never downgrades:** Re-running `doctor.sh` on an up-to-date Mac leaves newer versions untouched and reports `PASS`.
- **Scoped Local MCP tools:** Local turns run with a scoped per-turn local MCP allowlist for Jack tools and granted connectors; server-only admin tools remain on Server.
- **Recommended Mac companions (`si2mac` & `CodexBar`):** [**si2mac**](https://si2people.com/en/si2mac/) ([Česky](https://si2people.com/cs/si2mac/)) monitors AI labs, cleans dev/agent caches safely (preview + Trash Put Back), exposes an agent-safe MCP server, and provides quiet Apple silicon fan control. [**CodexBar**](https://codexbar.app/) (`brew install --cask codexbar`) sits in the macOS menu bar and tracks live AI coding usage and remaining limits across Codex, Claude, Gemini / Antigravity, and other labs — very useful for every Mac user.
- **macOS, Windows & Linux:** This checklist focuses on macOS permissions and `doctor.sh`. Windows 11 has its dedicated setup repo in [agent-jack-setup](https://github.com/m-check1B/agent-jack-setup), and desktop installers for macOS, Windows, and Linux (`AppImage` / `.deb`) live at `https://agentjack.si2infra.com/downloads`.
- **Universal contract:** This repository holds only compatibility floors and verified bootstrap checksums (`agent-jack/stack-lock/versions.env` and `stack.lock.json`) — never per-release patch numbers or commit SHAs in public prose. Automated CI checks enforce this on every change.
