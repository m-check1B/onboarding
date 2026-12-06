# Onboarding

Public, release-universal setup guides for our products, one folder per product. Each folder has a `README.md` for people and an `AGENTS.md` for your coding agent (Antigravity, Claude Code, Codex, …). You always sign in yourself and nobody sees your passwords.

| Product | Guide | What it sets up |
| --- | --- | --- |
| Agent Jack | [agent-jack/](agent-jack/README.md) | One command, the Agent Jack doctor: the signed macOS desktop app (with automatic in-app updates) and Local labs on your Mac (T3 Code (Beta), Tentacles, Codex CLI, Claude Code CLI, plus auto-detection of Antigravity and other installed labs); then web/app sign-in and the Server engine (starter allowance, then your own OpenRouter key) |

For Agent Jack, [agent-jack/CHECKLIST.md](agent-jack/CHECKLIST.md) describes what a finished Mac has installed, the compatibility floors, and how each piece updates itself — without tying the guide to a single release number.

Related public repos: [agent-jack-setup](https://github.com/m-check1B/agent-jack-setup) (Windows setup and legacy scripts) and [t3-code-tentacles](https://github.com/m-check1B/t3-code-tentacles) (how Agent Jack drives coding agents through T3 Code).

Recommended Mac companions: [**si2mac**](https://si2people.com/en/si2mac/) ([Česky](https://si2people.com/cs/si2mac/)) — our native Swift menu-bar utility for Macs running AI agents (monitors Antigravity, Claude, Codex, Cursor, Grok and more, safely cleans dev/agent caches with preview + Trash Put Back, exposes an agent-safe MCP server, and manages Apple silicon fan thermals quietly); and [**CodexBar**](https://codexbar.app/) (`brew install --cask codexbar`) — macOS menu-bar app showing live AI coding usage and remaining limits across Codex, Claude, Gemini / Antigravity, and other labs.

Česky: univerzální návody k našim produktům, jedna složka na produkt. Pro Agent Jacka na Macu stačí do Terminálu vložit jeden řádek z [agent-jack/README.md](agent-jack/README.md) (Agent Jack doctor), nebo svému agentovi říct: „Přečti si https://github.com/m-check1B/onboarding/blob/main/agent-jack/AGENTS.md a nastav mi Agent Jacka na Macu jeho doctorem.“ Pro Mac s lokálními AI agenty doporučujeme i naši nativní utilitu [**si2mac**](https://si2people.com/cs/si2mac/) (přehled běžících AI labů, bezpečný úklid cache a tiché řízení ventilátoru na Apple silicon) a [**CodexBar**](https://codexbar.app/) (`brew install --cask codexbar`, přehled zbývajících AI limitů přímo v horní liště Macu).

New product? Add `<product>/README.md` + `<product>/AGENTS.md` and a row above; its private runbooks and templates go in the private twin under `internal/<product>/`.
