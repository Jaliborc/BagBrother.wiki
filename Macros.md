If you want to get the maximum control out of the tabs in Bagnon or Bagnonium, creating macro filters is the way to do it. We recommend you start by checking the code of the filters that come pre-installed with the addon. You can do this **in-game** to see real examples in action.

## 🧠 What Is a Macro Filter?
A **macro filter** is a short piece of code written in [Lua](https://www.lua.org/). It is run **once for each item slot** in your bags. The macro decides whether to **show** or **hide** each slot.  
All your macro has to do is `return` a true or false statement:

- `true` - show this slot
- `false` - hide this slot

Here’s the simplest possible macro:

```lua
return true
```

This tells the addon to show every item slot — no filtering at all.  
Let’s make it more interesting.

## 🧪 Basic Filtering

Suppose you only want to show the **first slot of every bag**. You can do that with this:

```lua
return slot == 1
```

This will be a true statement only for the first slot of each bag. Everything else will be hidden.  
All filters follow this same idea: you write a **condition** that tells the game whether to show an item slot.

## 💡 Simple Examples
Here are a few more examples to get you started:

Macro | Code | Explanation
------------ | ------------- | -------------
Backpack Only | `return bag == 0` | Only slots in the backpack have a [bag ID](https://warcraft.wiki.gg/wiki/BagID) of `0`.
1st Warband Tab | `return bag == 12` | Warband tab IDs start at `12`.
2nd Warband Tab | `return bag == 13` | Warband tab IDs start at `12`.
Tackleboxes Only | `return family == 0x8000` | Only slots from a tackle-box have a [bag type](https://warcraft.wiki.gg/wiki/ItemFamily) of `0x8000`.
Only Single Items | `return info.stackCount == 1` | `info` has a lot of information about the item in the slot, such as its stack size.
Only Sellable | `return not info.hasNoValue` | By checking that an item has a vendor value, we know it can be sold there. |

You can copy and paste these codes ingame to try them out.

## 📦 What Information Can I Use?
Each time your macro runs, it receives information about one specific item slot to make a decision on. You can use the following **built-in variables** in your macro:

Variable| Type | Description
------------ | ------------- | -------------
`frame` | _frame_ | _Panel being filtered. Only useful in advanced use cases._
`bag` | number | The [Bag ID](https://warcraft.wiki.gg/wiki/BagID) — identifies which bag the slot is in.
`slot` | number | The slot position **inside** the bag (starts at 1).
`family`  | number | The [bag type](https://warcraft.wiki.gg/wiki/ItemFamily) (e.g. `0x80000` for reagent bags; `-0x1` for account tabs).
`info` | table | Details about the item in this slot (see below).

The `info` table contains useful details about the item, including:
- `info.stackCount` — How many of the item are stacked in the slot
- `info.isBound` — Whether the item is soulbound
- `info.quality` — The item's rarity
- `info.itemID` — The ID of the item

You can learn more about this data here: [API_C_Container.GetContainerItemInfo](https://warcraft.wiki.gg/wiki/API_C_Container.GetContainerItemInfo)

## 🔍 Want to Go Further?
If you're feeling confident, you can also use any of the regular WoW functions in your macro, such as:
- [C_Item](https://warcraft.wiki.gg/wiki/Category:API_namespaces/C_Item)
- [C_Container](https://warcraft.wiki.gg/wiki/Category:API_namespaces/C_Container)

These let you get even more advanced information about the item, such as if it's soulbound, what its name is, and so on.  
But don’t worry about those if it is too much for you. You can do a lot with just the simple values shown above!