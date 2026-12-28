# Provider, model and fallback

> Choose which provider and model a Bot uses, set a fallback, and pick its thinking level.

Each Bot has its own route: a provider and model, an optional fallback, and a thinking level. Different Bots can use different models.

## Classifier or Select: who picks the engine?
In **Settings › Engine**, the **Auto-select best lab & tools** toggle turns automatic routing (**Classifier**) on or off. When on, Agent Jack classifies each job once (`gemini-decision-1` with local deterministic fallback) to pick the best allowed lab, model, skills, and connectors within your workspace ceilings. Turning it off keeps manual/preference selection without overriding pinned Bots.

Neither mode silently answers on an unauthorized engine. If nothing allowed is ready, the reply says so with **Open Bot settings**.

## How do I change a Bot's model?
Open the Bot's settings (the gear in its Talk). Under **How I work**, select **Choose lab & model** and pick the lab and model. It is the same picker that `/model` opens in Talk.

Below it, **Routing Preferences** takes what you prefer in words, for example "prefer Codex, cheap". It saves as soon as you leave the field.

If this seat does not have route control, the operator sets each Bot's route and it cannot be changed. Settings then shows the read-only route line, for example **Default engine**.

Live voice does not use the Bot's model. It uses the workspace voice lab: **Gemini Vertex** (default), **OpenAI Live** or **xAI (Grok)**. **Dictate** works with any Bot.

## Consent: when is the fallback used?
A fallback is used only when the primary cannot start: it is not ready, the engine could not start, the route was refused before execution, or the Local computer is offline. Setting a Server fallback on a Local-pinned Bot is especially important for mobile and web use, so the Bot still answers when your laptop is closed or offline. A timeout or an exit after the process started is not retried, because tools may already have run. Sign-in, policy, and consent failures are not retried. The next message starts on the primary again, unless you select **Retry on {model}**.

Routines follow their own rule: your scheduled routines and **Run now** run on a paired Local engine while that computer is awake and online; runs started by outside triggers need a Server engine. See Routines.

## What does Thinking change?
**Thinking** sets how much the model reasons before it answers. The choices depend on the model, usually **off**, **low**, **medium** and **high**. New Bots use the Default engine, where Thinking starts at **low**. When you choose a model, Thinking switches to that model's own default.

## What does Retry on (model) do?
When a Bot's engine fails, Talk shows a strip with **Retry on {model}** if the Bot has a fallback. It makes the fallback this Bot's main engine, keeps the failed one as its fallback, and sends the same message again once.

Without a fallback, the strip offers **Open Bot Settings** so you can choose another engine.

## The Provider list is empty
_Matching UI messages:_ `No allowed providers`; `No allowed models`

- **No allowed providers**: no provider this seat may use is ready on this Jack yet. Talk still works.
- **No allowed models**: the chosen provider has no model this seat may use. Choose another **Provider**.
- A Group Talk has no model of its own: open a single Bot's Talk to change its model.
