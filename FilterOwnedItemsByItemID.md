Given a list of `itemID`s, filters the list and returns a table containing the IDs and [ItemLocations](https://wowpedia.fandom.com/wiki/ItemLocationMixin) of items in the initial list that are present in the player's inventory. Essentially just the built-in [ItemUtil.FilterOwnedItems](https://github.com/Gethe/wow-ui-source/blob/e8693cc8bc1f4ca2391216badfcf63290328aefd/Interface/FrameXML/ItemUtil.lua#L252), but is significantly faster.

## Usage
```lua
local itemIDs = {17, 18, 35557, 209182, 35556};
local ownedItems = LibInventoryHelper.FilterOwnedItemsByItemID(itemIDs);

for _, item in ipairs(ownedItems) do
    print(item.id)
    DevTools_Dump(item.location)
end
```

#### Returns:
* `ownedItems`: A table keyed by the item's ID pointing to the item's [ItemLocation](https://wowpedia.fandom.com/wiki/ItemLocationMixin).
```lua
ownedItems = {
    [17] = ItemLocation,
}
```

(yes I know keying by the ItemID is incredibly cursed)