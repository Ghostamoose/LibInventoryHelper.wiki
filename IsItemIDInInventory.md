Checks if the given item is in player's inventory. Searches all equipped bags. If the item exists, also returns an [ItemLocation](https://wowpedia.fandom.com/wiki/ItemLocationMixin).

## Usage
```lua
local itemID = 17;
local inBag, itemLoc = LibInventoryHelper.IsItemIDInInventory(itemID);
```

#### Returns:
* `inBag`: boolean
* `itemLoc`: [ItemLocation](https://wowpedia.fandom.com/wiki/ItemLocationMixin) (only if the item exists in the user's bags)