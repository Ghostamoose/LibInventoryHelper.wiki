Checks if the given item is in the bag with the given index. If the item exists, also returns an [ItemLocation](https://wowpedia.fandom.com/wiki/ItemLocationMixin).

## Usage
```lua
local itemID = 17;
local bagIndex = Enum.BagIndex.Backpack;

local inBag, itemLoc = LibInventoryHelper.IsItemIDInBag(bagIndex, itemID);
```

#### Returns:
* `inBag`: boolean
* `itemLoc`: [ItemLocation](https://wowpedia.fandom.com/wiki/ItemLocationMixin) (only if the item exists in the user's bags)