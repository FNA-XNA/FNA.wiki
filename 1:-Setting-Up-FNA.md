This page has two parts: The first sets up the FNA team's recommended development environment, and the second prepares FNA itself. If you already have a development environment you like, you can skip to the [Download FNA section](#chapter-3-download-and-update-fna) if you want, but note that our environment prepares you for [remote debugging on Steam Deck](https://github.com/FNA-XNA/FNA/wiki/3:-Distributing-FNA-Games#steam-deck-remote-debugging).

## Table of Contents:

- [Chapter 1a: Linux Setup](#chapter-1a-linux-setup)
    - [Part 1: Visual Studio Code and .NET](#part-1-visual-studio-code-and-net)
    - [Part 2: Exposing .NET to Visual Studio Code](#part-2-exposing-net-to-visual-studio-code)
- [Chapter 1b: Windows Setup](#chapter-1b-windows-setup)
    - [Part 1: Installation](#part1-installing)
    - [Part 2: Setting up filesystem case sensitivity](#part-2-setting-up-filesystem-case-sensitivity)
- [Chapter 2: Visual Studio Code Extensions](#chapter-2-visual-studio-code-extensions)
- [Chapter 3: Download and Update FNA](#chapter-3-download-and-update-fna)
- [Chapter 4: Running .NET Framework projects](#chapter-4-running-net-framework-projects)

## Chapter 1a: Linux Setup

The Linux development environment for FNA is supported on all distributions with Flatpak support, including SteamOS!

### Part 1: Visual Studio Code and .NET

You may be able to find VSCode and the .NET SDKs via apps like KDE Discover, but it's easier to get everything at once with a single portable terminal command:

```
flatpak install com.visualstudio.code org.freedesktop.Sdk.Extensions.mono6 org.freedesktop.Sdk.Extensions.dotnet7
```

This installs VSCode, Mono, and .NET 7 all at once!

### Part 2: Exposing .NET to Visual Studio Code

Due to the way Flatpak sandboxes applications, Mono/.NET need to be exposed to VSCode's sandbox. Again, the multiplatform solution looks like this:

```
FLATPAK_ENABLE_SDK_EXT=mono6,dotnet7 flatpak run com.visualstudio.code
```

However, some desktops such as KDE Plasma (the Steam Deck desktop mode!) have a GUI for this! You can add this via *System Settings -> Applications -> Flatpak Permission Settings -> Visual Studio Code -> Advanced Permissions -> Environment*, adding a new item:

- Name: **FLATPAK_ENABLE_SDK_EXT**
- Value: **mono6,dotnet7**

It should look something like this:

![deck_vscode_csharp](https://github.com/FNA-XNA/FNA/assets/1396814/f730d7e5-aedd-4fe5-82a8-1cee3e76ea50)

You should now be able to start VSCode, either via the terminal command or via the desktop shortcut (if your desktop supported Flatpak settings).

## Chapter 1b: Windows Setup

**NOTE:** This section is still [under construction](https://github.com/FNA-XNA/FNA/issues/446).

### Part 1: Installation

At minimum you will need to install the following software:

- [Visual Studio Code](https://code.visualstudio.com/download)
- [.NET 4.6.2 Developer Pack](https://dotnet.microsoft.com/en-us/download/dotnet-framework/thank-you/net462-developer-pack-offline-installer)
- [Mono for 64-bit Windows](https://www.mono-project.com/download/stable/#download-win)

### Part 2: Setting up filesystem case sensitivity

An important part of multiplatform development is filesystem case sensitivity - for example, on Linux and console platforms, "filename" is NOT the same as "FileName"! To ensure that developers follow this rule, it is recommended to make your project folders case sensitive on Windows.

To do this, open a Command Prompt as Administrator, then (carefully!) enter the following command:

```
fsutil.exe file SetCaseSensitiveInfo C:\path\to\your\project enable
```

## Chapter 2: Visual Studio Code Extensions

After starting VSCode, hit Ctrl+Shift+X to go to the extensions view, then search for "C# Dev Kit". Install the kit from the marketplace and let it download all of the components. You should be able to clear the search results and see the various new installed extensions!

If you're targeting .NET 7, you're good to go - however, we still recommend targeting via Mono and .NET Framework, which requires a couple extra steps:

1. Search for and install the "Mono Debug" extension
2. Right click the C# Dev Kit extension and disable it, leaving all other extensions alone
3. Right click the C# extension and select Extension Settings
4. Search for `useModernDotNet`, uncheck Use Modern .NET
5. Search for `useOmnisharp`, check Use Omnisharp

## Chapter 3: Download and Update FNA

We strongly recommend using Git to download and update FNA. This tutorial will guide you through this process.

If you are using an official zipped release of FNA, you only need to worry about step 2.

### 1. Clone FNA
FNA uses several Git submodules to access the source to additional libraries, such as SDL2# and FAudio. To fully download FNA, add the `--recursive` parameter to your `git clone` command:

```
git clone --recursive https://github.com/FNA-XNA/FNA
```

This will clone FNA, then clone all of the submodules into the appropriate locations.

### 2. Download Native Libraries
FNA uses several native libraries for various pieces of functionality, such as window management, input, and audio output.

Here's what we use and why:

**REQUIRED:**
* SDL2: Used for window management, input, image I/O, etc.

**OPTIONAL:**
* FNA3D: Only required if you use the Graphics namespace.
* FAudio: Only required if you use the Audio or Media namespaces.
* Theorafile: Only required if you use VideoPlayer.

Currently, you can find the libraries precompiled here:

https://fna.flibitijibibo.com/archive/fnalibs.tar.bz2

This archive contains all of the native libraries for Windows, macOS, and Linux.

### 3. Update FNA
To update FNA, simply enter the FNA directory and run `git pull`. This will update to the latest FNA version, assuming you have not made local changes that conflict with the upstream changes. If you do have local changes, store them elsewhere and update, or revert your changes. (By the way, if you really do have local changes, please let us know! We want working code in upstream, and it will make your life easier, we promise!)

Sometimes, FNA will update one of its submodules. When this occurs, run `git submodule update --init --recursive` and the submodules will fully update. Again, this assumes that you have not made local changes to the submodules.

### 4. New Projects

If you're interested in building brand new games with FNA, we have a [tutorial series](https://github.com/FNA-XNA/FNA/wiki/2b:-FNA-From-Scratch-Tutorial) that may be useful. If you find yourself getting stuck, let us know in the Discord!

### 5. Join the FNA Discord
Aside from the commit log, a good place to keep an eye on major FNA changes is to join the [Discord server](https://discord.gg/2Gg8zju). This is where announcements and development discussion occur; in particular, there are channels allocated for general development, XNA preservation research, private console development, and experimental platform development.

## Chapter 4: Running .NET Framework Projects

This chapter is mainly for those migrating from Visual Studio or MonoDevelop, or those using existing .NET Framework solutions - you can skip this chapter if you are not in either category.

For those who are used to the VS solution style of project management, you'll find that running/debugging takes a few more steps - we're lobbying to streamline this process, but if you want to get debugging ASAP, you can open the folder where your .sln file is, then rip off these `launch.json` and `tasks.json` files and place them in the same folder:

launch.json:
```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launch",
            "type": "mono",
            "request": "launch",
            "program": "${workspaceRoot}/path/to/your/bin/Debug/Game.exe",
            "cwd": "${workspaceRoot}",
            "env": {
                "LD_LIBRARY_PATH": "${workspaceRoot}/path/to/your/fnalibs/lib64/"
            }
        },
        {
            "name": "Attach",
            "type": "mono",
            "request": "attach",
            "address": "localhost",
            "port": 55555
        }
    ]
}
```

tasks.json:
```json
{
    // See https://go.microsoft.com/fwlink/?LinkId=733558
    // for the documentation about the tasks.json format
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build",
            "type": "shell",
            "command": "msbuild",
            "args": [
                // Ask msbuild to generate full paths for file names.
                "/property:GenerateFullPaths=true",
                "/t:build",
                // Do not generate summary otherwise it leads to duplicate errors in Problems panel
                "/consoleloggerparameters:NoSummary",
                "THIS_IS_YOUR_GAME.sln",
                "/p:Configuration=Debug"
            ],
            "group": "build",
            "presentation": {
                // Reveal the output only if unrecognized errors occur.
                "reveal": "silent"
            },
            // Use the standard MS compiler pattern to detect errors, warnings and infos
            "problemMatcher": "$msCompile"
        }
    ]
}
```

With these in place, you should now be able to build (*Terminal -> Run Build Task*) and run (*Run -> Start Debugging*, or F5!).