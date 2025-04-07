There aren't many requirements for modding, but there are some, namely:
- An OS that can run Steam and dotnet (Windows 10 and onward, macOS 10.15 Catalina and onward, Linux)
- A text editor (anything will work, from notepad to neovim to Visual Studio Code)
- Some way of building your dotnet project (Either through your editor, or using the `dotnet build` command)
- An official copy of Haste

## Installing and setting up dotnet
How you install and use dotnet will vary widely depending on your OS, but here's a general outline.

### Windows
There a variety of ways to install dotnet, but installing through WinGet is by far the easiest. Simply run `winget install dotnet-sdk-6` in your terminal.

### Linux
Depending on your Linux distribution, you should be able to install the dotnet SDK through your central package manager.

### MacOS
Even though you can do a standalone installation of the dotnet SDK, doing it through a central package manager may be preferred. In the case of Brew, this can be done via running `brew install --cask dotnet-sdk`.