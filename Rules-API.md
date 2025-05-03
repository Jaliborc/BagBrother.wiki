_Bagnon_ and _Bagnonium_ allow you to create custom rules for filtering items.

Rules are managed through a shared API in _BagBrother_, registering a rules in one addon is exactly the same as on the other. In the remainder of this page, please consider `BagBrother` to correspond to either _Bagnon_ and _Bagnonium_.

## Basic Usage
To register a rule, besides picking a title and an icon, all you need is to write a function:

```lua
BagBrother.Rules:Register {
  id = 'MyRule',
  title = 'My Rule',
  icon = 'SomeIcon.jpg',
  filter = function(frame, bag, slot, family, info)
     -- your logic goes here
  end
}
```

Whenever a rule is selected, its `filter` function is called once per item slot in that frame, to ask whether it should be shown or hidden. Here are a few examples of simple `filter` functions:

```lua
function(frame, bag, slot, family, info)
     return true -- shows all slots
end

function(frame, bag, slot, family, info)
     return false -- hides all slots
end

function(frame, bag, slot, family, info)
     return bag == 0 -- shows backpack only
end

function(frame, bag, slot, family, info)
     return slot == 1 -- shows the first slot of each bag
end
```

## Function Arguments
As described, the `filter` function is called, for each slot, with 5 arguments:

Argument | Type | Description
------------ | ------------- | -------------
_frame_ | _frame_ | _Panel being filtered. Only useful in advanced use cases._
bag | number | The [ID](https://warcraft.wiki.gg/wiki/BagID) of the bag being tested.
slot | number | Index of the slot inside the bag.
family  | number | [Type](https://warcraft.wiki.gg/wiki/ItemFamily) of the bag (0x80000 for reagent bags; -0x1 for account tabs).
info | table | [Information](https://warcraft.wiki.gg/wiki/API_C_Container.GetContainerItemInfo#Returns) about the item in the slot.

## Parameters
`Rules:Register` has three mandatory proprieties:

Required | Type | Description
------------ | ------------- | -------------
id | string (unique) | A unique identifier for your rule. It should never change.
title | string | Name of your rule which will appear in the UI.
icon | string/number | [AtlasID](https://warcraft.wiki.gg/wiki/AtlasID), [FileID](https://warcraft.wiki.gg/wiki/FileDataID) or file path to a [texture](https://warcraft.wiki.gg/wiki/API_TextureBase_SetTexture).

Notice that `filter` is not mandatory. This is because there are alternate proprieties for implementing the filtering function, which mimic user-made rules. Here is the full list of optional parameters:

Optional| Type | Description
------------ | ------------- | -------------
filter | function | The filtering function, described above. |
macro | string | Overwrites `filter` and implements a [macro filter](Macros). |
search | string | Overwrites `filter` and implements a search filter, using [LibItemSearch](https://github.com/Jaliborc/ItemSearch-1.3/wiki/Search-Syntax). |
static | boolean | If enabled, rule will not be recalculated whenever items change, only when bags do. Used to optimize performance. |
