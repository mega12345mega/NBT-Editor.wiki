Refer to [https://minecraft.wiki/w/Data_version](https://minecraft.wiki/w/Data_version) for context.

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