> [!WARNING]
> This section is heavily under development. You will mostly find notes for things we should expand on.
>
> If you have more questions, check the [#haste-mod-development-chat](https://discord.gg/hastebrokenworlds) channel on the official Haste Discord server.

> [!NOTE]
> This is an article for developers for writing code and patching the game, but you may not need to do that depending on what you are trying to accomplish.
> Check the "Use cases" section on the sidebar for prepackaged tutorials on how to do things.

- Haste is made in Unity. Prior C# and Unity modding required.
  - DLLs for any Unity game are always under `(game folder)/(game name)_Data/Managed`
    - This contains Unity DLLs (`Unity/UnityEngine.*.dll`), C# Standard Library DLLs (`System.*`), libraries used by the game, and the game's own code (`Assembly-CSharp.dll`)
    - For example, Haste's code is mostly inside `(Haste's game folder)/Haste_Data/Managed/Assembly-CSharp.dll`
  - Use tools like [IlSpy](https://github.com/icsharpcode/ILSpy) or [DnSpyEx](https://github.com/dnSpyEx/dnSpy) to inspect the game's DLLs.
    - C# compiles to IL, or "Intermediate Language", which is a sort of high-level assembly-like language. These tools allow you to see both the IL code, and a C# [decompilation](https://www.wordnik.com/words/decompile) (that will match what the IL code is doing in a more readable manner)
- Mods are installed via Workshop items, even during development. See [Create and Setup a Workshop Item for Your Mod](./create-and-setup-a-workshop-item-for-your-mod).
- Haste provides bindings for [MonoMod](https://monomod.dev/) out of the box
  - Specifically, the game does [HookGen](https://monomod.dev/docs/RuntimeDetour.HookGen/Usage.html). See [our template](https://github.com/HasteModding/Template) for an example of simple patching with these.
  - Other hooking libraries, like HarmonyX, can be used with dependencies on other Workshop Items. [Our template](https://github.com/HasteModding/Template)'s `.steam.props` can be configured to load HarmonyX in your code.