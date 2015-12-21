At some point you will likely want to _ship_ your FNA game to customers, so here's a guide to shipping your game in a way that is hassle-free for players:

- [Windows](#windows)
- [Mac OS X](#mac-os-x)
- [GNU/Linux](#gnulinux)

### Windows
Because you're no longer shipping with XNA, you no longer need to provide the XNA4 redist package. However, we strongly recommend shipping with the following redist packages:

* .NET 4.0: Probably not news to you.
* VC++ 2010: Recommended for compatibility with the native libraries.

In rare cases the DirectX redistributable may be required, but currently this would only be needed for XInput/DirectInput support, if the client machine does not have these available.

### Mac OS X
Download the latest version of MonoKickstart:

https://github.com/flibitijibibo/MonoKickstart

You only need the latest revision; it is actually _not_ recommended to download using Git, as the repository is mostly binary blobs, so the download time will be much longer.

In the precompiled/ folder you will notice the following:

* 4 folders: `lib/`, `lib64/`, `mono/`, `osx/`
	* For OSX, you only care about `mono/` and `osx/`
* `Kick`, `kick.bin.osx`, `kick.bin.x86`, `kick.bin.x86_64`
	* For OSX, you only care about `Kick` and `kick.bin.osx`
* Lots and lots of DLL files.
	* If you don't know which ones you need, just use them all.

What you're going to do is put the native libraries used by your game into the `osx/` folder (notice how there's already a dylib in there!), and you're going to place the game itself into the same folder as the Kick/DLL files.

These files you're looking at are a highly compacted Mono runtime that will be executing the C# assemblies, just as .NET would on Windows. The upside is, there are no system dependencies - the whole runtime is in this one folder, and all the native dependencies are in the lib folder. Convenient!

However, note that not every single DLL in the C# standard library exists in this folder. Libs like System.Xml.Linq and System.Web.Services are not provided by default to save disk space, but if you need these you can just grab these from any Mono runtime and we'll recognize it. Be sure to use the .NET 4 version, typically found in the lib/mono/4.0/ folder.

`Kick` and `kick.bin.osx` are going to be renamed to the name of your main EXE file. For example:

```
flibitGame.exe
flibitGame
flibitGame.bin.osx
```

Open up `Kick` (or whatever you've named it) with a text editor, and you'll notice numerous references to `kick.bin.osx`, for example. Just rename these to the new bin names, and the script should now execute the correct binary, and your game should now boot.

OSX has an additional gotcha with regard to how the game folder is laid out. You can't just ship this by itself; on the Mac, programs are organized into "app bundles", which is actually just a folder that OSX will execute. This is what your layout will probably look like:

```
flibitGame.app/
	Contents/
		Info.plist
		MacOS/
			flibitGame
			flibitGame.bin.osx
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
	<string>10.6</string>
	<key>NSHumanReadableCopyright</key>
	<string>Copyright © 2014 MagicalTimeBean. All rights reserved.</string>
	<key>NSPrincipalClass</key>
	<string>NSApplication</string>
</dict>
</plist>
```

An icns file can be generated with any image using this website:

http://iconverticons.com/online/

It is _strongly_ recommended that you use an image that is at least 512x512 in size. For certification, Apple actually requires a 4096x4096 image for your icon!

Once you've compiled all of this together, you should have a working app bundle!

To package your game, you should use Disk Utility, found in OS X. Place your app bundle and any other items you want to include with your game into a folder, then package it with Disk Utility. As of Yosemite, the process is as follows:

`File -> New -> Disk Image From Folder...`

The result should be a redistributable .dmg file containing your game!

### GNU/Linux

Download the latest version of MonoKickstart:

https://github.com/flibitijibibo/MonoKickstart

You only need the latest revision; it is actually _not_ recommended to download using Git, as the repository is mostly binary blobs, so the download time will be much longer.

In the precompiled/ folder you will notice the following:

* 4 folders: `lib/`, `lib64/`, `mono/`, `osx/`
	* For Linux, you only care about `mono/`, `lib/`, and `lib64/`
* `Kick`, `kick.bin.osx`, `kick.bin.x86`, `kick.bin.x86_64`
	* For Linux, you only care about `Kick`, `kick.bin.x86`, and `kick.bin.x86_64`
* Lots and lots of DLL files.
	* If you don't know which ones you need, just use them all.

What you're going to do is put the native libraries used by your game into the `lib/` and `lib64/` folders (notice how there are already sofiles in there!), and you're going to place the game itself into the same folder as the Kick/DLL files.

These files you're looking at are a highly compacted Mono runtime that will be executing the C# assemblies, just as .NET would on Windows. The upside is, there are no system dependencies - the whole runtime is in this one folder, and all the native dependencies are in the lib folder. Convenient!

However, note that not every single DLL in the C# standard library exists in this folder. Libs like System.Xml.Linq and System.Web.Services are not provided by default to save disk space, but if you need these you can just grab these from any Mono runtime and we'll recognize it. Be sure to use the .NET 4 version, typically found in the lib/mono/4.0/ folder.

`Kick`, `kick.bin.x86` and `kick.bin.x86_64` are going to be renamed to the name of your main EXE file. For example:

```
flibitGame.exe
flibitGame
flibitGame.bin.x86
flibitGame.bin.x86_64
```

Open up `Kick` (or whatever you've named it) with a text editor, and you'll notice numerous references to `kick.bin.x86_64`, for example. Just rename these to the new bin names, and the script should now execute the correct binary, and your game should now boot.

To package your game for Linux, download this MojoSetup packaging environment:

http://www.flibitijibibo.com/flibitMojoSetup.tar.bz2

Inside, you will find an `examplegame/` folder. My recommendation is to just rip that folder off senseless, and when it's ready, simply run `./build.sh yourgame` and an installer will be generated.

MojoSetup packages are self-extracting zipfiles that provide a user interface to install the game to any location the user wants. It also provides an uninstall script, found in the game folder after installing. Users that don't want to install anything can simply `unzip` the package and get the game out of the `data/` folder.

Note that when a user downloads a MojoSetup package via http, they'll likely need to add executable permissions to the file in order to run the installer. Running `chmod +x examplegame-installer` after downloading should resolve this.