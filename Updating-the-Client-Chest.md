Refer to [https://minecraft.wiki/w/Data_version](https://minecraft.wiki/w/Data_version) for context.

When updating into 1.20.5 & 1.20.6, a warning will be displayed due to bugs from Minecraft's data updating system. Proceeding may change some items unexpectedly.

# Updating from v2.0.1+
Ignore the left column and the Data Version field - all client chest pages saved after v2.0.1 include a `DataVersion` tag. You just need to click either `Update Page` or `Update All Pages`.

# Updating from v2.0.0- into v2.0.1+
Pages saved in v2.0.0 and earlier don't have a `DataVersion` tag. If you simply updated the mod, but didn't change the Minecraft version, click either `Import Page` or `Import All Pages`. If you have changed to a newer version of Minecraft, type in the data version of the version of Minecraft that the pages were saved in, and then click either `Update Page` or `Update All Pages`. You can also enter a Minecraft version instead of a Minecraft data version into the Data Version field and it will be automatically converted.

# Undoing an Import/Update
When ever a page is imported or updated, it is automatically backed up. *Any changes to the client chest after importing or updating will be reverted!*
1. Close the game
2. Go to `<game directory>/nbteditor/client_chest`
3. Delete the imported/updated page named `page#.nbt`, where # is 0-indexed
4. Rename the backed up page to `page#.nbt` - backed up pages look like this: `importing_page#_timestamp.nbt` or `updating_page#_timestamp.nbt`
5. Relaunch the game

# "Error while updating the client chest!"
If you're updating a page from before components (<= 1.20.4) into after components (1.20.5+), then this most likely indicates that some page(s) included malformed items. Since Minecraft's component system requires all items to be completely valid, anything from before components were added will fail if it is not completely valid already.

To fix this, you must somehow remove the offending item(s) before updating the client chest page(s). Refer to the logs/console for an error, which should indicate which item is the problem. You can also just move each item to a different page, so when updating, only the pages with invalid items will fail to update. Finally, you can also move the items into your inventory or container in a world, and then update that world. This will break the invalid items, but everything else should be updated properly. (Then move the items back into your client chest.)