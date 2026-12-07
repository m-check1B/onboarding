# Friend seats

> What a friend seat can and cannot do, the daily limit, and how the operator adds or removes a friend.

A friend seat is a hosted Jack seat that the operator has invited. It has its own TOP G, Talks, Bots, plugins, connectors and Marketplace imports. Its data and daily allowance are isolated from every other seat.

## What can a friend seat do?
A friend seat gets the full product, subject to the capabilities currently assigned to that seat. It can:

- talk with its own TOP G and create Bots and group Talks;
- add Bots from Marketplace and connect its own accounts (connectors);
- ask TOP G to run routines on a schedule, like a morning check-in;
- use other product capabilities when they are assigned to the seat.

Help, buttons and settings follow the signed-in seat's capabilities. If a capability is not assigned, its controls and detailed help are hidden and the server refuses the action. This does not expose or borrow another seat's data.

## Consent: what the operator decides for a friend seat
_Matching UI messages:_ `Not available on this seat.`; `Only the account owner can change the timezone.`; `Only the account owner can change the update channel.`

- Your Bots use the provider, model and thinking level the operator set. You cannot change a Bot's route or fallback. A team you import uses the seat default instead of the team's own routes.
- The timezone and update channel belong to the account owner. On a friend seat, times use your device's timezone.
- **Not available on this seat.** means that feature is operator-only. Nothing ran.

## Daily limit reached
_Matching UI messages:_ `Daily limit reached. It resets at {time}.`

A friend seat can send 50 messages and use 50 model turns in any rolling 24 hours, unless the operator set another number. Model turns include Bot replies, retries and routine runs.

The limit counts from your oldest use in the last 24 hours, not from midnight. The message shows when your next slot frees up, in your account's time zone.

## Which requests use a slot, and which get it back?
Free, never counted: Stop, and replays of a request already sent. Dry runs are counted like any other turn.

A slot comes back only when no model work happened:

- a message that was not saved;
- a Bot reply that never started, because Stop won, the Bot was busy or unavailable, or no run was created.

Once the model has started, the turn stays counted, even if the reply then fails. A routine run is counted when it fires, whatever happens next.

The operator's own seat has no limit.

## How is a friend added or removed?
_Matching UI messages:_ `This seat is no longer admitted`

There is no invite button. The operator does it on the server:

1. The friend signs in to hosted Jack once.
2. The operator provisions the seat and adds the friend to the allowed list.

To remove a friend, the operator takes them off the list. They are cut off on their next request, and their scheduled routines stop with **This seat is no longer admitted**. Their data is not deleted.

Guardian Angel cannot add or remove friends.
