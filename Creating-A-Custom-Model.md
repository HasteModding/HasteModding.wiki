# Requirements
* Some sort of 3d model editor ([Blender](https://store.steampowered.com/app/365670/Blender/) is free)
* [Visual Studio](https://visualstudio.microsoft.com) or something that can compile C# code
* Unity (any version, game uses 2022.3.55f1, guide uses Unity 6)


# Useful Files
[Mod Code](https://github.com/user-attachments/files/19754442/Mod.Code.zip) This is a cleaned up version of the example mod from the BoneProjectionLib [Repo](https://github.com/ItzRock/BoneProjection)

# Notes
* This guide does assume you already know how to make the mod within Haste itself, if not, please refer to the wiki page.
* You already have a model you want to use, Ideally without a rig, as this is done in the guide for reasons mentioned later.

# Step 1. Rigging the model
The BoneProjectionLib is set up to expect a [Mixamo](https://www.mixamo.com) rig for the bones. Thankfully it is free to use, just need to log into an adobe account. You will need to have your model exported as an FBX, as Mixamo can accept OBJ, but personally I have had issues with them, and FBX also holds material data.

Just upload the character to Mixamo, and you will get the following screen once it has been imported.
![](https://i.imgur.com/HVh4hqL.png)

After clicking next, you will need to place the points to roughly where they would fit on the model.
![](https://i.imgur.com/rlWgg7Z.png)

It might take a little bit of time for the rig to be made, and if it doesn't look like it worked, you can always go back and replace the markers.
Once done, you can test the animations on the left hand side, or just download the model with the "DOWNLOAD" button. Be sure to remember where you save the file.

***

# Step 2. Making the Asset Bundle
Now we have to wrangle with Unity, you can just make a new project, but make sure you have it as a 3d project, since you know, we are using 3d models...
Once the scene loads (which depending on PC specs, and how nice Unity decides to be, you will need to create an empty object, be sure to give it a name that is different to the model, as this is important for later steps.
![](https://i.imgur.com/bVsGUCI.png)

Now that we have the empty object, we can just click and drag our model into the project folder, and in the inspector, we want to extract the materials, otherwise our astronaut friend will just be pink in game. (Side note: it can be funny to look at, but its also super bright.)
![image](https://github.com/user-attachments/assets/c8bbe88f-59b0-4a68-9d4b-50c0fe33c683)

If you are using a newer version of Unity, make sure to set the shaders on the material to be Standard, as the "Universal Render Pipeline" isn't so universal, and does not work within Haste. This can cause the materials to turn pink within the editor, but rest assured, within Haste your model will look nice and pretty.
![image](https://github.com/user-attachments/assets/940d4e6f-476f-485a-bf30-ceb12f17a9b4)

Be sure to also load your model within blender, or have it kept open, so that you can reference the textures to the materials. The textures do need to be imported as well, and you can place them in the materials folder, so you can remember where they are. Add the texture files do the "Albedo" property of the material. Once again, the material can still be pink in newer versions of Unity, but it works.

You now want to put the model into the empty object in the scene, where you should see the model appear into the scene view.
![image](https://github.com/user-attachments/assets/230537b3-490a-40a3-b74c-fcc6086f7709)

Once this is done, drag the parent object, in my case "AstronautPrefab" into the project view, which will turn it into a prefab. With it still selected, you will want to look at the bottom of the inspector, for the "AssetBundle" dropdown, and select New, and give it a name, this will be referenced later in the code.
![](https://i.imgur.com/EwSp8ew.png)

Not sure if this fully affects this, but make sure to assign the same AssetBundle name to anything related to the model, be it the model itself, or the materials and textures.

Make a new folder in the "Assets" folder, and call it Editor. Make a new C# script, and put in the below code:
```C#
using UnityEditor;
using System.IO;

public class CreateAssetBundles
{
    [MenuItem("Assets/Build AssetBundles")]
    static void BuildAllAssetBundles()
    {
        string assetBundleDirectory = "Assets/AssetBundles";
        if(!Directory.Exists(assetBundleDirectory))
            Directory.CreateDirectory(assetBundleDirectory);
        BuildPipeline.BuildAssetBundles(assetBundleDirectory,
                                        BuildAssetBundleOptions.ForceRebuildAssetBundle,
                                        BuildTarget.StandaloneWindows);
    }
}
```

Once saved, Unity might freak out for a second, but in the top bar, under "Assets" there should now be a button for "Build AssetBundles". Click this, and have the assetbundle get created. In Unity 6, at least for me, the scene view will break, but that's fine. (Go figure that a script made by Unity breaks itself)
![image](https://github.com/user-attachments/assets/78975e47-e567-471d-8fdc-d2554b156674)

Right click on the folder "AssetBundles", and select "Show in Explorer" to get into the folder. You should find the assetbundle with the name you gave the model, in my case "aeiou". You only need that file, while the manifest can be useful, it doesn't need to be there for the mod to work.
![](https://i.imgur.com/5feSlNf.png)

Put this file into the folder for your mod.

***

# Step 3. Coding the mod.
Open the "AstronautBrokenWorlds.SLN" file, to open the project in Visual Studio. 
![image](https://github.com/user-attachments/assets/b8590ee3-2848-4c03-a5fd-424e0d414c2e)

If nothing opens, right click on the highlighted option and select "Edit Project File":
![image](https://github.com/user-attachments/assets/8ff4a040-14f1-44ce-aec0-cce65237e5bb)

In this file, we want to make sure that we set up the paths for the game itself, as well as where the required mods are installed. Just replace the paths with what you have.
![image](https://github.com/user-attachments/assets/d6b94447-4403-4620-af82-3077c97c4bdc)

Next we will open "Plugin.cs", which is the main file of the mod. Replace any thing where you see a comment, signified by "//" or where you see text surouned by []
### Before
![image](https://github.com/user-attachments/assets/8299fd14-e3ba-486a-83c5-a3b951991905)

### After
![image](https://github.com/user-attachments/assets/f31c9011-d560-485e-8c42-d13271afa250)

Save the file, then open "Patches.cs" as this is the only other file we need to change. In this, you should see the circled option, change this to the model name, so in my case, it is "Astronaut"

### Before
![image](https://github.com/user-attachments/assets/596570cb-320d-4624-b713-f9f6a786ba4f)

### After
![image](https://github.com/user-attachments/assets/7213a83f-5d12-4073-99fb-c07a8b2e13c5)

If you want, you can uncomment the line where it talks about the board, which will hide the board itself, but will keep the effect, can look funny.
Save the file, and then press "Ctrl+B" to build. This should literally take like a second at most, ignore the warnings, we don't care about those.

Right click on the project again, and select "Open in File Explorer" or just switch to the window where you had opened the solution from.
![](https://i.imgur.com/Ty4amvL.png)

There will be a folder called "bin" go in there, and keep going into the folders, until you see "YourMod.DLL" Copy this into your mod folder, and open up Haste
![image](https://github.com/user-attachments/assets/30398684-12b2-4d11-bb9e-20c0b399318f)

# Step 4. Checking the model works in game, and publishing to Steam
This step does assume you have at least made the base mod already.

When in game, press F1, to open the debug menu, and select "Steam Workshop", make sure you have already subscribed to your mod, otherwise it will not appear. Select your mod, and click the "Browse..." button, to set up the local path for your mod.
![image](https://github.com/user-attachments/assets/a7aefe3a-23eb-4497-83c4-35b5628d86c8)

If it still comes up with red, close and reopen the game, and it should load the mod. To know if your mod works, check in settings, where you should see a tab for your mod. If you have any other model replacement mods, be sure to disable them first, as you can only have one working at a time.
![image](https://github.com/user-attachments/assets/db5fe21c-b096-4faf-b81a-7d729146f589)

Once you click continue, you should see your model.
![image](https://github.com/user-attachments/assets/a8de7a49-cd29-45d9-b206-2a28cc88594f)

If the model looks a little strange, you can use the settings tab to change the sliders, to make the model appear more normal.
![image](https://github.com/user-attachments/assets/0fb89b22-5dfc-4e5f-91f4-f4919f34e7cb)

Once you are happy with the looks, you can upload to the workshop, and share your mod with the rest of the world
