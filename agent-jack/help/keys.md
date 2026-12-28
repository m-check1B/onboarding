# Keys

> Add an xAI key to this Jack instance safely, and switch which key is active.

**Settings › Keys** holds the provider keys this Jack instance uses, such as the xAI key for Grok voice. Only the operator sees this tab.

To run Bots on your own OpenRouter key, add it in **Settings › Engine**.

## How do I add an API key?
1. Pick a provider in **Settings › Keys** (listed alphabetically: Anthropic, Google (AI Studio), OpenAI, OpenCode, OpenRouter, xAI) and select **Get key** if you need to create one.
2. Paste the key directly into **Paste API key for** and select **Save key** (provider is auto-detected when possible).
3. Or drop a single-line `.txt` or `.key` file on **Or drop a key file**.

For Google: paste a **Google AI Studio** key (`AIza…`) here for Gemini models. **Vertex AI** (GCP project + service-account JSON) is configured separately in **Settings › Voice**.

You see **Stored {provider}/{slot}. Secret never entered Talk.** The first key is `default`, then `key-2`, `key-3` and so on.

## Consent: where are keys kept?
_Matching UI messages:_ `Keys stay in Settings → Keys. Talk will not store that secret.`

Keys are stored on this Jack instance and never shown in Talk. Do not paste secrets into Talk.

If you paste something that looks like a key into a Talk message, Jack refuses to store it.

A key row shows only a short hint, its length and where it came from, never the key.

Guardian Angel never pastes, imports or reads keys.

## How do I switch the active key?
Each key row shows **Active** or a **Use** button. Select **Use** on the key you want. You see **{provider}/{slot} is active on this Jack instance.**

## Import a key a Bot saved on the guest
If a key file such as `/workspace/xai.key` is on the guest computer, it is listed under **Computer /workspace**. Select **Import and shred**. Jack moves it into the vault and deletes the guest file.

## Key errors
_Matching UI messages:_ `That file does not look like an xAI key. Save the key from console.x.ai, then drop it.`; `Key import failed. No secret was stored in Talk.`

- **Does not look like an xAI key**: the file holds something else, or more than the key. Save only the key, on one line.
- **Key import failed**: nothing was stored. Try the file again.
