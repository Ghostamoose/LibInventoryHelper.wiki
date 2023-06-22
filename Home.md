Welcome to the LibInventoryHelper wiki! LibInventoryHelper provides a few useful functions for (passively) interacting with the inventory.

First, grab the library with LibStub.
```lua
local LibInventoryHelper = LibStub:GetLibrary("LibInventoryHelper");
```

After that, you can explore the available functions below.

## Functions

* [[IsItemIDInBag]]
* [[IsItemIDInInventory]]
* [[GetItemLocationFromItemID]]
* [[FilterOwnedItemsByItemID]] (this is really slow but im working on it)
* [[GetBagAndSlotFromItemGUID]]
* [[GetBagAndSlotFromItemID]]
* [[HasRoomForItemByID]]
* [[HasRoomForItemByGUID]]