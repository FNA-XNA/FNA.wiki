As of FNA 19.08 (pending), FNA supports deploying to iOS. FNA does not have special branches or configurations for each platform; the public master branch of FNA and the configuration you're already used to is exactly what is used to ship for these targets. The platform code is contained entirely in SDL.

FNA for iOS was developed and is maintained by [Caleb Cornett](https://github.com/TheSpydog).

***
**NOTE: THIS SUPPORT IS NOT YET OFFICIAL!** Until we release this officially, you will need the latest [git version of FNA](https://github.com/FNA-XNA/FNA) and the work-in-progress SDL 2.0.10 update for [SDL2-CS](https://github.com/flibitijibibo/SDL2-CS/pull/157).
***

- [Getting Started](#getting-started)
    - [Installing Xamarin.iOS](#installing-xamarinios)
    - [Building fnalibs](#building-fnalibs)
    - [Creating a Xamarin Project](#creating-a-xamarin-project)
    - [Code Changes](#code-changes)
    - [Content Changes](#content-changes)
- [Simulator](#simulator)
- [Profiling](#profiling)
- [Troubleshooting](#troubleshooting)

# Getting Started

This is the basic guide to getting your game running in iOS. Once these steps are followed, your game should be able to boot on real hardware.

## Installing Xamarin.iOS

iOS is not like other platforms for various reasons. One difference is the build system; in addition to requiring a Mac and Xcode to deploy (per Apple's requirements), you will also need to use the Xamarin.iOS development environment. To set up Xamarin.iOS, follow [this guide](https://docs.microsoft.com/en-us/xamarin/ios/get-started/installation/).

## Building fnalibs

### SDL

[Clone the source code from the hg repository](https://hg.libsdl.org/SDL/).

Inside the source directory, go to `Xcode-iOS/SDL` and open `SDL.xcodeproj`. Select the `libSDL-iOS` target. In the project's Build Settings > Preprocessor Macros, add: `IOS_DYLIB=1`.

Choose your desired architecture (native or simulator), then build the archive!

### MojoShader

[Download the fna branch of MojoShader](https://github.com/FNA-XNA/MojoShader).

Then download [this toolchain file](https://github.com/leetal/ios-cmake/blob/master/ios.toolchain.cmake) into the MojoShader directory.

Run this CMake command to generate an Xcode project:
```line-wrap
cmake -GXcode -DCMAKE_TOOLCHAIN_FILE=ios.toolchain.cmake -DIOS_PLATFORM=OS64 -DPROFILE_D3D=OFF -DPROFILE_BYTECODE=OFF -DPROFILE_ARB1=OFF -DPROFILE_ARB1_NV=OFF -DPROFILE_METAL=OFF -DCOMPILER_SUPPORT=OFF -DFLIP_VIEWPORT=ON -DDEPTH_CLIPPING=ON -DXNA4_VERTEXTEXTURE=ON
```
Note that you can change the target architecture by changing the `IOS_PLATFORM` variable. Read the contents of ios.toolchain.cmake for more details.

Finally, build the generated Xcode project!

### SDL_image, FAudio, Theorafile
Build the Xcode-iOS project for your desired platform and architecture, and grab the output archive!

- [SDL_image](https://www.libsdl.org/projects/SDL_image/)
- [FAudio](https://github.com/FNA-XNA/FAudio)
- [Theorafile](https://github.com/FNA-XNA/Theorafile)

## Creating a Xamarin Project

In Visual Studio, create a new Xamarin.iOS Single View App. Enter your app's name and information.

Once the project has been created, remove the following items from the project:

- Getting Started
- AppDelegate.cs
- Main.storyboard
- ViewController.cs (and its associated ViewController.designer.cs)

Add a project reference to FNA.Core.csproj. You may need to run "Restore Project".

Add the native library files to the project. Make sure you don't add these as Native References, but rather as files in your project directory.

In `Info.plist`, change Main Interface to `LaunchScreen`. This is also where you can specify your supported app orientations.

In Project Options > iOS Build, copy-paste this into "Additional mtouch arguments":

```line-wrap
-cxx -gcc_flags "-L${ProjectDir} -lSDL2 -lmojoshader -lSDL2_image -lFAudio -ltheorafile -force_load ${ProjectDir}/libSDL2.a -force_load ${ProjectDir}/libmojoshader.a -force_load ${ProjectDir}/libSDL2_image.a -force_load ${ProjectDir}/libFAudio.a -force_load ${ProjectDir}/libtheorafile.a -framework AVFoundation -framework AudioToolbox -framework CoreGraphics -framework Metal -framework QuartzCore -framework OpenGLES -framework GameController -framework CoreMotion -framework CoreBluetooth -framework MobileCoreServices -framework ImageIO"
```

Note that you'll need to add `-l{your_library} -force_load ${ProjectDir}/lib{your_library}.a` for each additional native library you add to your project.

## Code Changes

All that should change is your `Main.cs`:

```
	static void Main(string[] args)
#if __IOS__
	{
		realArgs = args;
		SDL2.SDL.SDL_UIKitRunApp(0, IntPtr.Zero, FakeMain);
	}
	
	static string[] realArgs;

	[ObjCRuntime.MonoPInvokeCallback(typeof(SDL2.SDL.SDL_main_func))]
	static int FakeMain(int argc, IntPtr[] argv)
	{
		RealMain(realArgs);
		return 0;
	}

	static void RealMain(string[] args)
#endif
    	{
        	// your stuff
    	}
```

(It's worth noting that every exception thrown in your app will point to that `SDL_UIKitRunApp` call. This is unavoidable Xamarin behavior, but don't worry; just open up the exception message and you can drill down to the exact line of code causing the issue.)

### Background Safety

To avoid potential crashes, freezes, or lag when your app returns from a background state, consider adding the following to your Game.Update method:

```
if (!IsActive)
{
	SuppressDraw();
}
```

This is necessary to support older devices (such as iPhone 5S and iPhone 6) and it's a good idea in general to not waste cycles drawing things the user will never see.

### Heads Up: tvOS User Storage

tvOS is not yet supported, but if/when we add support, note that tvOS does NOT have local storage available. There is temporary storage but it can be wiped by the OS at any time, so standard filesystem code will NOT work (this unfortunately includes `Microsoft.Xna.Framework.Storage`). To support save data you will need to implement iCloud support, but on the bright side, this means iOS/tvOS can share that data. Xamarin's iCloud documentation can be found [here](https://docs.microsoft.com/en-us/xamarin/ios/data-cloud/introduction-to-icloud).

## Content Changes

All your game assets (e.g. your Content/ directory) must be placed inside the Resources folder in your project and given the Build Action "BundleResource". Additionally, if you load any resources yourself via a FileStream, the stream must have a file access parameter of `FileAccess.Read` or you'll get a System.UnauthorizedAccessException.

### Texture Compression

iOS does NOT support DXT compression, so you will want to build uncompressed textures at compile time to avoid our fallback decompressor, which wastes lots of time and memory. We are open to considering other texture formats (namely, those supported by [Basis](https://github.com/BinomialLLC/basis_universal)) once we have active use cases to look at.

# Simulator

If you want to run your app in the iOS simulator on your Mac, you'll need to do a couple extra things in addition to the above steps:
1. Make sure you've included x86_64 builds of your native libraries. This is the only architecture that the simulator allows.

2. Edit `FNA.dll.config` so that every entry involving `os="osx"` has `target="__Internal"`. Make darn sure you don't forget to put this file back the way you found it when you're done. Otherwise, you might be in for a nasty surprise when you try to build for any other target.

# Profiling

As of the time of this writing, the official Xamarin Profiler tool for iOS is locked behind a Xamarin Enterprise subscription. There is a workaround, however. If you manually generate debug symbol files, you can use the Xcode Instruments Time Profiler tool to profile your app on-device.

To generate debug symbol (.dsym) files, write a script with the following command, place it in the project root directory, and select it to run as a Post-Build command for your project:

```
dsymutil ./obj/iPhone/Debug/device-builds/*/mtouch-cache/arm64/*.dylib
```

Note that you may need to change the path depending on the device and architecture you are targeting. You may also need to point Instruments to the debug symbols via the `File > Symbols` window.

# Troubleshooting

* If Xamarin whines that it "Could not find any provisioning profiles for iOS", you need to create a dummy Xcode iOS project with the same name and organization identifier, which will create a provisioning profile. Then you shouldn't need to touch the Xcode project ever again.

* When building in Release mode, make sure that Project Options > iOS Build > "Strip native debugging symbols" is **NOT ticked!** Stripping those symbols mangles native library entry points and causes the game to crash immediately upon opening. If you're seeing a mysterious "Do you have fnalibs?" message, this might be the culprit.