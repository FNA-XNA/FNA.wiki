At some point you will likely want to _ship_ your FNA game to customers, so here's a guide to shipping your game in a way that is hassle-free for players:

- [Windows](#windows)
- [macOS](#macos)
- [GNU/Linux](#gnulinux)

### Windows
Because you're no longer shipping with XNA, you no longer need to provide the XNA4 redist package. However, we strongly recommend shipping with the following redist packages:

* .NET 4.0: Probably not news to you.
* DirectX: In rare cases this may be required, but currently this would only be needed for XInput/DirectInput support, if the client machine does not have these available.

The native libraries needed by FNA are in the [fnalibs.tar.bz2 package](https://github.com/FNA-XNA/FNA/wiki/1:-Download-and-Update-FNA#2-download-native-libraries) under the `x86/` folder. The `x64/` folder will only apply if you add [64-bit support](https://github.com/FNA-XNA/FNA/wiki/4:-FNA-and-Windows-API#64-bit-support) to your Windows version.

### macOS
Download the latest version of MonoKickstart:

https://github.com/flibitijibibo/MonoKickstart

You only need the latest revision; it is actually _not_ recommended to download using Git, as the repository is mostly binary blobs, so the download time will be much longer.

In the precompiled/ folder you will notice the following:

* `Kick`, `monoconfig`, `monomachineconfig`, `kick.bin.osx`, `kick.bin.x86`, `kick.bin.x86_64`
	* For macOS, you only care about `Kick`, `monoconfig`, `monomachineconfig`, and `kick.bin.osx`
* Lots and lots of DLL files.
	* If you don't know which ones you need, just use them all.

What you're going to do is place the game itself into the same folder as these Kick/DLL files, and you're also going to put the `osx/` folder from the [fnalibs.tar.bz2 package](https://github.com/FNA-XNA/FNA/wiki/1:-Download-and-Update-FNA#2-download-native-libraries) into this folder. Any other native libraries you have will go in the `osx/` folder (for example, if you're using Steamworks.NET, you would put libCSteamworks.dylib and libsteam_api.dylib in that folder).

These files you're looking at are a highly compacted Mono runtime that will be executing the C# assemblies, just as .NET would on Windows. The upside is, there are no system dependencies - the whole runtime is in this one folder, and all the native dependencies are in the lib folder. Convenient!

However, note that not every single DLL in the C# standard library exists in this folder. Libs like System.Web.Services are not provided by default to save disk space, but if you need these you can just grab these from any Mono runtime and we'll recognize it. These libs are typically found in the lib/mono/4.x/ folder (the precompiled folder uses 4.5).

`Kick` and `kick.bin.osx` are going to be renamed to the name of your main EXE file. For example:

```
flibitGame.exe
flibitGame
flibitGame.bin.osx
```

Open up `Kick` (or whatever you've named it) with a text editor, and you'll notice numerous references to `kick.bin.osx`, for example. Just rename these to the new bin names, and the script should now execute the correct binary, and your game should now boot. Be sure the script still uses Unix line endings rather than Windows line endings when you're done! Use `dos2unix` if you need to fix it (it should be provided in the Git bash program).

macOS has an additional gotcha with regard to how the game folder is laid out. You can't just ship this by itself; on the Mac, programs are organized into "app bundles", which is actually just a folder that macOS will execute. This is what your layout will probably look like:

```
flibitGame.app/
	Contents/
		Info.plist
		MacOS/
			flibitGame
			flibitGame.bin.osx
			osx/
			Content/
			etc.
		Resources/
			flibitGame.icns
```

So, as you can see, the `MacOS/` folder is basically just the game folder you've already made.

As for `Info.plist` and the `.icns` file, you'll need to make these as well. Here's an example Info.plist file:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>CFBundleDevelopmentRegion</key>
	<string>en</string>
	<key>CFBundleExecutable</key>
	<string>EscapeGoat2</string>
	<key>CFBundleIconFile</key>
	<string>EscapeGoat2</string>
	<key>CFBundleIdentifier</key>
	<string>com.magicaltimebean.Bastille2</string>
	<key>CFBundleInfoDictionaryVersion</key>
	<string>6.0</string>
	<key>CFBundleName</key>
	<string>Escape Goat 2</string>
	<key>CFBundlePackageType</key>
	<string>APPL</string>
	<key>CFBundleShortVersionString</key>
	<string>1.0</string>
	<key>CFBundleSignature</key>
	<string>GOAT</string>
	<key>CFBundleVersion</key>
	<string>1</string>
	<key>LSApplicationCategoryType</key>
	<string>public.app-category.games</string>
	<key>LSMinimumSystemVersion</key>
	<string>10.7</string>
	<key>NSHumanReadableCopyright</key>
	<string>Copyright © 2014 MagicalTimeBean. All rights reserved.</string>
	<key>NSPrincipalClass</key>
	<string>NSApplication</string>
	<key>NSHighResolutionCapable</key>
	<string>True</string>
</dict>
</plist>
```

An icns file can be generated with any image using this website:

http://iconverticons.com/online/

It is _strongly_ recommended that you use an image that is at least 512x512 in size. For certification, Apple actually requires a 4096x4096 image for your icon!

Once you've compiled all of this together, you should have a working app bundle!

To package your game, you should use Disk Utility, found in macOS. Place your app bundle and any other items you want to include with your game into a folder, then package it with Disk Utility. As of Yosemite, the process is as follows:

`File -> New -> Disk Image From Folder...`

The result should be a redistributable .dmg file containing your game!

_**NOTE FOR HIGH SIERRA USERS:**_ If you package your game with High Sierra, the image will default to APFS rather than HFS+, which will break compatibility with ALL macOS versions before 10.13. The fix is to package your game using the terminal instead:

```
hdiutil create -fs HFS+ -srcfolder MyGame MyGame-mmddyyyy.dmg
```

### GNU/Linux

Download the latest version of MonoKickstart:

https://github.com/flibitijibibo/MonoKickstart

You only need the latest revision; it is actually _not_ recommended to download using Git, as the repository is mostly binary blobs, so the download time will be much longer.

In the precompiled/ folder you will notice the following:

* `Kick`, `monoconfig`, `monomachineconfig`, `kick.bin.osx`, `kick.bin.x86`, `kick.bin.x86_64`
	* For Linux, you only care about `Kick`, `monoconfig`, `monomachineconfig`, `kick.bin.x86`, and `kick.bin.x86_64`
* Lots and lots of DLL files.
	* If you don't know which ones you need, just use them all.


What you're going to do is place the game itself into the same folder as these Kick/DLL files, and you're also going to put the `lib/` and `lib64/` folders from the [fnalibs.tar.bz2 package](https://github.com/FNA-XNA/FNA/wiki/1:-Download-and-Update-FNA#2-download-native-libraries) into this folder. Any other native libaries you have will go into the `lib/` and `lib64/` folders (for example, if you're using Steamworks.NET, you would put libCSteamworks.so and libsteam_api.so in those folders, for each architecture).

These files you're looking at are a highly compacted Mono runtime that will be executing the C# assemblies, just as .NET would on Windows. The upside is, there are no system dependencies - the whole runtime is in this one folder, and all the native dependencies are in the lib folder. Convenient!

However, note that not every single DLL in the C# standard library exists in this folder. Libs like System.Web.Services are not provided by default to save disk space, but if you need these you can just grab these from any Mono runtime and we'll recognize it. These libs are typically found in the lib/mono/4.x/ folder (the precompiled folder uses 4.5).

`Kick`, `kick.bin.x86` and `kick.bin.x86_64` are going to be renamed to the name of your main EXE file. For example:

```
flibitGame.exe
flibitGame
flibitGame.bin.x86
flibitGame.bin.x86_64
```

Open up `Kick` (or whatever you've named it) with a text editor, and you'll notice numerous references to `kick.bin.x86_64`, for example. Just rename these to the new bin names, and the script should now execute the correct binary, and your game should now boot. Be sure the script still uses Unix line endings rather than Windows line endings when you're done! Use `dos2unix` if you need to fix it (it should be provided in the Git bash program).

To package your game for Linux, download this MojoSetup packaging environment:

http://www.flibitijibibo.com/flibitMojoSetup.tar.bz2

Inside, you will find an `examplegame/` folder. My recommendation is to just rip that folder off senseless, and when it's ready, simply run `./build.sh yourgame` and an installer will be generated.

MojoSetup packages are self-extracting zipfiles that provide a user interface to install the game to any location the user wants. It also provides an uninstall script, found in the game folder after installing. Users that don't want to install anything can simply `unzip` the package and get the game out of the `data/` folder.

Note that when a user downloads a MojoSetup package via http, they'll likely need to add executable permissions to the file in order to run the installer. Running `chmod +x examplegame-installer` after downloading should resolve this.
