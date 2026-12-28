# Effective Local Models Setup with Agent Jack

[English](#english) · [Česky](#česky)

> **Included on every Agent Jack tier:** Every Agent Jack plan (Personal, Team, Business, Ultra, and Friend seats with Local labs enabled) runs local open-weight models **out of the box** — zero extra platform fees, zero per-token cloud bills, and full privacy because prompts and files never leave your computer or private LAN.

---

## English

### Why run local models with Agent Jack (and when to combine with cloud)

Local open-weight models turn Agent Jack into a **zero-token-cost, private, offline-capable** assistant on your own Mac, Windows PC, Linux workstation, or dedicated always-on home/office machine.

The most effective setup for daily work is **hybrid routing** (different Bots can use different engines):

| Workload | Best Engine | Why |
|---|---|---|
| Notes, triage, summaries, drafting, private documents, local file search, high-frequency routines | **Local model** (`Local · OpenCode`) | Zero token cost, works offline, sensitive data never leaves your hardware |
| Hard multi-file engineering, architecture, deep code review, complex debugging | **Cloud frontier lab** (`Local · Antigravity`, `Local · Claude Code`, or `Server · OpenRouter`) | Stronger multi-step reasoning and massive context windows (see [AI-PROVIDERS.md](AI-PROVIDERS.md)) |
| Scheduled 24/7 routines while your laptop is closed | **Always-on local Edge machine** (Mac mini / Mac Studio / Linux box) **or** a **Server BYOK fallback** | Keeps routines running reliably even when your notebook sleeps |

---

### 1. Realistic Hardware & Memory Sizing

Local model quality and speed depend primarily on **unified memory (Apple Silicon)** or **GPU VRAM (NVIDIA / AMD)** and **memory bandwidth**. Always leave **25–30% RAM headroom** for macOS/Windows, browser, and Agent Jack itself so the model never swaps to SSD.

| Machine Memory / VRAM | Comfortable Model Size | Context & Quantization | Best Fit with Agent Jack |
|---|---|---|---|
| **16 GB unified RAM** (Apple Silicon) or **8–12 GB VRAM** | 7B–14B dense or ~20B–30B MoE (small active params) | `Q4_K_M` / 4-bit MLX · `32k` context | Fast chat, note triage, summaries, simple scripts, offline Q&A |
| **32–48 GB unified RAM** (MacBook Pro / Mac Studio) or **24 GB VRAM** (RTX 3090 / 4090 / 5090) | 27B–35B dense or 30B–70B MoE | `Q4_K_M`–`Q6_K` / 4-bit MLX · `64k` context | Strong daily driver: reliable MCP tool calling, everyday coding, document workflows |
| **64–128 GB+ unified RAM** (Mac Studio / M-Max / Ultra) or **Multi-GPU / LAN Server** | 70B+ dense or flagship open-weight MoE | `Q4_K_M`–`Q8_0` / 4–8-bit MLX · `64k`–`128k` context | Near-frontier private coding, autonomous routines, shared team LAN inference box |

- **Disk space:** Plan **10–40 GB free SSD** per model family on top of Agent Jack's base 20 GB recommendation.
- **Keep your Mac cool & fast:** Pair local inference with [**si2mac**](https://si2people.com/en/si2mac/) (live RAM headroom + quiet Apple Silicon fan control) and [**KeepingYouAwake**](https://keepingyouawake.app/) so the Mac does not sleep mid-generation.

---

### 2. Pick ONE Local Inference Runtime

You only need **one** local model server. Every option below exposes a standard OpenAI-compatible HTTP endpoint on loopback (`127.0.0.1`):

| Runtime | Best For | Default Local Endpoint | Install / Source |
|---|---|---|---|
| **Ollama** *(recommended default)* | Fastest cross-platform CLI + daemon on macOS, Windows, Linux; simple model pulls & env tuning | `http://127.0.0.1:11434/v1` | [ollama.com](https://ollama.com) (`brew install --cask ollama` on macOS) |
| **LM Studio** | Best visual GUI for non-developers; supports **both Apple Silicon MLX and GGUF** with one-click sliders + headless `lms` CLI | `http://127.0.0.1:1234/v1` | [lmstudio.ai](https://lmstudio.ai) |
| **Apple Silicon MLX (`mlx-lm` / `vllm-mlx`)** | Fastest decode speed & lowest power on Apple Silicon Macs (native unified-memory kernels; often 20–40% faster than GGUF) | `http://127.0.0.1:8080/v1` | Built into LM Studio (MLX backend) or `mlx-lm` via Python |
| **`llama.cpp` (`llama-server`)** | Power users & dedicated Linux/NVIDIA/Mac servers needing exact KV-cache, speculative decoding, and tensor-split control | `http://127.0.0.1:8080/v1` | [github.com/ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) (`brew install llama.cpp`) |

---

### 3. Five Rules That Make Local Models Actually Work Well with Agent Jack

Most frustrating local-model setups fail for the same five reasons. Fix these once and local Bots become fast and dependable:

1. **Choose a tool-calling model (mandatory for Agent Jack):**
   Agent Jack Bots call MCP tools (memory, files, talks, browser, connectors). Always pick a current open-weight **instruct / coder model with native tool-calling support** (for example current **Qwen Coder / Qwen**, **Gemma**, **GLM**, **GPT-OSS**, **DeepSeek**, or **Llama** tool-calling releases). Avoid raw base models or chat-only fine-tunes without a verified tool template.
2. **Raise the context window to at least `32k` (ideally `64k`):**
   Default `4k` or `8k` contexts silently truncate Agent Jack's instructions, MCP tool schemas, and recalled memory — causing loops or ignored tools.
   - **Ollama (macOS):** set persistent defaults once and restart Ollama:
     ```bash
     launchctl setenv OLLAMA_CONTEXT_LENGTH 65536
     launchctl setenv OLLAMA_FLASH_ATTENTION 1
     launchctl setenv OLLAMA_KV_CACHE_TYPE q8_0
     launchctl setenv OLLAMA_KEEP_ALIVE 30m
     ```
     *(On 16 GB machines, use `OLLAMA_CONTEXT_LENGTH 32768`.)*
   - **Ollama (Windows PowerShell — current user):**
     ```powershell
     [Environment]::SetEnvironmentVariable("OLLAMA_CONTEXT_LENGTH", "32768", "User")
     [Environment]::SetEnvironmentVariable("OLLAMA_FLASH_ATTENTION", "1", "User")
     [Environment]::SetEnvironmentVariable("OLLAMA_KV_CACHE_TYPE", "q8_0", "User")
     [Environment]::SetEnvironmentVariable("OLLAMA_KEEP_ALIVE", "30m", "User")
     ```
     Restart Ollama from the system tray afterward.
   - **LM Studio:** Open model load settings → set **Context Length** to `32768` (16 GB RAM) or `65536` (32 GB+ RAM), enable **Flash Attention**, and set **K/V Cache Quantization** to `Q8_0`.
   - **`llama-server`:** Pass `--ctx-size 65536 --flash-attn on --cache-type-k q8_0 --cache-type-v q8_0`.
3. **Enable Flash Attention + `q8_0` KV cache + warm `KEEP_ALIVE`:**
   `q8_0` KV-cache quantization cuts context RAM usage roughly in half at `32k`–`64k` with negligible quality drop. Keeping `OLLAMA_KEEP_ALIVE=30m` prevents 15–30 second cold reloads from disk between messages.
4. **Keep local endpoints private (loopback or private VPN only):**
   Bind local model servers to `127.0.0.1` on a single machine. If you host a dedicated home/office Mac Studio or Linux GPU box for your laptops, expose it **only** over a private encrypted mesh (**Tailscale** or **ZeroTier**) — never on a public IP without authentication.
5. **Use clean model IDs in OpenCode config:**
   Name custom model entries after the actual model (e.g. `qwen3-coder-30b`, `gemma4-27b`). Do **not** use generic names like `auto`, `default`, `best`, or Claude-family names (`claude`, `opus`, `sonnet`) for local models — Agent Jack's execution policy reserves those identifiers.

---

### 4. Connect Local Models to Agent Jack (Zero Conflict with Cloud Labs)

The cleanest way to expose any local runtime (**Ollama**, **LM Studio**, **MLX**, or **`llama-server`**) inside Agent Jack is through **`Local · OpenCode`**. Your existing cloud labs (`Antigravity`, `Claude Code`, `Codex`) stay completely untouched, and your local models appear right next to them in `/model`.

#### Step 1 — Start your local runtime and verify it responds
Example with **Ollama**:
```bash
ollama pull qwen3-coder:30b
curl -s http://127.0.0.1:11434/v1/models | head -c 300
```
*(Pick a smaller model such as a 14B/20B variant on 16 GB RAM, or your preferred tool-calling model in LM Studio / MLX / `llama-server`.)*

#### Step 2 — Install OpenCode CLI (if not installed yet)
```bash
npm install -g opencode-ai
opencode --version
```

#### Step 3 — Add your local provider to `~/.config/opencode/opencode.json`
Create (or merge into) `~/.config/opencode/opencode.json` (on Windows: `%USERPROFILE%\.config\opencode\opencode.json`).

**Example for Ollama (`http://127.0.0.1:11434/v1`):**
```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (Local)",
      "options": {
        "baseURL": "http://127.0.0.1:11434/v1",
        "apiKey": "local"
      },
      "models": {
        "qwen3-coder:30b": {
          "name": "Qwen3 Coder 30B (Local)",
          "tool_call": true,
          "reasoning": true,
          "limit": {
            "context": 65536,
            "output": 16384
          }
        }
      }
    }
  },
  "tool_output": {
    "max_bytes": 16384,
    "max_lines": 400
  },
  "compaction": {
    "auto": true,
    "buffer": "25%",
    "background": false
  }
}
```

> **Using LM Studio, MLX, or `llama-server` instead of Ollama?**
> Keep the exact same structure and just swap `baseURL` and the model ID:
> - **LM Studio:** `"baseURL": "http://127.0.0.1:1234/v1"` (match the exact model ID shown in LM Studio's Developer tab)
> - **MLX / `llama-server`:** `"baseURL": "http://127.0.0.1:8080/v1"` (match `--alias` or the served model ID)
> - **Private LAN / Home Server over Tailscale or ZeroTier:** `"baseURL": "http://<private-vpn-ip>:11434/v1"`

Notice the two performance safeguards included above:
- `"tool_output": { "max_bytes": 16384, "max_lines": 400 }` prevents giant command outputs from overflowing a `32k`–`64k` local context.
- `"compaction": { "auto": true, "buffer": "25%", "background": false }` keeps long local threads stable without hitting OOM.

#### Step 4 — Verify discovery & select the model in Agent Jack
1. Verify OpenCode sees your local model:
   ```bash
   opencode models
   ```
   You should see `ollama/qwen3-coder:30b` (or your configured provider/model ID).
2. In **Agent Jack**, make sure your computer is paired (**Settings → Computers & labs → Connect this computer**), then click **Refresh** so Agent Jack picks up the updated `Local · OpenCode` model list.
3. In any Bot Talk, type **`/model`** (or open **Bot → Details → Choose lab & model**) and pick **`Local · OpenCode`** → your local model.
4. Send a quick test (`Reply only with OK`) and confirm the footer reads **`Ran on Local · OpenCode · …`**.

---

### 5. Fastest Path: Let Your Coding Agent Set It Up

Paste this into **Antigravity**, **Claude Code**, **Codex**, or an existing **Agent Jack** Local Bot:

```text
Read https://github.com/m-check1B/onboarding/blob/main/agent-jack/LOCAL-MODELS.md and set up an effective local model runtime for my Agent Jack on this computer.
1. Inspect my RAM/VRAM, chip/GPU, and free disk space first, and recommend the best runtime (Ollama or LM Studio/MLX) and 1 tool-calling model that fits comfortably with 25-30% RAM headroom.
2. Ask for my confirmation before installing anything or downloading a model.
3. Configure Flash Attention, q8_0 KV cache, 32k or 64k context length (matching my RAM), and warm KEEP_ALIVE, bound strictly to 127.0.0.1.
4. Wire the local model cleanly into ~/.config/opencode/opencode.json (preserving any existing providers) without touching my cloud Antigravity/Claude/Codex labs.
5. Verify with `opencode models` and confirm the model appears under Local · OpenCode in Agent Jack.
```

---

### 6. Troubleshooting Local Models

| Symptom | Most Likely Cause | Fix |
|---|---|---|
| Bot ignores MCP tools, prints raw JSON, or loops | Context window too small (`4k`–`8k`) or model lacks tool-calling training | Set `OLLAMA_CONTEXT_LENGTH` / LM Studio context to `32768`–`65536`, verify `"tool_call": true` in `opencode.json`, and use a tool-calling instruct/coder model |
| First reply takes 30–60+ seconds or machine feels sluggish | Cold model reload or RAM swapping to SSD | Set `OLLAMA_KEEP_ALIVE=30m`; check RAM headroom in **si2mac** / Activity Monitor and step down to a smaller model or `Q4_K_M` quantization |
| Model does not show up in Agent Jack `/model` | OpenCode config typo, runtime stopped, or reserved model name | Run `curl http://127.0.0.1:11434/v1/models` and `opencode models`; avoid reserved names (`auto`, `default`, `best`, `claude`); refresh **Settings → Computers & labs** |
| Scheduled routine fails when laptop lid is closed | Local computer went to sleep | Enable **KeepingYouAwake**, move 24/7 local inference to an always-on home/office Edge machine, or configure a **Server** fallback on that Bot |

---

## Česky

> **Součástí každého tarifu Agent Jack:** Každý plán Agent Jack (Personal, Team, Business, Ultra i Friend seaty s povolenými Local laby) podporuje lokální open-weight modely **rovnou z krabice** — bez příplatků, bez účtování za cloudové tokeny a s plným soukromím (prompty i soubory neopustí váš počítač ani vaši privátní síť).

### Proč používat lokální modely s Agent Jackem (a jak je kombinovat s cloudem)

Lokální modely dělají z Agent Jacka **soukromého, offline a provozně bezplatného** asistenta přímo na vašem Macu, Windows PC, Linux stanici nebo stálém domácím/firemním stroji.

V praxi funguje nejlépe **hybridní zapojení** (každý Bot může mít jiný engine):

| Typ práce | Nejlepší volba | Proč |
|---|---|---|
| Poznámky, třídění, souhrny, návrhy textů, citlivé dokumenty, lokální vyhledávání, časté rutiny | **Lokální model** (`Local · OpenCode`) | Nulové náklady na tokeny, funguje i offline, data neodcházejí mimo váš hardware |
| Náročné programování přes více souborů, architektura, hluboké revize kódu | **Cloudový frontier lab** (`Local · Antigravity`, `Local · Claude Code` nebo `Server · OpenRouter`) | Silnější uvažování ve složitých úlohách a obří kontextová okna (viz [AI-PROVIDERS.md](AI-PROVIDERS.md)) |
| Plánované 24/7 rutiny, i když zavřete notebook | **Stálý lokální Edge stroj** (Mac mini / Mac Studio / Linux server) **nebo** **Server BYOK fallback** | Rutiny doběhnou spolehlivě, i když notebook usne |

---

### 1. Realistický výběr modelu podle paměti (RAM / VRAM)

Rychlost i kvalita lokálního modelu stojí hlavně na **sjednocené paměti (Apple Silicon)** nebo **VRAM grafické karty (NVIDIA / AMD)** a její propustnosti. Vždy nechte **25–30 % RAM volných** pro systém, prohlížeč a Agent Jacka, aby model neswapoval na disk.

| Paměť stroje (RAM / VRAM) | Rozumná velikost modelu | Kontext a kvantizace | K čemu se hodí v Agent Jacku |
|---|---|---|---|
| **16 GB RAM** (Apple Silicon) nebo **8–12 GB VRAM** | 7B–14B dense nebo ~20B–30B MoE (malé aktivní parametry) | `Q4_K_M` / 4-bit MLX · kontext `32k` | Rychlý chat, třídění poznámek, souhrny, lehké skripty, offline dotazy |
| **32–48 GB RAM** (MacBook Pro / Mac Studio) nebo **24 GB VRAM** (RTX 3090 / 4090 / 5090) | 27B–35B dense nebo 30B–70B MoE | `Q4_K_M`–`Q6_K` / 4-bit MLX · kontext `64k` | Silný každodenní základ: spolehlivé MCP nástroje, běžné programování, práce s dokumenty |
| **64–128 GB+ RAM** (Mac Studio / M-Max / Ultra) nebo **Multi-GPU / LAN server** | 70B+ dense nebo vlajkové open-weight MoE | `Q4_K_M`–`Q8_0` / 4–8-bit MLX · kontext `64k`–`128k` | Blízko frontier kvalitě zcela lokálně, autonomní rutiny, sdílený firemní LAN inference server |

- **Místo na disku:** Počítejte s **10–40 GB volného místa navíc** na každou rodinu modelů nad základní doporučení 20 GB.
- **Tichý a stabilní Mac:** K lokálním modelům se skvěle hodí [**si2mac**](https://si2people.com/cs/si2mac/) (hlídání volné RAM a tiché řízení ventilátorů na Apple Silicon) a [**KeepingYouAwake**](https://keepingyouawake.app/) (aby Mac neusnul uprostřed generování).

---

### 2. Vyberte si JEDEN lokální inference server

Stačí jeden nástroj — všechny vystaví lokální OpenAI-kompatibilní HTTP API na loopback adrese (`127.0.0.1`):

- **Ollama** *(doporučený základ)* — nejjednodušší na macOS, Windows i Linuxu (`http://127.0.0.1:11434/v1`, [ollama.com](https://ollama.com)).
- **LM Studio** — nejlepší grafická aplikace pro ne-vývojáře; umí **Apple Silicon MLX i GGUF** jedním klikem a má přehledné posuvníky pro kontext a KV cache (`http://127.0.0.1:1234/v1`, [lmstudio.ai](https://lmstudio.ai)).
- **Apple Silicon MLX (`mlx-lm` / `vllm-mlx` nebo MLX v LM Studiu)** — nejrychlejší generování a nejnižší spotřeba na Macích s Apple Silicon (často o 20–40 % rychlejší než GGUF).
- **`llama.cpp` (`llama-server`)** — plná kontrola pro pokročilé a dedikované Linux/NVIDIA servery (`http://127.0.0.1:8080/v1`, [github.com/ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)).

---

### 3. Pět pravidel, díky kterým lokální modely s Agent Jackem fungují spolehlivě

1. **Vždy model s podporou tool calling:** Agent Jack používá MCP nástroje (paměť, soubory, rozhovory, prohlížeč). Vybírejte aktuální open-weight **instruct / coder modely s nativní podporou volání nástrojů** (např. aktuální řady **Qwen Coder / Qwen**, **Gemma**, **GLM**, **GPT-OSS**, **DeepSeek**, **Llama**).
2. **Zvedněte kontextové okno alespoň na `32k` (ideálně `64k`):** Výchozích `4k`–`8k` tiše ořízne instrukce Agent Jacka, schémata nástrojů i paměť. V Ollamě nastavte `OLLAMA_CONTEXT_LENGTH` (`32768` pro 16 GB RAM, `65536` pro 32 GB+ RAM), v LM Studiu zvedněte **Context Length** přímo u načtení modelu.
3. **Zapněte Flash Attention + `q8_0` KV cache + teplý `KEEP_ALIVE`:** `OLLAMA_FLASH_ATTENTION=1` a `OLLAMA_KV_CACHE_TYPE=q8_0` zhruba rozpůlí nároky dlouhého kontextu na RAM; `OLLAMA_KEEP_ALIVE=30m` zabrání pomalému opakovanému načítání modelu z disku mezi zprávami.
4. **Nikdy nevystavujte lokální port na veřejný internet:** Držte server na `127.0.0.1`. Pokud provozujete stálý domácí nebo firemní Mac Studio / GPU server pro další zařízení, zpřístupněte ho výhradně přes privátní šifrovanou síť (**Tailscale** nebo **ZeroTier**).
5. **Nepoužívejte rezervovaná jména modelů:** V konfiguraci OpenCode pojmenujte modely podle reálného modelu (např. `qwen3-coder:30b`), nikoli `auto`, `default`, `best` ani názvy rodiny `claude`/`opus`/`sonnet` (ty jsou vyhrazené bezpečnostní politikou Agent Jacka).

---

### 4. Propojení s Agent Jackem přes `Local · OpenCode`

Nejčistší propojení vede přes **`Local · OpenCode`** — vaše stávající cloudové laby (`Antigravity`, `Claude Code`, `Codex`) zůstanou nedotčené a lokální modely se objeví hned vedle nich v `/model`:

1. Spusťte lokální server (např. Ollama: `ollama pull qwen3-coder:30b` nebo lehčí 14B/20B variantu na 16 GB RAM) a nastavte proměnné prostředí výše.
2. Nainstalujte OpenCode CLI (`npm install -g opencode-ai`).
3. Do `~/.config/opencode/opencode.json` (na Windows `%USERPROFILE%\.config\opencode\opencode.json`) přidejte blok `"provider"` z anglické části výše s adresou vašeho lokálního serveru (`11434/v1` pro Ollamu, `1234/v1` pro LM Studio, `8080/v1` pro MLX / `llama-server`), `"tool_call": true` a limity `tool_output` / `compaction`.
4. Ověřte příkazem `opencode models`, v Agent Jacku obnovte **Nastavení → Computers & labs** (počítač musí být připojený), v chatu napište **`/model`** a vyberte **`Local · OpenCode`** → váš lokální model.
5. Pošlete zkušební zprávu (`Odpověz jen slovem OK`) a zkontrolujte patičku **`Ran on Local · OpenCode · …`**.

---

### 5. Nejrychlejší cesta: nechte to nastavit svého AI agenta

Vložte tento pokyn do **Antigravity**, **Claude Code**, **Codexu** nebo lokálního Bota v **Agent Jacku**:

```text
Přečti si https://github.com/m-check1B/onboarding/blob/main/agent-jack/LOCAL-MODELS.md a nastav mi na tomto počítači efektivní běh lokálních modelů pro Agent Jacka.
1. Nejdřív zkontroluj moji RAM/VRAM, čip/GPU a volné místo na disku a doporuč mi nejlepší runtime (Ollama nebo LM Studio/MLX) a 1 model s podporou tool calling, který se pohodlně vejde s rezervou 25-30 % RAM.
2. Před každou instalací nebo stažením modelu se mě zeptej na souhlas.
3. Nastav Flash Attention, q8_0 KV cache, kontext 32k nebo 64k podle mé RAM a teplý KEEP_ALIVE, striktně jen na 127.0.0.1.
4. Čistě zapoj lokální model do ~/.config/opencode/opencode.json (zachovej případné stávající providery) a nesahej na moje cloudové laby Antigravity / Claude Code / Codex.
5. Ověř přes `opencode models` a potvrď, že se model objevil v Agent Jacku pod Local · OpenCode.
```
