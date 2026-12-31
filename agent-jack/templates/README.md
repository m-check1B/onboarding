# Agent Jack Starter Templates (`templates/`)

Ready-to-import, zero-secret Bot templates for **Agent Jack** — compatible with Agent Jack's portable `TemplateShareSnapshotV1` contract (`ImportTemplateSnapshotRequestV1`).

Every template here contains **only portable configuration** (name, domain, instructions, skills, optional routine blueprints, avatar, and personality profile) — **never** secrets, memory, credentials, or private history.

---

## Available Starter Templates

| Template File | Role | Best For | Capabilities |
|---|---|---|---|
| [`personal-assistant.json`](personal-assistant.json) | **Personal Assistant** | Daily priorities, inbox/meeting prep, action tracking, concise summaries (EN & CZ) | `browser` |
| [`research-analyst.json`](research-analyst.json) | **Research & Web Analyst** | Evidence-backed market, competitor, vendor, and technical research with source URLs | `browser` |
| [`grants-and-funding-specialist.json`](grants-and-funding-specialist.json) | **Grants & Funding Specialist** | EU / national / Czech subsidy & grant discovery (*dotace*), eligibility checklists, deadlines | `browser` |
| [`sales-and-outreach-manager.json`](sales-and-outreach-manager.json) | **Sales & Outreach Manager** | Lead research, follow-up prep, outreach drafts, pipeline hygiene (always asks before sending) | `browser` |
| [`content-and-marketing-strategist.json`](content-and-marketing-strategist.json) | **Content & Marketing Strategist** | Founder articles (X / LinkedIn), campaign briefs, landing copy, pre-publish fact checks | `browser` |
| [`software-engineer.json`](software-engineer.json) | **Software Engineer** | Codebase exploration, minimal root-cause fixes, tests, and honest verification (great on Local labs) | `browser` |
| [`memory-guy.json`](memory-guy.json) | **Memory Guy** | 4-tier memory curation (T0–T3), cross-Bot recall audits, deduplication, and Company Brain fact proposals | `none` (uses built-in Jack memory & Talk tools) |

---

## How to Import a Template

### Option A — Tell Agent Jack (or your coding agent)
Just ask your Main Bot in Agent Jack (or Antigravity / Claude Code / Codex):

> Import the **Personal Assistant** template from `https://raw.githubusercontent.com/m-check1B/onboarding/main/agent-jack/templates/personal-assistant.json` into my Agent Jack.

### Option B — Import via Agent Jack API / MCP
Each `.json` file is a valid `TemplateShareSnapshotV1` payload ready for `POST /api/talk/v1/template-shares/import-snapshot` (wrapped as `{"snapshot": <file contents>}`) or Agent Jack's template import flow.

### Good to know after import
- **Routes adapt automatically:** Templates carry no private machine IDs or API keys — Agent Jack assigns your seat's best available **Local** or **Server** route automatically on import.
- **Routines start disabled (`enabled: false`):** Review any included routine schedule first, then turn it on if you want it to run automatically.
- **Connectors & permissions stay opt-in:** Connect supported external MCP apps in **Settings** (or Google Workspace through your own lab / Google's official Workspace MCP server — built-in Gmail, Calendar, and Drive connectors are retired) only for the Bots you choose.

---

## Česky — Šablony agentů pro Agent Jacka

Připravené, bezpečné šablony Botů pro **Agent Jacka** (ve standardním přenosném formátu `TemplateShareSnapshotV1` — bez tajemství, klíčů ani soukromé paměti).

- **Jak importovat:** Stačí říct svému hlavnímu Botovi v Agent Jacku (nebo Antigravity / Claude Code): *„Naimportuj mi šablonu Personal Assistant z `https://raw.githubusercontent.com/m-check1B/onboarding/main/agent-jack/templates/personal-assistant.json`“* — případně použít libovolný další soubor z tabulky výše.
- **Po importu:** Agent Jack automaticky přiřadí dostupný **Local** nebo **Server** model vašeho účtu. Případné rutiny jsou po importu vypnuté, abyste si nejdřív zkontrolovali rozvrh a zapnuli je ručně.
