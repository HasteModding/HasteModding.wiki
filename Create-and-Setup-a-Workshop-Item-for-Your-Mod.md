Adding a mod to the workshop is required to be able to load the mod in-game, even during development.

## Creating a Workshop Item

1. Go to the [Steam Workshop for Haste](https://steamcommunity.com/app/1796470/workshop/) and subscribe to a mod (any mod will do).

    | ❗ You need to be subscribed to a mod to be able to open a menu we will in a bit. |
    |------------------------------------------------------------------------------------|

    We recommend [HelloWorld](https://steamcommunity.com/sharedfiles/filedetails/?id=3381644300) which is just a simple dummy mod, or [Cinematic Unity Explorer (Windows only)](https://steamcommunity.com/sharedfiles/filedetails/?id=3408761872) / [LCUE (for Linux)](https://steamcommunity.com/sharedfiles/filedetails/?id=3461883157) which you may also find helpful when modding.

2. Open the game (close it if already open), and press F1 to open the F1 menu.

3. Go to "Steam Workshop Uploader" tab.

4. Ensure you have "Mod to update" set to "New workshop item". It should be by default if this is your first mod.

    | ℹ️ Don't worry! The new Workshop Item will be private by default. You can set it to public later on. |
    |--------------------------------------------------------------------------------------------------------|

5. Uncheck everything except Set Title, and set a name for the mod, then hit upload.

    ![Steam Workshop Uploaded popup with everything already filled as described](https://github.com/user-attachments/assets/4046ca42-2ca9-4227-a15b-8ec5d86e2943)

6. After the item is created, the game will open Steam's browser on the page of the newly created workshop item. Here, subscribe to the item.

    ![Steam browser on the example workshop item we just created. The item has already been subscribed to.](https://github.com/user-attachments/assets/428994d5-ba10-4cb6-9743-70bc01e1b31f)

## Testing locally: adding local override files to your Workshop Item

You should already have a new workshop item from the previous section. Now you can add whatever files you want locally.

> [!NOTE]
> You are making a DLL mod and don't have any DLLs to upload yet? Check out [our Template repository](https://github.com/HasteModding/Template/blob/main/README.md) to get started!

1. Inside the game, press F1 to open open the F1 menu.

2. Go to the "Steam Workshop tab". You should see an item for the workshop item you just made marked with a red line beside it.

    While this red line usually indicates that there is a problem, in this case the problem is the mod doesn't provide any files.

    We will be fixing that later. But for now we will simply set some local overrides so the game has _something_ to load.

3. Click on it, then on "Local override dir" click on "Browse...".

    ![F1 Menu, Steam Workshop page, with the example mod selected and the mouse cursor hovering over the "Browse..." button next to "Local override dir"](https://github.com/user-attachments/assets/8029298b-8f2e-41fc-8e32-1603a7e980f1)

4. A file picker should popup. On the file picker, navigate to the folder where the files for your mod are, and click on "Select folder".

    ![Windows' native folder picker, with the folder MyExampleMod/bin/Debug/netstandard2.1 selected and the cursor hovering over the Select Folder button](https://github.com/user-attachments/assets/fb4878dd-9212-4488-ad3f-d46a010ed336)

    | :bulb: For DLL mods, the files for your mod are probably under `(base project folder)/bin/(Debug or Release)/netstandard2.1` |
    |------------------------------------------------------------------------------------------------------------------------------|

5. Restart the game to reload the mod.

## Releasing your mod: uploading your mod files to the Workshop

Once you have successfully tested that your mod works without issues using a local override, you should be ready to officially upload your mod to the Steam Workshop.

1. Inside the game, press F1 to open the F1 menu.

2. Go to "Steam Workshop Uploader" tab.

3. From the dropdown, find and select the entry with your workshop item's name.

4. Uncheck everything except Set Content, click on "Browse...", and select the folder with your mod's contents.

    ![Steam Workshop Uploaded popup with everything already filled as described](https://github.com/user-attachments/assets/8855f6a9-00cc-46cb-a103-d17cfd8d964e)

    | :bulb: For DLL mods, the files for your mod are probably under `(base project folder)/bin/(Debug or Release)/netstandard2.1` |
    |------------------------------------------------------------------------------------------------------------------------------|

5. Press "Upload". The game will open Steam's browser on the page of the workshop item.

6. From here, if you are ready to finally make your workshop item public in Haste's Workshop page, scroll down until you see a "Change Visibility" option on the sidebar. Click on it to set workshop item to Public.

    ![Steam browser on the workshop item whose files were uploaded. The cursor is hovering over the "Public" option of the "Change Visibility".](https://github.com/user-attachments/assets/b68ffc4c-d30c-4bfc-99d1-35d2d1666f15)

    | ❗ The item won't go public right away as Steam does some validation checks on what you've uploaded. Be patient! |
    |-------------------------------------------------------------------------------------------------------------------|