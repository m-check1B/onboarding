# Target setup on a Mac: what is installed and how it stays current

This checklist is **release-universal**: exact patch numbers and commit hashes are never hardcoded here, so it stays accurate across every new Agent Jack and Tentacles release.

- **Web sign-in:** `https://agentjack.si2infra.com/sign-in`
- **Current server & desktop release:** served live at `https://agentjack.si2infra.com/health/ready` (`product_version`, `min_client_version`).
- **Latest signed macOS desktop installer:** `https://agentjack.si2infra.com/downloads` (signed in).
- **Latest compatible Tentacles release:** resolved automatically from `https://github.com/m-check1B/t3-code-tentacles` tags (with compatibility floors in `stack-lock/stack.lock.json` and `stack-lock/versions.env` next to the doctor).

Agent Jack, T3 Code (Beta) and Tentacles are separate components from their own official sources. The **Agent Jack doctor** ([AGENTS.md](AGENTS.md) step 1) gets a Mac into this state in one run, and never downgrades anything already current or newer.

## One command checks all of it

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/m-check1B/onboarding/main/agent-jack/doctor.sh)" doctor --check
```

`--check` changes nothing. Expected: no line that starts with `FAIL`. Two lines always say `SKIP … manual`: `AJ-PAIR-00` and `AJ-LOCAL-00` (rows 10 and 11, checked in the app). Every other line that is not `PASS` names its own next step.

## 1. Every Mac (Agent Jack in the browser and the desktop app)

| # | What | Requirement | Where it comes from | How to check |
|---|---|---|---|---|
| 1 | macOS | 14 or newer (Apple silicon recommended; Intel supported) | Apple (System Settings → General → Software Update) | `sw_vers -productVersion` |
| 2 | Agent Jack desktop app | At or above the server's required minimum (auto-updates to the current release) | `https://agentjack.si2infra.com/downloads`, signed in. Never from GitHub or anywhere else. | `defaults read "/Applications/Agent Jack.app/Contents/Info" CFBundleShortVersionString` (or `~/Applications`). The doctor installs a download only when its SHA-256 matches the 12-hex prefix in its filename, its bundle id is `com.verduona.agentjack`, and it passes `codesign` for Apple Developer ID Team `QAF65J7554` + Gatekeeper (`spctl`). |

With rows 1 and 2 the person can sign in and their Bot answers from our server. That is a complete setup for someone who does not run Bots on their own Mac.

## 2. A Mac that runs Local labs (Bots working on this Mac)

| # | What | Requirement | Where it comes from | How to check |
|---|---|---|---|---|
| 3 | Node.js | 22 or newer | Existing usable Node 22+, otherwise the doctor installs a verified Node 22 LTS build from `nodejs.org` (SHA-256 checked) into `~/.agent-jack/node` | `node --version` |
| 4 | Local lab CLIs | At least one signed-in local lab (doctor installs Codex CLI and Claude Code CLI at or above minimum floor; also auto-detects **Antigravity**, **Cursor**, **DeepSeek**, **Grok**, **OpenCode**) | Official npm packages / vendor installers | `codex --version`, `claude --version`, and sign-in checks (`codex login status`, `claude auth status`) |
| 5 | T3 Code (Beta) | Official release at or above compatibility floor; updates itself automatically | Official unmodified app from `github.com/pingdotgg/t3code` (SHA-256 and bundle id checked) | `defaults read "/Applications/T3 Code (Beta).app/Contents/Info" CFBundleShortVersionString` and `CFBundleIdentifier` = `com.t3tools.t3code` |
| 6 | Tentacles | Latest public release at or above the compatibility floor (never downgraded if newer) | Public repo `github.com/m-check1B/t3-code-tentacles` (installed into `~/.agent-jack/tentacles/` and linked on PATH; the desktop app also bundles its matched copy) | `tentacles --version`; `tentacles doctor` shows `T3: reachable`, `T3 authentication: valid`, and `talkTurnResult: v1` |
| 7 | Python | 3.11 or newer | `python.org` (installed by the person) | `python3 --version` |
| 8 | estate-guardian (classify) | Official release installed in `~/.agent-jack/venv` | Public repo `github.com/m-check1B/estate-guardian` | Doctor line `AJ-EC-00` |
| 9 | Google Chrome | Current release (optional: only for browser extensions) | `google.com/chrome` | `ls "/Applications/Google Chrome.app"` |

One signed-in local lab (e.g. Codex or Claude Code) is enough to start; the doctor shows `WARN` for the other. Homebrew and git are not required.

**Must not be on the Mac:** `T3 Code TPLUS`, `T3 Code (Alpha)` or any other modified T3 build. We ship no T3 fork. The doctor parks those legacy names in `~/.agent-jack/replaced-apps` when they carry a T3 bundle id, and deletes nothing. It leaves any other app of that name, and any other T3 build, alone and reports it (`AJ-T3-08`).

**Apps in the home folder:** When `/Applications` is not writable, the apps in rows 2 and 5 live in `~/Applications` instead (row 2 also recognizes the older filename `AgentJack.app`). An older copy in `/Applications` that this account cannot replace is left whole and reported (`AJ-T3-11`); the doctor never installs a second copy next to it.

## 3. Checked by hand in the Agent Jack app

| # | What | Done looks like |
|---|---|---|
| 10 | Pairing | **Settings → Computers & labs** (under **AI & Runtime**) shows this Mac as **Paired · ready** or **Connected** |
| 11 | A Bot on Local | Pick a Local lab via `/model` (labs are listed alphabetically, starting with **Antigravity**) or Bot → gear → **Engine**, send one message, and confirm the line under the answer reads **Ran on Local · …** |

## 4. Good to know

- **Automatic updates:** The Agent Jack desktop app updates itself in-app (**Settings → About & Updates** or **Agent Jack → Check for Updates…**; update channel follows the server automatically). T3 Code (Beta) updates itself too.
- **Never downgrades:** Running `doctor.sh` on a Mac with a newer Agent Jack app, newer T3 Code (Beta), newer Tentacles, or newer lab CLIs keeps them and reports `PASS`.
- **Local labs & tools:** Local turns use a scoped per-turn local MCP allowlist for Jack tools and granted connectors; server-only admin/destructive tools stay on Server.
- **Hardware:** Recommended Apple silicon (M3 or newer), 16 GB RAM, 512 GB disk. Less still works; the doctor shows `WARN AJ-HW-01` or `WARN AJ-SYS-02` (Intel).
- **Recommended Mac companion (`si2mac`):** For Macs running Local labs, we recommend [**si2mac**](https://si2people.com/en/si2mac/) ([Česky](https://si2people.com/cs/si2mac/)) — our native Swift menu-bar utility for monitoring AI lab apps/CLIs, safely cleaning build/package/Docker caches (preview + Trash Put Back), exposing an agent-safe MCP server, and quiet Apple silicon fan control.
- **macOS vs Windows:** This checklist is for macOS. Windows 11 has its own guide in [agent-jack-setup](https://github.com/m-check1B/agent-jack-setup).

## 5. How this guide stays universal

This repository holds **only compatibility floors and verified bootstrap checksums** (`agent-jack/stack-lock/versions.env` and `stack.lock.json`) — never per-release Agent Jack or Tentacles patch pins in prose. Live release versions come from `https://agentjack.si2infra.com/health/ready`, latest Tentacles tags resolve from `github.com/m-check1B/t3-code-tentacles`, and CI checks enforce that no release-specific numbers creep back into the guides.
