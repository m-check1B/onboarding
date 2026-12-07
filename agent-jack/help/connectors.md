# Connectors

> Connect your accounts so Bots can read them inside Talk, and choose which account a request uses.

Connectors let Bots use your accounts, such as Gmail, Google Calendar, Notion or ClickUp, inside Talk.

## How do I connect Gmail or Google Calendar?
1. Start the Gmail or Google Calendar OAuth connection from your workspace onboarding or connector link.
2. Finish Google sign-in in the opened window, then return to Jack. You see **Gmail is connected.** or **Google Calendar is connected.**

For Gmail on the hosted desk, **Add another account** connects a second mailbox. When you have more than one, pick it under **Gmail account** (**Choose an account**) on the Gmail card before a search runs.

## How do I connect Notion, Stripe or another token connector?
Some connectors use a token you create in that app. Select **Connect**, paste the token into **Paste token**, then select **Grant**.
_Matching UI messages:_ `Paste a {name} token, then Grant.`; `{name} is not granted on this Mac Talk.`

Jack stores it for this seat. Never paste a token into a Talk message.

## Consent: what can a connected account do?
Connectors run only inside Talk, when you or a Bot ask. Jack does not create a provider dashboard, and an empty result stays empty.

A Bot added from Marketplace never connects your accounts. You connect each one yourself and grant only the access you want. The **×** next to a connector (**Remove {name}**) revokes the access.

## How do I connect ClickUp?
ClickUp shows as **Connected**, **Needs auth** or **Unavailable** on its connector status. Approve access in the ClickUp window, then return to Jack. The connection belongs only to your seat, including on a friend's seat. **Disconnect** removes that seat's saved ClickUp grant. To remove Agent Jack from ClickUp's own authorized-app list too, revoke it in ClickUp after disconnecting. ClickUp works on hosted Talk only.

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
