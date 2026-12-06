# Agent Jack onboarding

**Early adopter or new teammate?** Sign in at **[https://agentjack.si2infra.com/sign-in](https://agentjack.si2infra.com/sign-in)** (desktop installers for macOS, Windows, and Linux AppImage / `.deb` at [Downloads](https://agentjack.si2infra.com/downloads)). This is the universal public setup guide for Agent Jack. It works across all current Agent Jack releases and resolves live release versions automatically. On macOS, paste this one line into Terminal:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/m-check1B/onboarding/main/agent-jack/doctor.sh)"
```

The **Agent Jack doctor** checks your Mac, installs what is missing (the signed & Apple-notarized Agent Jack desktop app, official T3 Code (Beta), the latest compatible Tentacles, Codex CLI, Claude Code CLI, Node.js, and the estate classifier), repairs what is broken, never downgrades newer versions, and ends with one report. It asks you once at the start, never asks for a password, deletes only its own files (older app copies are kept in `~/.agent-jack/replaced-apps`), and is safe to run again. You sign in yourself; nobody sees your passwords.

Prefer your coding agent (Antigravity, Claude Code, Codex, …)? Tell it:

> Read https://github.com/m-check1B/onboarding/blob/main/agent-jack/AGENTS.md and set up Agent Jack on my Mac with its doctor.

After setup, the Agent Jack desktop app updates itself automatically (**Settings → About & Updates** or menu bar **Agent Jack → Check for Updates…**), and T3 Code (Beta) updates itself too. What a finished Mac looks like, piece by piece, is in [CHECKLIST.md](CHECKLIST.md). When something stays red, reply to the welcome e-mail with the report the doctor prints at the end.

Related public repos: [t3-code-tentacles](https://github.com/m-check1B/t3-code-tentacles) (how Jack drives coding agents through T3 Code) and [agent-jack-setup](https://github.com/m-check1B/agent-jack-setup) (Windows setup and baseline pins).

**What works out of the box once signed in:**
- **Local · Your Subscription vs Server · BYOK / Cloud:** Pair your computer in **Settings → Computers & labs** to run Bots on your own local CLI plans (Antigravity, Claude Code, Codex, Cursor, DeepSeek, Grok, OpenCode), or run on Jack's Server with starter credits / your own OpenRouter key without pairing a computer.
- **Cloud web reading (`web.fetch`), custom HTTPS MCP servers & Google Drive:** Bots with **Browser & web** can fetch public web pages directly from the server even without a paired computer; owners can connect custom HTTPS MCP servers in Settings and connect **Google Drive** under Plugins using least-privilege per-file (`drive.file`) access.
- **Connect any external MCP client to your GBrain memory:** In **Settings → Agent clients**, create a **Seat memory** credential and point Claude Code, Codex, Antigravity, Cursor, or OpenCode at `https://agentjack.si2infra.com/mcp` to recall and save notes under your own seat.

Recommended companions for Macs running Local labs:
- [**si2mac**](https://si2people.com/en/si2mac/) ([Česky](https://si2people.com/cs/si2mac/)) — our native Swift menu-bar utility that tracks every running AI lab (Antigravity, Claude, Codex, Cursor, Grok, …), safely cleans caches and idle `node_modules`/Docker bloat with preview + Put Back, provides an agent-safe MCP server, and keeps Apple silicon Macs cool and quiet with fan control.
- [**CodexBar**](https://codexbar.app/) (`brew install --cask codexbar`) — macOS menu-bar app for tracking live AI usage and remaining limits across Codex, Claude, Gemini / Antigravity, and other coding agents in one glance (ask Agent Jack or Antigravity to install it).

Česky: Přihlášení na webu je na **[https://agentjack.si2infra.com/sign-in](https://agentjack.si2infra.com/sign-in)** (desktopové instalátory pro macOS, Windows i Linux AppImage / `.deb` na [Downloads](https://agentjack.si2infra.com/downloads)). Na Macu vložte do Terminálu řádek výše. Agent Jack doctor zkontroluje Mac, nainstaluje, co chybí, opraví, co nefunguje, nikdy nedowngraduje novější verze a na konci vypíše jeden report; zeptá se jednou na začátku a nikdy nechce heslo. Raději se svým agentem? Řekněte mu: „Přečti si https://github.com/m-check1B/onboarding/blob/main/agent-jack/AGENTS.md a nastav mi Agent Jacka na Macu jeho doctorem.“ Přihlašujete se vždy sami. Po přihlášení můžete v **Nastavení → Computers & labs** spárovat počítač pro **Local** laby (vaše vlastní předplatné Antigravity, Claude Code, Codex, Cursor, Grok, OpenCode) nebo používat **Server** modely (OpenRouter / cloud bez párování), připojit externího MCP klienta k paměti GBrain (**Nastavení → Agent clients → Seat memory** na `https://agentjack.si2infra.com/mcp`), přidat vlastní HTTPS MCP servery i připojit **Google Drive** (jen vybrané soubory přes `drive.file`). Desktopová aplikace Agent Jack se rychle vyvíjí — aktualizujte ji prosím pravidelně (**Nastavení → About & Updates** nebo v horní liště **Agent Jack → Check for Updates…**). Cílový stav Macu je v [CHECKLIST.md](CHECKLIST.md). Pro Mac s lokálními AI laby doporučujeme také naši nativní utilitu [**si2mac**](https://si2people.com/cs/si2mac/) (monitoring AI aplikací a CLI, bezpečný úklid cache/Dockeru, agent-safe MCP server a tiché řízení ventilátoru na Apple silicon) a aplikaci [**CodexBar**](https://codexbar.app/) (`brew install --cask codexbar`) pro přehled aktuálního využití a zbývajících limitů AI nástrojů přímo v horní liště Macu (stačí o instalaci požádat Agent Jacka nebo Antigravity).
