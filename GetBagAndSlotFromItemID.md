Returns the `bagID` and `slotIndex` from an `itemID`, or nil if the item is not in the player's inventory. Returns on the *first* occurrence of the item.

## Usage
```lua
local itemID = 17;
local bagID, slotIndex = LibInventoryHelper.GetBagAndSlotFromItemID(itemID);
```

#### Returns:
* `bagID`: The index of the bag containing the item.
* `slotIndex`: The item index within the bag.