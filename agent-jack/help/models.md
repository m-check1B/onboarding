# Provider, model and fallback

> Choose which provider and model a Bot uses, set a fallback, and pick its thinking level.

Each Bot has its own route: a provider and model, an optional fallback, and a thinking level. Different Bots can use different models.

## Classifier or Select: who picks the engine?
In **Settings › Engine**, the **Auto-select best lab & tools** toggle turns automatic routing (**Classifier**) on or off. When on, Agent Jack classifies each job once (`gemini-decision-1` with local deterministic fallback) to pick the best allowed lab, model, skills, and connectors within your workspace ceilings. Turning it off keeps manual/preference selection without overriding pinned Bots.

Neither mode silently answers on an unauthorized engine. If nothing allowed is ready, the reply says so with **Open Bot settings**.

## How do I change a Bot's model?
Open the Bot's settings (the gear in its Talk) and describe what you prefer in **Preferences** (words rather than dropdowns). Changing the route saves as soon as you leave the field.

If this seat does not have route control, the operator sets each Bot's route and it cannot be changed. Settings then shows the read-only route line, for example **Default engine**.

## Consent: when is the fallback used?
A fallback is used only when the primary cannot start: it is not ready, the engine could not start, the route was refused before execution, or the Local computer is offline. Setting a Server fallback on a Local-pinned Bot is especially important for mobile and web use, so the Bot still answers when your laptop is closed or offline. Routines need a Server engine as the Bot's own engine: they never run on Local. A timeout or an exit after the process started is not retried, because tools may already have run. Sign-in, policy, and consent failures are not retried. The next message starts on the primary again, unless you select **Retry on {model}**.

Live voice works with Grok Bots for now; **Dictate** works with any Bot.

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
