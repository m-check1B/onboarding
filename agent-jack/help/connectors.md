# Connectors

> Connect your accounts so Bots can read them inside Talk, and choose which account a request uses.

Connectors let Bots use your accounts, such as Notion, Stripe or ClickUp, inside Talk.

## How do I connect Gmail or Google Calendar?
Jack's built-in Gmail, Calendar and Drive connectors are retired. Use Google Workspace in one of these ways:

- Connect it in your own lab: Claude, Antigravity/Gemini, Codex or OpenCode.
- Add Google's official Workspace MCP server.

To bring e-mail into the Mailroom, forward it there from your mail service, Gmail included. Your administrator has to set this up first.

## How do I disconnect an old Google sign-in?
_Matching UI messages:_ `Google is not fully disconnected yet. Press Disconnect again.`; `Google could not be reached. Press Retry again.`

Open **Settings › Keys**. If Jack still holds a sign-in from before, you see **Old Google sign-in**. Select **Disconnect** next to it, then confirm with **Disconnect and delete**.

This permanently deletes, for your whole seat, every message Jack imported from Gmail into the Mailroom and the drafts that belong to them. It does so for Gmail, Calendar and Drive alike. E-mail you forwarded to the Mailroom and your original messages in Google stay.

If Google has not confirmed the disconnect yet, the sign-in stays in the list. Jack no longer uses it. Select **Retry** to check again.

## How do I connect Notion, Stripe or another token connector?
Some connectors use a token you create in that app. Select **Connect**, paste the token into **Paste token**, then select **Grant**.
_Matching UI messages:_ `Paste a {name} token, then Grant.`; `{name} is not granted on this Mac Talk.`

Jack stores it for this seat. Never paste a token into a Talk message.

## What can GitHub, Vercel, X and Calendly do?
Each one looks things up inside Talk:

- **GitHub**: searches repositories. You cannot connect it yourself; it works only where the operator has set it up.
- **Vercel**: lists deployments. Connect it with a token, as above.
- **X**: searches posts. Connect it by signing in to X in the opened window. You then see **X is connected.**
- **Calendly**: lists scheduled events. Connect it with a token, as above.

## Consent: what can a connected account do?
Connectors run only inside Talk, when you or a Bot ask. Jack does not create a provider dashboard, and an empty result stays empty.

A Bot added from Marketplace never connects your accounts. You connect each one yourself and grant only the access you want. The **×** next to a connector (**Remove {name}**) revokes the access.

## How do I connect ClickUp?
ClickUp shows as **Connected**, **Needs auth** or **Unavailable** on its connector status. Approve access in the ClickUp window, then return to Jack. The connection belongs only to your seat, including on a friend's seat. **Disconnect** removes that seat's saved ClickUp grant. To remove Agent Jack from ClickUp's own authorized-app list too, revoke it in ClickUp after disconnecting. ClickUp works on hosted Talk only.

## How do I chat with Jack from Telegram?
1. In Telegram, open **@BotFather**, send `/newbot` and follow its steps to get a bot token.
2. In **Settings › Telegram**, paste the token and select **Connect Telegram bot**.
3. Select **Open in Telegram** and press **Start**. Back in Jack, check the name under **Is this you?** and select **Yes, pair my Telegram**.

You can then send Jack text, files, photos and voice notes, and answer approvals, from Telegram. **Disconnect** stops delivery immediately.

## How do I connect WhatsApp?
<!-- requires: whatsapp -->
**Settings › WhatsApp** is experimental. Open it in Agent Jack Desktop, select **Connect WhatsApp**, then scan the QR code on your phone under **Settings → Linked Devices → Link a Device**. The connection runs on your computer. Jack answers only in your own Note-to-Self chat, or in one personal Jack group you choose, and ignores all other chats.

## How do I set up phone calls and SMS? (Beta)
Turn on **Telephony & SMS** under **Beta features** in Settings to show **Settings › Telephony**. The tab also needs a seat with key or phone access.

There you connect Odorik for voice and SMSbrána for SMS. Saved passwords are sealed in Jack Vault. **Record call audio** is off by default.

## The connection did not finish
_Matching UI messages:_ `The connection didn't finish. Try Connect again.`; `Finish Google sign-in in the opened window, then click Connect again.`; `Gmail OAuth could not start. Try Connect again.`; `Gmail OAuth is not configured on this Mac Talk.`; `Adding another Gmail account is only available on hosted Talk`; `{name} self-service connection is not available yet.`; `Finish Google sign-in to add this Gmail account.`; `Another Gmail account could not be started.`; `Finish Google Calendar sign-in in the opened window, then click Connect again.`; `Finish X sign-in in the opened window, then click Connect again.`

- **Didn't finish** or **could not start**: select **Connect** again and complete the provider window.
- **Finish Google sign-in in the opened window**: the window is still open, maybe behind Jack.
- **Not configured on this Mac Talk** or **only on hosted Talk**: use the hosted Jack desk.
- **Self-service connection is not available yet**: this connector cannot be connected by you yet.

## A connector card says missing or empty
_Matching UI messages:_ `{Connector} is not configured. No tool result.`; `Status missing. No fake connected.`

**{Connector} · missing** means that connector is not connected for this Talk yet.

**Called. Result was empty.** means the account answered with nothing, for example no matching messages. Jack never fills an empty result with made-up data.
