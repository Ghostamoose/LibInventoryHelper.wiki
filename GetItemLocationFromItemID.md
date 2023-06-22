Attempts to retrieve an [ItemLocation](https://wowpedia.fandom.com/wiki/ItemLocationMixin) from a given `itemID`. Requires the item to be in the player's inventory. Basically just a wrapper around [[IsItemIDInInventory]].

## Usage
```lua
local itemID = 17;
local itemLoc = LibInventoryHelper.GetItemLocationFromItemID(itemID);
```

#### Returns:
* `itemLoc`: [ItemLocation](https://wowpedia.fandom.com/wiki/ItemLocationMixin)