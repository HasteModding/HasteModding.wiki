Adding a mod to the workshop is required to be able to load the mod in-game, even during development.

> [!NOTE]
> Don't have your mod to load into the game yet? Check out [our Template repository](https://github.com/HasteModding/Template/blob/main/README.md) to get started!

1. Go to the [Steam Workshop for Haste](https://steamcommunity.com/app/1796470/workshop/) and subscribe to a mod (any mod will do).

    | :exclamation: You need to be subscribed to a mod to be able to open the F1 menu |
    |---------------------------------------------------------------------------------|

    We recommend [HelloWorld](https://steamcommunity.com/sharedfiles/filedetails/?id=3381644300) which is just a simple dummy mod, or [Cinematic Unity Explorer (Windows only)](https://steamcommunity.com/sharedfiles/filedetails/?id=3408761872) / [LCUE (for Linux)](https://steamcommunity.com/sharedfiles/filedetails/?id=3461883157) which you may also find helpful when modding.

2. Open the game (close it if already open), and press F1 to open the F1 menu.

3. Go to "Steam Workshop Uploader" tab.

4. Ensure you have "Mod to update" set to "New workshop item". It should be by default if this is your first mod.

5. Uncheck everything except Set Title, and set a name for the mod, then hit upload

    ![Steam Workshop Uploaded popup with everything already filled as described](https://github.com/user-attachments/assets/4046ca42-2ca9-4227-a15b-8ec5d86e2943)

6. After the item is created, the game will open Steam's browser on the page of the newly created workshop item. Here, subscribe to the item

    ![Steam browser on the example workshop item we just created. The item has already been subscribed to.](https://github.com/user-attachments/assets/428994d5-ba10-4cb6-9743-70bc01e1b31f)

7. Close the Steam overlay.

8. Still in the F1 menu, go to the "Steam Workshop tab". You should see an item for the workshop item you just made marked with a red line beside it.

9. Click on it, then on "Local override dir" click on "Browse...".

    ![F1 Menu, Steam Workshop page, with the example mod selected and the mouse cursor hovering over the "Browse..." button next to "Local override dir"](https://github.com/user-attachments/assets/8029298b-8f2e-41fc-8e32-1603a7e980f1)
10. A file picker should popup. On the file picker, navigate to the folder where the built DLL(s) for your mod are, and click on "Select folder"

    ![Windows' native folder picker, with the folder MyExampleMod/bin/Debug/netstandard2.1 selected and the cursor hovering over the Select Folder button](https://github.com/user-attachments/assets/fb4878dd-9212-4488-ad3f-d46a010ed336)

    | :bulb: Your DLLs are probably under `(base project folder)/bin/(Debug or Release)/netstandard2.1` |
    |---------------------------------------------------------------------------------------------------|

11. Restart the game to load your DLL(s).