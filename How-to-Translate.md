# Discord

If possible, I highly recommend joining the Discord: https://discord.gg/PzeYTbEZjn (I know some countries block it). There is a dedicated #translating channel for making announcements, discussing changes, and asking questions.

# Background Information

This mod uses several things to track code (and language) changes:
* [main](https://github.com/mega12345mega/NBT-Editor/tree/main) branch: Contains the releases (v1.12.0, v2.0.1, etc.) in a [line](https://github.com/mega12345mega/NBT-Editor/commits/main)
* [dev](https://github.com/mega12345mega/NBT-Editor/tree/dev) branch: Contains the day-to-day changes in a [line](https://github.com/mega12345mega/NBT-Editor/commits/dev), which eventually get copied into main when a release is made
* Tags: Point to specific releases [v1.12.0](https://github.com/mega12345mega/NBT-Editor/tree/v1.12.0), [v2.0.1](https://github.com/mega12345mega/NBT-Editor/tree/v2.0.1), etc.
* Commits: Represent a single version of the code. The "line" of changes in branches mentioned above is actually a list of commits. Tags point to a single commit. (This is slightly simplifying.) Commits have a "hash" that look like random sequences of characters: [36e98c7](https://github.com/mega12345mega/NBT-Editor/commit/36e98c775ece792977de58d9f174fe8b61e2fd74), along with a message explaining how it differs from the commit that came before it (note hashes are usually abbreviated to 7 characters, but are actually much longer)

Note how most pages have a box like this that shows what version of the code you're looking at and allows you to switch:
> <img width="114" height="34" alt="image" src="https://github.com/user-attachments/assets/894be722-effa-45cd-a395-ca8b6f3deab3" />

The language files are stored in `src/main/resources/assets/nbteditor/lang`. When looking at this folder on [main](https://github.com/mega12345mega/NBT-Editor/tree/main/src/main/resources/assets/nbteditor/lang), you will see the last *released* version of the language files. When looking at this folder on [dev](https://github.com/mega12345mega/NBT-Editor/tree/dev/src/main/resources/assets/nbteditor/lang), you will see the latest version of the language files.

The English language file is what should be referred to when translating. It is called `en_us.json` ("English in the United States"). Refer to the Minecraft Wiki page on [Languages](https://minecraft.wiki/w/Language) to see the name for every language Minecraft supports (files are named using the `Locale code > JE` column).

Language files use the JSON format, which looks like this:
```json
{
    "key": "value",
    "another.key": "another value",
    "a_key_with_a_new_line": "Line 1\nLine2"
}
```

For languages, the `"key"` on the left is used by the code to query the language-specific text that appears on the right as the `"value"`. Everything must be in quotes as shown above. `\n` is used to create new lines (not all places where the text is shown in-game supports new lines; make sure to test it).

# Adding a New Language

1. Download the latest version of the English language file (from the `dev` branch)
2. Rename it to match the language you are adding
3. Translate all of the values into the new language (see guidelines below)
4. Test it (see below)
5. Submit it (see below)

# Updating a Language

The first few steps here are very confusing (especially if you are not familiar with Git or GitHub), so feel free to ask for help in the Discord linked above. It is extremely common for people to ask about this part, even experienced translators.

First you need to determine the last time the language was updated. When going to the language file, you will see something like this:
> <img width="617" height="102" alt="image" src="https://github.com/user-attachments/assets/945aed9a-94a1-4292-bec0-050fea212638" />

When clicking on the circled text shown above, it will send you to the commit that last modified the file. If that commit updated that language (it says either `<username> updated <your language>` or `<username> added <your language>`), then you have found the commit you're looking for and can skip to the numbered list below. However, it may have instead been a different language file getting updated with that translator getting added to the credits, or some other adjustment I made to all of the files simultaneously. In that case, you need to continue looking for the commit:

Click on the parent commit to get past the problematic commit:
> <img width="250" height="33" alt="image" src="https://github.com/user-attachments/assets/952fb45d-32f2-4805-9964-41c76525aa3d" />

Click `Browse files` to see that version of the code:
> <img width="128" height="36" alt="image" src="https://github.com/user-attachments/assets/186d6db7-0242-4a5d-992b-ec72345a4aae" />

Now when navigating to the language file, it will show the second latest commit that modified that file. Repeat if necessary.

1. You should now have a commit hash:
> <img width="470" height="222" alt="image" src="https://github.com/user-attachments/assets/2455e843-9a74-4c7e-95a0-9f2a341a8a96" />
2. Go to this URL to see what changes have been made to `en_us.json` since: `https://github.com/mega12345mega/NBT-Editor/compare/<COMMIT HASH>..dev` (something like https://github.com/mega12345mega/NBT-Editor/compare/7f46064..dev, but with your commit hash instead) (notice this is comparing the commit hash to `dev`, so you can see the latest changes rather than the last released changes to `en_us.json`)
3. Find `en_us.json` by using `Ctrl + F` or clicking on the `* changed files` link to see the list of files that you can then jump from
4. Download the latest version of your language file from `dev` (in a different tab)
5. Make all of the changes that have been made to `en_us.json` to your language file (keep in mind some changes may have already been made if they were formatting changes for example) (see guidelines below)
6. Test it (see below)
7. Submit it (see below)

If desired, you can compare any code version to any other code version to see what was changed when. Examples:
* Compares main (the latest release) to dev: https://github.com/mega12345mega/NBT-Editor/compare/main..dev
* Compares v2.0.1 to v2.0.2: https://github.com/mega12345mega/NBT-Editor/compare/v2.0.1..v2.0.2

# Guidelines

* I have a language file formatting tool that standardizes the formatting of the JSON, so don't worry about making it perfect. However, it doesn't handle everything:
  * It will change all indention to tabs
  * It will add and remove blank lines to form the sections
  * It will NOT reorder lines, will break if the wrong number of key-value pairs is provided, and doesn't check if the keys match, so please keep the order the same and make sure you are catching all of the added and removed keys (note that sometimes keys are renamed along with the value changing)
  * I do check that everything looks reasonable and usually catch errors, but I'm not perfect obviously
* If this is your first time adding/updating a language, please add yourself to the credits (it's near the bottom of the file), especially if you have a preferred username
* If you are not sure what something is referring to, please ask in the Discord #translating channel. I can provide instructions on how to find that text in-game
* Keep in mind the special characters:

## Special Characters

* `\n` creates a new line (do not create a new line yourself by hitting enter)
* `\"` creates a double quote without breaking the JSON
* `§` is used to modify the color and format of the text that follows (see [Formatting codes](https://minecraft.wiki/w/Formatting_codes) on the Minecraft Wiki)
* `[LINK]` causes the following link to be formatted as a link in-game. These lines shouldn't be modified
* `[FORMAT]` causes the following text to be formatted using the custom text format (see `/get help textformat`). Only the parts that appear in-game should be translated; stuff like `[run_command]{/some command}` shouldn't be modified, but the following `(click me!)` should
  * A few entries use this format without specifically declaring it with `[FORMAT]` (for example `nbteditor.get.lost_item.history_hint`)

# Testing Your Translation

The standard way to test a translation is to add it using a [Resource pack](https://minecraft.wiki/w/Resource_pack) (the Minecraft Wiki has a [tutorial](https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack)). Use the resource pack to introduce the file `assets/nbteditor/lang/<your file.json>`, and then enable the resource pack in-game.

Alternatively you can use a tool like [7-Zip](https://www.7-zip.org) to edit the `.jar` file for NBT Editor directly, where you can insert the file into `assets/nbteditor/lang/<your file.json>`.

Once you have launched Minecraft with NBT Editor running (likely you will need to use the latest dev build; see my [tutorial](https://github.com/mega12345mega/NBT-Editor/wiki/How-to-Download-Dev-Builds) on how to get them), you can activate the language in Minecraft's settings.

# Submitting Your Translation

Most people submit languages by uploading the file to Discord. Alternatively, you can create a pull request on GitHub if you are experienced with Git. If you choose to make a pull request, please click the button that allows me to edit it so I can run my formatter tool and update the credits if required. In the past I have simply manually downloaded the file from the pull request so I can commit it normally, but if I can edit the pull request I am planning to start merging them directly. (That is why all of the pull requests are labeled as "closed" rather than "merged"; they were actually merged, but not in a way GitHub recognizes.)
