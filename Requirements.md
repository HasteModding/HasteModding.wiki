There aren't many requirements for modding, but there are some, namely:
- An OS that can run Steam and dotnet (Windows 10 and onward, macOS 10.15 Catalina and onward, Linux)
- A text editor (anything will work, from notepad to neovim to Visual Studio Code)
- Some way of building your dotnet project (Either through your editor, or using the `dotnet build` command). We recommend using the dotnet SDK version 6.
- An official release copy of Haste (we do not give support for pirated copies, nor the Demo version)

## Installing and setting up dotnet via the Microsoft Website

> [!IMPORTANT]
> How you install and use dotnet will vary widely depending on your OS, but here's a general outline.

Here is the [Microsoft DotNet Install link](https://dotnet.microsoft.com/en-us/download), you may find installation informations for Linux, Mac and Windows. If you prefer using the terminal, the following category will help you

## Installing and setting up dotnet via CLI or a Package Manager

### Windows
There a variety of ways to install dotnet, but installing through WinGet is by far the easiest. In your terminal, run : 
```bash
winget install dotnet-sdk-6
```

This will install the dotnet SDK.

### Linux
Depending on your Linux distribution, you should be able to install the dotnet SDK through your central package manager.

### MacOS
Even though you can do a standalone installation of the dotnet SDK, doing it through a central package manager may be preferred. In the case of Brew, this can be done via running : 
```bash
brew install --cask dotnet-sdk`.
```