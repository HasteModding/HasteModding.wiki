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

# Step 2. Making the Asset Bundle
Now we have to wrangle with Unity, you can just make a new project, but make sure you have it as a 3d project, since you know, we are using 3d models...
Once the scene loads (which depending on PC specs, and how nice Unity decides to be, you will need to create an empty object, be sure to give it a name that is different to the model, as this is important for later steps.
![](https://i.imgur.com/bVsGUCI.png)

Now that we have the empty object, we can just click and drag our model into the project folder, and in the inspector, we want to extract the materials, otherwise our astronaut friend will just be pink in game. (Side note: it can be funny to look at, but its also super bright.)
![image](https://github.com/user-attachments/assets/c8bbe88f-59b0-4a68-9d4b-50c0fe33c683)

If you are using a newer version of Unity, make sure to set the shaders on the material to be Standard, as the "Universal Render Pipeline" isn't so universal, and does not work within Haste. This can cause the materials to turn pink within the editor, but rest assured, within Haste your model will look nice and pretty.
![image](https://github.com/user-attachments/assets/940d4e6f-476f-485a-bf30-ceb12f17a9b4)

Be sure to also load your model within blender, or have it kept open, so that you can reference the textures to the materials. The textures do need to be imported as well, and you can place them in the materials folder, so you can remember where they are.

