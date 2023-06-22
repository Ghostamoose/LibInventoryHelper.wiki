Returns true if the player has enough room for the item with the given ID, otherwise false. Takes into account profession-specific bags, and existing item stacks when checking.

## Usage
```lua
local itemID = 17;
local hasRoom = LibInventoryHelper.HasRoomForItemByID(itemID);
```

#### Returns:
* `hasRoom`: boolean