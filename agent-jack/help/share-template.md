# Share a Bot as a template

> Publish a Bot's full setup as a public link, check what it reveals, update it, or revoke it.

A shared template is a public link to a Bot's full setup. Anyone with the link can read the Bot's instructions, skills and routines word for word, and import a copy.

## How do I share a Bot?
1. In the Bot's settings select **Share template**, or choose **Share as template** in its **…** menu.
2. In the **Public template preview**, open and check every part. Visitors can read all of it, so first remove anything private.
3. Choose **Link expires after**: 1 day, 7 days or 30 days.
4. Select **Publish and copy**. The link is copied.

## Consent: what becomes public?
Everything in the **Public template preview** is public to anyone with the link:

- Bot name, domain, kind, and avatar style and prompt.
- The full instructions and preferences.
- Skill names, their full text, and every file bundled with them.
- Routine titles, schedules and full prompts.
- Identity and personality, including voice and autonomy level.
- Proactive Mode settings and standing instructions.
- Model, engine, fallback, failover and context settings.
- Browser preference, mention handles, and the plugins, MCP presets and capabilities the Bot asks for.
- The link's version and dates.

These stay private: memory, connected accounts and connectors, credentials and tokens, computer access, conversation history and host permissions. Jack replaces keys and tokens it recognizes with a redaction mark, but it cannot recognize every secret or private detail. Check the text yourself.

Updating creates a new version at the same link. Revoking disables it immediately.

## How do I update or revoke a link?
Open **Share actions**:

- **Refresh shared link**, then **Update and copy**, publishes the Bot's current setup at the same link.
- **Revoke shared link**, then **Revoke link**, turns the link off at once. Visitors then see **This template is no longer shared.**

## What happens when I import a Bot?
_Matching UI messages:_ `This shared template changed since you viewed it. Review the latest version, then import again.`; `This Bot file was changed after export or is damaged. Ask for a new export.`

An import makes a new Bot in your workspace. For safety it starts restricted, and Jack lists what it held back:

- **Skills are quarantined.** No Bot can use them until you select **Review skills in Canvas**, read each one and approve it. No imported skill is pinned.
- **Tools stay off.** Browser, plugins and connectors are listed, not turned on. Turn on what you need in the Bot's settings.
- **Autonomy starts at Level 2 (Ask First / Draft) at most.** Raise it in the Bot's settings after your review.
- **Routines start paused.**

If the owner updates the link while you look at it, the import stops. Select **Reload the latest version**, review it, then import again. Jack also refuses a Bot file that was changed after export: ask for a new export.

## Sharing errors
_Matching UI messages:_ `Sign in again to manage this link.`; `This Bot or shared link is no longer available.`; `The link changed in another window. Refresh and try again.`; `Review the template again before sharing.`; `Template sharing is unavailable.`; `This Bot does not have a persisted seat yet.`; `The link is ready, but the browser could not copy it.`; `The Bot could not be saved before sharing.`

- **Changed in another window** or **Review the template again**: reopen the preview, then share.
- **Could not copy**: the link exists. Copy it with **Copy**.
- **No persisted seat yet** or **could not be saved**: the Bot is not saved on the server yet. Reload, then share again.
- **Unavailable**: try again later.
