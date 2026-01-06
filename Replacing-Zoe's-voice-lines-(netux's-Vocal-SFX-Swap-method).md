## Pre-requisites

- Subscribe to [netux's Vocal SFX Swap](https://steamcommunity.com/sharedfiles/filedetails/?id=3604055112&searchtext=) on the Steam Workshop.
- [Create a workshop item](https://github.com/HasteModding/HasteModding/wiki/Create-and-Setup-a-Workshop-Item-for-Your-Mod#creating-a-workshop-item).
- Create a folder and [set it as the local override](https://github.com/HasteModding/HasteModding/wiki/Create-and-Setup-a-Workshop-Item-for-Your-Mod#testing-locally-adding-local-override-files-to-your-workshop-item) for your workshop item. This folder will be referred to as your mod folder throughout this guide.
- Collect all sound files you'd like to include in your vocal SFX swap mod.

## Generate an empty `.hastevocalsfx.json` config file

The mod goes through each loaded mod, and finds and loads any files ending with `.hastevocalsfx.json`.

> [!NOTE]
> This is a JSON file. You may want to familiarize yourself with it before continuing: <https://www.geeksforgeeks.org/javascript/json-introduction>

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

    | ❗ Note how that is "hastevocalsfx" - "vocal" is singular |
    |-----------------------------------------------------------|

    - For Vocal SFX Swap mods intended to work for a specific skin, you can find the skin index by running the command `VocalSfxSwapMod.PrintCurrentSkinIndex` on the in-game F1 menu → Console tab and look at the number that is printed right below.

        ![In-game F1 Menu on the Console tab, with the output of running VocalSfxSwapMod.PrintCurrentSkinIndex while using a Sonic skin](https://github.com/user-attachments/assets/e957ba9a-66fa-47b9-b89c-8ec0cc998df8)

    - For Vocal SFX Swap mods intended to work with any skin (a 'global' swap), simply put `default` where the skin index would be in the config's file name.

    In the end, the file should be named something like `My Vocal Swap.280.hastevocalsfx.json` or `My Vocal Swap.default.hastevocalsfx.json` depending on what you don't want to do.

7. Open the file in your favorite text editor.

    | ℹ️ While Window's Notepad should work, I'd recommend something like Notepad++ for the syntax highlight! |
    |---------------------------------------------------------------------------------------------------------|

    ![Notepad++ with the file My Vocal Swap.default.hastevocalsfx.json open. No edits have been made to this file yet.](https://github.com/user-attachments/assets/4e5e108b-78b7-44d6-b4b0-4c037e28b268)

    Here, you can start assigning new voice lines to each of the vocal sound effects.

## Supported audio formats

netux's Vocal SFX Swap only detects and supports `.wav`, `.ogg`, and `.mp3` files. And even then, some of those audio files may not even work with the mod because of lack of support by Unity itself.

If that happens, try importing and re-exporting your audio files in a tool like Audacity or ffmpeg and see if they work.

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
                                 //
                                 // Leaving this array empty will make Zoe silent when this sound effect should trigger.
                                 // Removing this field will make the mod fallback to Zoe's original voice lines.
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

## Some of my sounds aren't playing! What's going on?

There are several ways things can go wrong. netux's Vocal SFX Swap writes a bunch of logs to the game's log file about what it is doing, so the first thing you should do is look there.

### Locating the game's log file

On Windows, this should be under `C:\Users\%username%\AppData\LocalLow\Landfall\Haste`. The file will be named `Player.log`, and it can be opened in your favorite text editor.

> [!NOTE]
> If you're on Windows, you should be able to copy paste the path directly into path bar of File Explorer and it should take you where the logs are!

For other platforms, refer to Unity's documentation: <https://docs.unity3d.com/Manual/log-files.html>.
Scroll down to the "Player-related log locations", and copy the path for your specific OS.

Also make sure to replace "CompanyName" with "Landfall" and "ProductName" with "Haste".

### What the Player.log tells us

In your text editor of choice, search for mentions of "`[VocalSfxSwapMod]`". Here you will encounter different things:

#### "Could not parse Vocal SFX configuration C:\Path\To\Your\hastevocalsfx.json: ..."

Your hastevocalsfx probably has a syntax error!

If you know what that means, then you probably know how to read the rest of the error and fix it. If not, then I'd suggest pasting the contents of your config file in some tool like https://jsonlint.com/ or asking an LLM where the syntax error is and how to fix it.

Remember that JSON is a very strict language. Even a single missing or misplaced comma could make the entire file unparseable by the mod.

#### "Loaded default vocal sfx config file" or "Loaded vocal sfx config file for skin ..."

This means your configuration file was found! Hurray!

On the other hand, if you don't see this, then you know netux's Vocal SFX Swap hasn't found your config file.
If that's the case, make sure you have:

1. If you haven't published your mod yet, make sure you have actually [configured your mod folder as a local override for the workshop item](https://github.com/HasteModding/HasteModding/wiki/Create-and-Setup-a-Workshop-Item-for-Your-Mod#testing-locally-adding-local-override-files-to-your-workshop-item) you created for your mod.

2. Make sure your .hastevocalsfx.json file is at the root of your mod folder. netux's Vocal SFX Swap won't try to find .hastevocalsfx.json files in sub folders.

3. Make sure you named the file correctly. The "(skin index)" part should either be a whole number, or the word "default", without quotes, in all lower case. The file extension should also be ".hastevocalsfx.json", with just one "s", and all lower case too.

#### "Loading new AudioClip (path)", "Error loading AudioClip (path)", and "Successfully loaded AudioClip (path)"

This only triggers when the mod is swap vocal banks for the first time.

`AudioClip`s are an Unity object that represents a sound, and this is netux's Vocal SFX Swap trying to create this object from the paths you provided in the config file.

If you only see the "Loading new AudioClip" line but not the "Successfully loaded AudioClip" line, then check the logs that came after "Loading new AudioClip" line to see what went wrong.

Sometimes you may see both lines, but with some error in-between (probably from FMOD[^1]). This is a bit annoying to fix, since it means the audio.

[1]: FMOD errors usually means either the audio file format isn't supported, or it is supported but Unity/FMOD doesn't like it for some reason. To solve this, try (re-)converting the audio file to a supported file type.

#### "Excluding sound file (path) due to it being an unsupported file type"

Pretty self explanatory. This really just means you the path doesn't end in any of the supported file extensions: `.wav`, `.ogg`, or `.mp3`.

If you have a sound file in another format, try converting it to WAV, OGG ORBIS, or MP3.

#### "Excluding sound file (path) (...). All paths should be relative to the mod folder!"

One of the paths in your config file isn't relative, or somehow escapes the confines of your mod's folder.

netux's Vocal SFX Swap resolves sound file paths starting from your mod's folder, and prevents any attempt at trying to read files outside of that folder.

Make sure that all paths are relative (i.e. no leading slashes, no starting with `C:`, etc.). This includes all of the `basePath` fields in your config file, as well as each entry under `clips`.

#### None of this make sense to me

If you have more questions, feel free to ask @netux on the [#haste-mod-user-chat](https://discord.gg/hastebrokenworlds) channel, in the official Haste Discord server.
