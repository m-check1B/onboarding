# Local Brain (GBrain on Your Own Mac)

For individual and friend seats whose Bots run locally on their own Mac (via **Antigravity**, **Claude Code**, **Codex**, **OpenCode**, or **T3 Code**), the simplest and fastest way to add a persistent knowledge graph / long-term brain is **GBrain running directly on your Mac** with embedded **PGLite**.

- **Zero Docker, zero external Postgres, zero API keys required** for default keyword + typed knowledge-graph retrieval over plain Markdown notes (`[[wikilinks]]`).
- **One shared local brain across every local lab** — save a decision or grant note in Antigravity or Claude Code, recall it from any other local lab or Agent Jack Local Bot over local MCP / CLI.
- **Your data stays on your Mac** in your own Markdown folder + local PGLite index.

> **Important:** Do **not** run `npm install gbrain` — the package with that name on npm is unrelated. Install **only** from the official GitHub repository (`https://github.com/garrytan/gbrain`).

---

## Fastest Setup (Let Your Agent Install It)

Open **Antigravity** or **Claude Code** on your Mac and paste:

> Read https://github.com/garrytan/gbrain/blob/main/INSTALL_FOR_AGENTS.md and set up local self-hosted GBrain on my Mac using embedded PGLite (keyless default, zero Docker), initialize my brain folder, and connect the local `gbrain` MCP server to my local coding agents. Do not use npm's `gbrain` package.

Once installed:
1. Keep your notes, projects, people, and decisions as plain Markdown files inside your brain folder.
2. Connect the local `gbrain` stdio MCP server in your local labs (Antigravity / Claude Code / Codex / T3 Code) so every Local Bot turn automatically has search, recall, and write access to your personal brain.
3. Optional later upgrade: add an embedding key (e.g., Voyage or OpenAI) for hybrid vector + keyword search, or expose it privately over Tailscale if you ever want remote access from another machine.

---

## Česky — Lokální mozek (GBrain přímo na vašem Macu)

Pro samostatné a friend seaty, jejichž Boty běží lokálně na vlastním Macu (**Antigravity**, **Claude Code**, **Codex**, **OpenCode**, **T3 Code**), je nejčistší a nejrychlejší cesta mít **vlastní GBrain přímo na svém Macu** s vestavěnou databází **PGLite**:

- **Nula Dockeru, nula externího Postgresu, nula API klíčů** pro výchozí fulltext + grafové vyhledávání nad obyčejnými Markdown poznámkami (`[[wikilinks]]`).
- **Jedna společná paměť pro všechny lokální laby** — co uložíte v Antigravity nebo Claude Code, hned vidí i ostatní lokální Boty a agenti.
- **Všechna data zůstávají lokálně u vás na Macu.**

> **Pozor:** Neinstalujte `gbrain` přes `npm install gbrain` (jde o jiný, nesouvisející balíček). Instalujte výhradně z oficiálního repozitáře `https://github.com/garrytan/gbrain`.

### Nejrychlejší instalace (přes vlastního agenta)

V **Antigravity** nebo **Claude Code** na svém Macu vložte tento pokyn:

> Přečti si https://github.com/garrytan/gbrain/blob/main/INSTALL_FOR_AGENTS.md a nastav mi lokální self-hosted GBrain přímo na mém Macu s vestavěnou databází PGLite (bez Dockeru a bez nutnosti API klíčů), inicializuj mi složku s mozkem a připoj lokální `gbrain` MCP server do mých lokálních AI agentů (Antigravity / Claude Code / T3 Code). Nepoužívej balíček `gbrain` z npm.
