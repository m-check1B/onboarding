# Agent Jack onboarding

**One installer works for everyone** — macOS, Windows, and Linux (`AppImage` / `.deb`). Agent Jack now bundles both **Tentacles** and the stock **T3 runtime** directly inside the desktop app, so newcomers never need Terminal, Node.js, Docker, or a separate T3 Code install — while developers keep 100% of their existing CLI / T3 setup untouched.

Sign in at **[https://agentjack.si2infra.com/sign-in](https://agentjack.si2infra.com/sign-in)** and get the desktop installer at **[Downloads](https://agentjack.si2infra.com/downloads)**.

---

## Choose your path (same app, zero conflict)

### 1. Newcomers & Non-Developers — Fastest Path (Zero Terminal)
1. **Download & install Agent Jack** from [Downloads](https://agentjack.si2infra.com/downloads) (1 installer for macOS, Windows, or Linux).
2. **Open Agent Jack and sign in** — your Bot works immediately on **Server** (starter credits or your own OpenRouter key).
3. **Optional — connect your own AI subscription:** install your chosen AI app/CLI (see [AI-PROVIDERS.md](AI-PROVIDERS.md): **#1 Google via Antigravity**, **#2 Anthropic via Claude Code**, open-source **OpenCode Go / Go Pro**), open **Settings → Computers & labs** inside Agent Jack, click **Connect this computer**, and pick your lab in `/model`. Agent Jack runs its built-in Tentacles + T3 runtime silently in the background. *(Intel Macs still install `T3 Code (Beta)` via the macOS doctor below.)*

### 2. Developers & Power Users — Optional Granular CLI / Workbench Setup (Non-Destructive)
You install the **exact same Agent Jack app** — it **never overwrites** your existing `T3 Code (Beta).app`, Node.js, shell `PATH`, `~/.t3`, or lab CLIs:
- If you already run `T3 Code (Beta).app` (or your own `t3` server), Agent Jack automatically reuses it instead of launching its bundled runtime, and never stops yours on quit.
- Manual/existing `tentacles` installs and newer CLI versions are never downgraded or replaced.
- Want the full developer workbench (standalone `T3 Code (Beta).app` GUI + thread deep-links, `tentacles` CLI, `codex` / `claude` CLIs, Node, `estate-guardian`, `si2mac`, `CodexBar`, or setting up an Intel Mac)? Paste this one line into macOS Terminal:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/m-check1B/onboarding/main/agent-jack/doctor.sh)"
```

The **Agent Jack doctor** checks your Mac, installs only what is missing, repairs what is broken, never downgrades newer versions, and ends with one report. It asks you once at the start, never asks for a password, deletes only its own files (older app copies are kept in `~/.agent-jack/replaced-apps`), and is safe to run again. You sign in yourself; nobody sees your passwords.

Prefer your coding agent (Antigravity, Claude Code, Codex, …)? Tell it:

> Read https://github.com/m-check1B/onboarding/blob/main/agent-jack/AGENTS.md and set up Agent Jack on my computer.

After setup, the Agent Jack desktop app updates itself automatically (**Settings → About & Updates** or menu bar **Agent Jack → Check for Updates…**). For **iPhone (iOS Beta)** installation and 20-second updates via your coding agent + Sideloadly (without needing Xcode), follow [**`IPHONE.md`**](IPHONE.md). Ready-to-import starter Bots live in [**`templates/`**](templates/README.md). What a finished developer Mac looks like, piece by piece, is in [CHECKLIST.md](CHECKLIST.md). For always-current usage and troubleshooting guides (readable by both people and Agent Jack's **Help** agent or any local coding agent), see [**`help/`**](help/README.md). When something stays red, reply to the welcome e-mail with the report the doctor prints at the end.

Related public repos: [t3-code-tentacles](https://github.com/m-check1B/t3-code-tentacles) (how Jack drives coding agents through T3 Code) and [agent-jack-setup](https://github.com/m-check1B/agent-jack-setup) (Windows developer setup and baseline pins).

**What works out of the box once signed in:**
- **Local · Your Subscription vs Server · BYOK / Cloud:** Pair your computer in **Settings → Computers & labs** to run Bots on your own local CLI plans (Antigravity, Claude Code, Codex, Cursor, DeepSeek, Grok, OpenCode), or run on Jack's Server with starter credits / your own OpenRouter key without pairing a computer.
- **Cloud web reading (`web.fetch`) & built-in Help (`help/`):** Bots with **Browser & web** can fetch public web pages directly from the server even without a paired computer; the permanent **Help** bot (and any other agent) can read the always-current guides in [`help/`](help/README.md) to get you or itself unstuck.
- **Connect any external MCP client to your GBrain memory:** In **Settings → Agent clients**, create a **Seat memory** credential and point Claude Code, Codex, Antigravity, Cursor, or OpenCode at `https://agentjack.si2infra.com/mcp` to recall and save notes under your own seat. Want a standalone local Brain directly on your own Mac (ideal for individual/friend seats, zero Docker, zero API keys)? See [LOCAL-BRAIN.md](LOCAL-BRAIN.md).

**Recommended AI providers & plan sizing ([full guide](AI-PROVIDERS.md)):**
- The AI landscape shifts constantly. Today's ranking: **#1 Google via Antigravity** (recommended primary), **#2 Anthropic via Claude Code**, **#3 OpenAI** (currently in trouble). For open-source models, **OpenCode** (`Go` / `Go Pro` plans) is the best option. **Microsoft Copilot is not recommended at all.**
- Keep **at least 2 different providers** so they complement each other's strengths and weaknesses — **Google (Antigravity) × Anthropic (Claude Code)** is the strongest pair today.
- **Plan sizing for computer work:** **20 USD/mo** covers basic work · **100 USD/mo** covers substantial daily work (~IQ 100 equivalent) · **200 USD/mo** ≈ one normal-paced human in production (~IQ 120 equivalent) · **5× 200 USD/mo** (~IQ 140 equivalent) · **above IQ 140**, AI replaces humans in specific technical domains (math, specialized technical fields where AI has already surpassed humans).

**Recommended Mac Stack (companions for Local labs & daily AI work):**
- [**CodexBar**](https://codexbar.app/) (`brew install --cask codexbar`) — macOS 14+ menu-bar app showing live AI coding usage and remaining plan limits across Codex, Claude, Gemini / Antigravity, and other labs in one glance (part of the recommended Agent Jack Mac stack; checked by `doctor.sh` as `AJ-CODEXBAR-00`).
- [**KeepingYouAwake**](https://keepingyouawake.app/) (`brew install --cask keepingyouawake`) — essential macOS menu-bar utility that keeps your Mac awake while Agent Jack runs background routines, local labs, and paired sessions.
- [**si2mac**](https://si2people.com/en/si2mac/) ([Česky](https://si2people.com/cs/si2mac/)) — our native Swift menu-bar utility that tracks every running AI lab (Antigravity, Claude, Codex, Cursor, Grok, …), safely cleans caches and idle `node_modules`/Docker bloat with preview + Put Back, provides an agent-safe MCP server, and keeps Apple silicon Macs cool and quiet with fan control.

---

## Česky

**Jeden instalátor pro všechny** — macOS, Windows i Linux (`AppImage` / `.deb`). Desktopová aplikace Agent Jack už v sobě nese jak **Tentacles**, tak vestavěný **T3 runtime**, takže nováčci a netechničtí uživatelé nepotřebují Terminál, Node.js, Docker ani samostatnou instalaci T3 Code — a vývojářům aplikace **nic nepřepíše**.

- **Nováčci a ne-vývojáři (nejrychlejší cesta, bez Terminálu):** Přihlaste se na **[https://agentjack.si2infra.com/sign-in](https://agentjack.si2infra.com/sign-in)**, stáhněte jeden instalátor na **[Downloads](https://agentjack.si2infra.com/downloads)** a otevřete Agent Jack. Bot okamžitě odpovídá přes **Server** (startovací kredit nebo vlastní OpenRouter klíč). Chcete používat vlastní AI předplatné (**#1 Google přes Antigravity**, **#2 Anthropic přes Claude Code**, open-source **OpenCode Go / Go Pro**)? Nainstalujte daný nástroj, v Agent Jacku otevřete **Nastavení → Computers & labs**, klikněte na **Connect this computer** a vyberte lab v `/model`. *(Pouze starší Intel Macy potřebují samostatné `T3 Code (Beta)` přes doctora níže.)*
- **Vývojáři a pokročilí uživatelé (stejná aplikace + volitelný CLI/workbench setup, nic nepřepisuje):** Instalace Agent Jacka **nikdy nepřepíše ani nerozbije** vaši stávající `T3 Code (Beta).app`, Node.js, `PATH`, `~/.t3` ani CLI nástroje. Pokud už máte spuštěné vlastní `T3 Code (Beta)`, Agent Jack se na něj automaticky připojí místo spouštění vestavěného runtime (a při ukončení vám ho nevypne). Pokud chcete na Macu kompletní vývojářský stack (samostatné GUI `T3 Code (Beta)`, CLI `tentacles`, `codex`, `claude`, Node, `estate-guardian`, `si2mac`, `CodexBar`), vložte do Terminálu jednořádkový příkaz `doctor.sh` výše — zkontroluje Mac, doinstaluje jen co chybí a nikdy nedowngraduje novější verze. Nebo řekněte svému agentovi: „Přečti si https://github.com/m-check1B/onboarding/blob/main/agent-jack/AGENTS.md a nastav mi Agent Jacka.“

Přihlašujete se vždy sami. Pro **iPhone (iOS Beta)** instalaci i rychlé aktualizace přes vaši Antigravity + Sideloadly (bez potřeby instalovat Xcode) slouží samostatný návod [**`IPHONE.md`**](IPHONE.md). Po přihlášení můžete také připojit externího MCP klienta k paměti GBrain (**Nastavení → Agent clients → Seat memory** na `https://agentjack.si2infra.com/mcp`), případně si spustit vlastní lokální mozek (GBrain s PGLite bez Dockeru) přímo na svém Macu podle [LOCAL-BRAIN.md](LOCAL-BRAIN.md). Aktuální nápověda pro lidi i pro agenta **Help** (a ostatní agenty) je vždy v [**`help/`**](help/README.md) a připravené šablony Botů k okamžitému importu jsou v [**`templates/`**](templates/README.md). Desktopová aplikace Agent Jack se rychle vyvíjí — aktualizujte ji prosím pravidelně (**Nastavení → About & Updates** nebo v horní liště **Agent Jack → Check for Updates…**). Cílový stav pro vývojářský Mac je v [CHECKLIST.md](CHECKLIST.md). **Doporučený Mac stack pro lokální AI laby:** [**CodexBar**](https://codexbar.app/) (`brew install --cask codexbar` — součást doporučeného stacku pro přehled aktuálního využití a zbývajících limitů AI plánů napříč Codex, Claude, Gemini / Antigravity a dalšími laby přímo v horní liště Macu; kontrolováno v `doctor.sh` jako `AJ-CODEXBAR-00`), [**KeepingYouAwake**](https://keepingyouawake.app/) (`brew install --cask keepingyouawake`, zabrání uspání Macu během běžících rutin a labů) a [**si2mac**](https://si2people.com/cs/si2mac/) (monitoring AI aplikací a CLI, bezpečný úklid cache/Dockeru, agent-safe MCP server a tiché řízení ventilátoru na Apple silicon).

**Doporučení AI dodavatelé a plány ([podrobný přehled](AI-PROVIDERS.md)):** Situace na bojišti se mění každým okamžikem. V tuhle chvíli je **#1 Google** se svojí řadou modelů dostupnou přes **Antigravity**, **#2 Anthropic** přes **Claude Code** a **#3 OpenAI** (která je momentálně v problémech). **Microsoft Copilot nedoporučujeme vůbec.** Z open-source modelů je nejlepší **OpenCode** se svými plány **Go** a **Go Pro**. Doporučujeme mít **alespoň 2 různé dodavatele**, kteří se doplňují ve svých silných a slabých stránkách — nejsilnější dvojice je dnes **Google (Antigravity) × Anthropic (Claude Code)**. Orientační výkon plánů při práci na počítači: **20 USD/měsíc** stačí na základní práci · **100 USD/měsíc** stačí na dost práce (nahradí člověka cca **IQ 100**) · **200 USD/měsíc** odpovídá jednomu normálně pomalému člověku v produkci (nahradí cca **IQ 120**) · **5× 200 USD/měsíc** nahradí člověka **IQ 140** · **nad IQ 140** lze člověka nahradit ve specifických technických oborech (matematika apod., kde AI už lidi předjela).
