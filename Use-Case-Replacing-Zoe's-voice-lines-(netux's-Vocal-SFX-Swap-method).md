## Pre-requisites

- Subscribe to [netux's Vocal SFX Swap](https://steamcommunity.com/sharedfiles/filedetails/?id=3604055112&searchtext=) on the Steam Workshop.
- [Create a workshop item](https://github.com/HasteModding/HasteModding/wiki/Create-and-Setup-a-Workshop-Item-for-Your-Mod#creating-a-workshop-item).
- Create a folder and [set it as the local override](https://github.com/HasteModding/HasteModding/wiki/Create-and-Setup-a-Workshop-Item-for-Your-Mod#testing-locally-adding-local-override-files-to-your-workshop-item) for your workshop item. This folder will be referred to as your mod folder throughout this guide.
- Collect all sound files you'd like to include in your vocal SFX swap mod.

## Generate an empty `.hastevocalsfx.json` config file

The mod goes through each loaded mod, and finds and loads any files ending with `.hastevocalsfx.json`.

> [!NOTE]
> This is a JSON file. You may want to familiarize yourself with it before continuing: https://www.geeksforgeeks.org/javascript/json-introduction/

1. Inside the game, press F1 to open the F1 menu.

2. In the Console tab, click on the rectangle with the `>` next to it

3. Type down the command `VocalSfxSwapMod.WriteExampleConfig` and hit enter to run it.

    This will write an example config file to the game's root directory.

    ![Snippet of the in-game F1 menu Console tab, with the command already run](https://github.com/user-attachments/assets/acc478a3-c986-4ff4-ad38-5c5301791449)

4. Navigate to the game's root directory and locate this example file.

    You can either find this through Steam by going to your Library → right click on Haste → Properties → Installed Files → "Browse...", or you can just use the path printed after you ran the command.

    ![Windows' native folder picker, on Haste's root folder, with the file "Example.00000.hastevocalsfx.json" selected](https://github.com/user-attachments/assets/44ac27ad-c6e0-45ae-a4a6-9107b19ca845)

5. Copy this file into the mod folder.

6. Rename this file. The format should be something like `(any name you want).(skin index or 'default').hastevocalsfx.json`.

    | ❗ Note that's "hastevocalsfx" - "vocal" is singular |
    |-------------------------------------------------------|

    * For Vocal SFX Swap mods intended to work for a specific skin, you can find the skin index by going to the in-game F1 menu → Facts → `equipped_skin_body` and look at the number on the right.

        ![In-game F1 Menu on the Facts tab, with the equipped_skin_body fact highlighted](https://github.com/user-attachments/assets/c9dba406-4ea4-4e60-85b5-0fa66c381311)

        | ❗ Remove the decimal digit for this value. i.e. if equipped_skin_body is `280.0`, write `280` as the skin index in the config's file name |
        |---------------------------------------------------------------------------------------------------------------------------------------------|

    * For Vocal SFX Swap mods intented to work with any skin, simply put `default` where the skin index would be in the config's file name.

    In the end, the file should be named something like `My Vocal Swap.280.hastevocalsfx.json` or `My Vocal Swap.default.hastevocalsfx.json` depending on what you don't want to do.

7. Open the file in your favorite text editor.

    | ℹ️ While Window's Notepad should work, I'd recommend something like Notepad++ for the syntax highlight! |
    |---------------------------------------------------------------------------------------------------------|


    ![Notepad++ with the file My Vocal Swap.default.hastevocalsfx.json open. No edits have been made to this file yet.](https://github.com/user-attachments/assets/4e5e108b-78b7-44d6-b4b0-4c037e28b268)

    Here, you can start assigning new voice lines to each of the vocal sound effects.

## `.hastevocalsfx.json` structure

```jsonc
{
  "basePath": "./vocal sfx/",    // The path to where all your sound files are, relative to the mod directory.
                                 // This is useful if your mod provides Vocal SFX Swaps for multiple skins, where you can have a sub folder for each skin.

  "swaps": {                     // Each key here is its own vocal sound effect.
                                 // The example .hastevocalsfx.json already exports an entry for each vocal sound effect in the game.
    "(sfx name)": {

      // "basePath": ...,        // Same as the basePath at the top, but specific for audio clips for this vocal sound effect. Can be omitted if all sound files are under the same folder.

      "clips": [                 // A list of paths to file for this vocal sound effect.
                                 // The game will pull randomly from this list every time it tries to play the vocal sound effect.
        "yahoo.wav",
        "wooo.wav",
      ],

      "settings": {              // Settings specific to this vocal sound effect. These are passed straight to the game.
                                 // In the example .hastevocalsfx.json, these will be populated with the default values used for Zoe's voice bank.
                                 // You can also remove them if you wish, or remove this whole `settings` section. The mod will use Zoe's default settings in that case.

        "volume": 0.5,           // Base volume, with 1.0 meaning 100%. Note that most sounds are usually configured to play at lower volumes than 100%.
                                 // Lower this value if you feel like your sound effect is too loud.
        "volumeVariation": 0.2,  // Random deviation from the base volume. 0.2 is a common value which means "random between 80% of specified volume and 100% of specified volume"

        "pitch": 1.0,            // Base pitch shift, with 1.0 meaning no pitch shifting.
        "pitchVariation": 0.0,   // Random deviation from the base pitch shift. Similar to `volumeVariation`.

        "spatialBlend": 0.0,     // Spatial blend value passed straight to the underlying Unity AudioSource. A value of 0.0 disabled this completely.
                                 // The game doesn't actually make use this for vocal sound effects, but you can use if you'd like.

        "dopplerLevel": 0.0,     // Doppler level value passed straight to the underlying Unity AudioSource. A value of 0.0 disabled this completely.
                                 // The game doesn't actually make use this for vocal sound effects, but you can use if you'd like.

        "range": 150.0,          // Distance in Unity units from which the sound effect will be heard, from its source (Zoe). All vocal sound effects have a value of 150 units for this.
                                 // It probably doesn't make sense to change this value. But it is here if you'd like to change it.

        "cooldownSeconds": 1.0,  // Timeout until this vocal sound effect can play again, in seconds. The game tends to use either 1 second or 50 milliseconds (essentially no timeout).
                                 // It probably doesn't make sense to change this value. But it is here if you'd like to change it.

        "highPriority": false,   // Denotes whether a sound effect is importart or not (values: true or false respectively).
                                 // A high priority sound won't be stopped if too many sound effects are playing at the same time.
                                 // It probably doesn't make sense to change this value. But it is here if you'd like to change it.
      }
    },

    // ... other sfx ...
  }
}
```
