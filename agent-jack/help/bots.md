# Bots and groups

> Create a Bot, choose your Main Bot, reuse exported templates, start a group Talk, and pin, hide, duplicate or delete a Bot.

A Bot is a named assistant with its own Talk, profile and routines. A group Talk puts several Bots in one conversation.

## How do I create a Bot?
_Matching UI messages:_ `Create new Bot needs the API ready.`; `Create new Bot needs live Talk.`; `Agent birth failed.`

1. In the Bot list, select **Create new** (with no Bots yet, select **Create a Bot**).
2. Type a name in **Search or create Bots**, then choose **Create new Bot**. Without a name it is called **New Bot**.

Creating a Bot needs a signed-in, live Talk. If Jack's API is not ready yet, you see **needs the API ready**. Wait a moment, reload, and try again. **Agent birth failed.** means the server refused; nothing was created.

To add a ready-made Bot instead, see Marketplace.

## What is the Main Bot?
_Matching UI messages:_ `Your Main Bot changed. Reload and choose again.`; `This Bot is unavailable and cannot be the Main Bot`

Your Main Bot is the Bot you go to first. It has a ★ and sits at the top of the list.

- Select **Choose Main Bot** in the Bot list, then create one or pick an existing Bot.
- Later, use **Make Main Bot** in a Bot's **…** menu. On the Main Bot it reads **Replace with different Bot**.

The Main Bot can pass work to your other Bots and gets their replies back in its Talk. Each Bot still works under its own permissions.

## How do I move or set up exported Bots?
Any Bot can export its template via **Share template** or the agent template export tool, and you can send the exported files through any channel.

On the receiving side, drop those exported files into any agent's Talk and ask it to set it up. Nothing is changed until you review what the agent proposes.

## How do I start a group Talk?
_Matching UI messages:_ `A group needs at least two Bots.`; `Channel birth failed.`

1. In a Talk composer, select **+**, then **New group**.
2. Optionally type a **Group name (optional)**, then add members from **Search Bots**.
3. Select **Create group**. The button counts members and needs at least 2.

A group Talk has no computer, routines, named skills or hiring of its own. Those stay on each Bot's own Talk.

## How do I pin, hide or duplicate a Bot?
_Matching UI messages:_ `Duplicate needs authenticated live Talk.`; `Duplicate needs a live Bot Talk.`; `Duplicate failed.`; `Order not saved. Try again.`

Open the **…** menu on a Bot row.

- **Pin** keeps it at the top. **Move up** / **Move down** (⌥↑ / ⌥↓) reorders the list.
- **Hide from sidebar** removes it from the list without deleting anything. Select **Undo** to bring it straight back. Later, select **N hidden** at the bottom of the sidebar, or press ⌘K and type its name: choosing it brings it back.
- **Duplicate** makes **{name} copy** and opens it.
- **Make Main Bot** makes it your Main Bot.
- **Edit Profile** opens its name, description, provider and model.

Pin, hide and order are saved to your account, so every browser and the Desktop app show the same list.

## What does deleting a Bot do, and how do I get it back?
_Matching UI messages:_ `TOP G is a protected orchestrator and cannot be deleted.`; `Orchestrators cannot be deleted.`; `Delete failed.`; `This Bot is your Main Bot. Choose a different Main Bot first.`; `This Bot leads a Team. Choose a new team chief first.`; `This Bot was deleted more than 30 days ago and can no longer be restored.`; `This Bot is not in your Trash. Reload Settings to see what is in it.`; `This Bot still leads an archived Team. Delete or hand over that Team first, then delete the Bot forever.`; `This Bot is your Main Bot. Choose another Main Bot first.`

Select **Delete** in a Bot's **…** menu, or next to a hidden Bot in **Settings › General**. It goes to **Trash** at once, and **Restore** appears.

- Its direct Talk is archived and its routines are paused. Group Talks and Computer files remain.
- **Restore** works for 30 days, from the notice or **Settings › General › Trash**. Trash shows who deleted each Bot and when it goes for good.
- After 30 days Jack deletes it forever: Talk, messages and routines.
- **Delete forever** removes one Bot now; **Empty trash** removes all. Both ask first and can't be undone.
- Your Main Bot can delete Bots for you. 3 or more wait for your confirmation card.
- A deleted Team member leaves its Team; a deleted chief hands it to the next member. Restore undoes it.
- To delete your Main Bot, choose a different Main Bot first.

Guardian Angel never deletes a Bot.

## Can a Bot create or delete other Bots?
_Matching UI messages:_ `Only your Main Bot can manage the fleet (a team chief manages its own Team). This Bot can't manage Bots. Fix: the owner turns on Manage Bots in this Bot's Settings (Capabilities → Manage Bots), or asks the Main Bot.`; `Only the business owner can change Manage Bots. Ask the owner to grant it in this Bot's Settings, then check again.`; `Only a person can confirm this. Sign in to Agent Jack as the owner and answer the card there. Nothing was deleted.`; `This card was already answered. Reload the Talk to see the result.`; `This delete request is not yours or no longer exists. Nothing was deleted. Reload the Talk.`; `A Bot cannot delete itself. Ask the owner, or another Bot with Manage Bots.`; `This Bot's Manage Bots permission does not include deleting Bots. Fix: the owner ticks Delete under Manage Bots in this Bot's Settings.`; `This Bot's Manage Bots permission does not include creating Bots. Fix: the owner ticks Create under Manage Bots in this Bot's Settings.`; `This Bot did not create that Bot, and its Manage Bots scope is 'Bots it created'. Fix: the owner widens the scope to 'All Bots' in this Bot's Settings.`; `The Bot that asked no longer has permission to delete these Bots. Nothing was deleted. Fix: turn Manage Bots back on in its Settings, then ask again.`

Yes, when you allow it. Open the Bot's **Settings › Capabilities › Manage Bots** and tick **Create Bots**, **Delete Bots**, or both. Then choose **Only Bots it created** or **All Bots in the business**. It's off by default, and only the business owner can change it. TOP G has it for all Bots.

- Deletes are the same soft delete: restore them from **Settings › General › Trash**, which names the Bot that deleted each one. A Bot with Manage Bots can also delete Bots in Trash forever; that always waits for your confirmation card.
- When a Bot asks to delete 3 or more Bots, nothing happens until you press **Delete them** on its card in Talk, signed in as the owner. **Keep them** cancels.
- No Bot can delete itself, TOP G or a protected Bot. Only you can.
- Every create, delete, restore and refusal is logged.
