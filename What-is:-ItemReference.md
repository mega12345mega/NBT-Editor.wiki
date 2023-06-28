The `ItemReference` interface points to an item located in the client chest (`ClientChestItemReference`), your inventory (`InventoryItemReference`, `ArmorItemReference`, `HandItemReference`), or a container pointed to by another `ItemReference` (`ContainerItemReference`). This allows for recursively reading and writing any item in almost any situation.

## Getting the item
Use `#getItem()` to get the `ItemStack`. This item may or may not be a copy. If you plan on making changes to it without saving immediately, make sure to `#copy()` it, to prevent unexpected and possibly unpredictable behavior.

## Setting the item
Use `#saveItem(ItemStack, Runnable)` to set the item. The `Runnable` callback is called once the item has completed saving. Saving directly to the inventory should be almost instant, while saving to a page with lots of data may take upwards of several seconds. You can also use `#saveItem(ItemStack)` without a callback.

## Easily creating `HandItemReference`
`ItemReference` has several static helper methods, including `getHeldItem()` which selects the offhand if the mainhand is empty, `getHeldAir()` to get an empty hand slot, and more.

## Custom references
By implementing the `ItemReference` interface yourself, you can create your own item reference type for any additional situations - maybe you have a backpack mod and want to support editing items directly. You can pass item references into the editor screens, for example: `new NBTEditorScreen(ItemReference)`.