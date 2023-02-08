The `ItemReference` class points to an item located in the client chest, your inventory, or a container pointed to by another `ItemReference`. This allows for recursively reading and writing any item in almost any situation.

## Getting the item
Use `#getItem()` to get the `ItemStack`. This item may or may not be a copy. If you plan on making changes to it without saving immediately, make sure to `#copy()` it, to prevent unexpected and possibly unpredictable behavior.

## Setting the item
Use `#saveItem(ItemStack, Runnable)` to set the item. The `Runnable` callback is called once the item has completed saving. Saving directly to the inventory should be almost instant, while saving to a page with lots of data may take upwards of several seconds.