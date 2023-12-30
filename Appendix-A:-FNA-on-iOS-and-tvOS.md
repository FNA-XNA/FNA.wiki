As of FNA 19.08, FNA supports deploying to iOS and tvOS. FNA does not have special branches or configurations for each platform; the public master branch of FNA and the configuration you're already used to is exactly what is used to ship for these targets. The platform code is contained entirely in SDL.

FNA for iOS/tvOS was developed and is maintained by [Caleb Cornett](https://github.com/TheSpydog).

**NOTE:** These instructions only apply to legacy Xamarin.iOS (pre-.NET 6!). We are working on updating the process to support the `dotnet` CLI workflow. For the WIP .NET 8 instructions, [see this document](https://gist.github.com/TheSpydog/04571f42350e313d1160c8d2fdf93ef2).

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

The process of building all the fnalibs is normally very tedious, and everybody _loves_ how good Xcode is, so as an alternative to building each project by hand, we have a pair of [build scripts](https://github.com/TheSpydog/fnalibs-ios-builder) that automatically download and build all of the fnalibs at once. If you would like to see the process in detail, take a look at the script sources - they're human-readable!

## DllMap

For historical reasons, Mono's DllMap feature does not distinguish between iOS, tvOS, and macOS. Instead, all of these platforms fall under the category of "osx". As a result, when building for iOS or tvOS, you must copy and paste the following to FNA's `app.config` file, just before `</configuration>`:
```
	<!-- Remove these when not targeting iOS/tvOS!!! -->
	<dllmap dll="SDL2"          os="osx" target="__Internal"/>
	<dllmap dll="FNA3D"         os="osx" target="__Internal"/>
	<dllmap dll="FAudio"        os="osx" target="__Internal"/>
	<dllmap dll="libtheorafile" os="osx" target="__Internal"/>
```

Note that this will override the existing `*.dylib` mappings, which is NOT what you want for macOS builds! Be sure to remove this block when you are not actively building for iOS/tvOS.

## Creating a Xamarin Project

In Visual Studio, create a new Xamarin.iOS (or tvOS) Single View App. Enter your app's name and information.

Once the project has been created, remove the following items from the project:

- Getting Started
- AppDelegate.cs
- SceneDelegate.cs
- Main.storyboard
- ViewController.cs (and its associated ViewController.designer.cs)

Add a project reference to FNA.Core.csproj. You may need to run "Restore Project".

Add the native library files to the project. Make sure you don't add these as Native References, but rather as files in your project directory.

In `Info.plist`:
1. On the Application tab, change Main Interface to `LaunchScreen` and set the Deployment Target to 11.0. This is also where you can specify your supported app orientations.
2. On the Source tab, delete the `UIApplicationSceneManifest` property.

In Project Options > iOS Build, copy-paste this into "Additional mtouch arguments":

**iOS:**
```line-wrap
-cxx -gcc_flags "-L${ProjectDir} -lSDL2 -lFNA3D -lFAudio -ltheorafile -lMoltenVK -force_load ${ProjectDir}/libSDL2.a -force_load ${ProjectDir}/libFNA3D.a -force_load ${ProjectDir}/libFAudio.a -force_load ${ProjectDir}/libtheorafile.a -force_load ${ProjectDir}/libMoltenVK.a -framework AVFoundation -framework AudioToolbox -framework CoreGraphics -framework Metal -framework QuartzCore -framework OpenGLES -framework GameController -framework CoreMotion -framework MobileCoreServices -framework ImageIO -framework CoreHaptics -framework CoreBluetooth -framework IOSurface"
```

**tvOS:**
```line-wrap
-cxx -gcc_flags "-L${ProjectDir} -lSDL2 -lFNA3D -lFAudio -ltheorafile -ltvStubs -lMoltenVK -force_load ${ProjectDir}/libSDL2.a -force_load ${ProjectDir}/libFNA3D.a -force_load ${ProjectDir}/libFAudio.a -force_load ${ProjectDir}/libtheorafile.a -force_load ${ProjectDir}/libtvStubs.a -force_load ${ProjectDir}/libMoltenVK.a -framework AVFoundation -framework AudioToolbox -framework CoreGraphics -framework Metal -framework QuartzCore -framework OpenGLES -framework GameController -framework CoreBluetooth -framework MobileCoreServices -framework ImageIO"
```

Note that you'll need to add `-l{your_library} -force_load ${ProjectDir}/lib{your_library}.a` for each additional native library you add to your project.

Also in Project Options > iOS Build is a "Strip native debugging symbols" checkbox, be sure to this is NOT ticked for any configuration! Stripping those symbols mangles native library entry points and causes the game to crash immediately upon opening. If you're seeing a mysterious "Do you have fnalibs?" message, this might be the culprit.

For tvOS, one more step is required due to a [bug in Xamarin](https://github.com/xamarin/xamarin-macios/issues/6670). Make sure that Project Options > iOS Build > "Enable incremental builds" is NOT checked.

## Code Changes

All that should change is your `Main.cs`:

```
	static void Main(string[] args)
#if __IOS__ || __TVOS__
	{
		// Enable high DPI "Retina" support. Trust us, you'll want this.
		Environment.SetEnvironmentVariable("FNA_GRAPHICS_ENABLE_HIGHDPI", "1");

		// Keep mouse and touch input separate.
		SDL.SDL_SetHint(SDL.SDL_HINT_MOUSE_TOUCH_EVENTS, "0");
		SDL.SDL_SetHint(SDL.SDL_HINT_TOUCH_MOUSE_EVENTS, "0");

		realArgs = args;
		SDL2.SDL.SDL_UIKitRunApp(0, IntPtr.Zero, FakeMain);
	}
	
	static string[] realArgs;

	[ObjCRuntime.MonoPInvokeCallback(typeof(SDL2.SDL.SDL_main_func))]
	static int FakeMain(int argc, IntPtr argv)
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

To avoid potential crashes, freezes, or lag when your app returns from a background state, add the following to your Game.Update method:

```
if (!IsActive)
{
	SuppressDraw();
}
```

This is necessary to support certain devices (such as iPhone 5S, iPhone 6, and 4th gen Apple TV), and it's a good idea in general to not waste cycles drawing things the user will never see.


### Retina Displays

For your app to take full advantage of iPhone and iPad retina displays, you need to set your preferred backbuffer size to the full extent of the display. This should happen at the start of your game and in the `Window.OrientationChanged` event callback (if your app supports both portrait and landscape orientations).

```
graphics.PreferredBackBufferWidth = GraphicsAdapter.DefaultAdapter.CurrentDisplayMode.Width;
graphics.PreferredBackBufferHeight = GraphicsAdapter.DefaultAdapter.CurrentDisplayMode.Height;
```

### tvOS User Storage

Note that tvOS does NOT have local storage available. There is temporary storage but it can be wiped by the OS at any time, so standard filesystem code will NOT work past a single instance of the program (this unfortunately includes `Microsoft.Xna.Framework.Storage`). To support save data you will need to implement some form of iCloud support, but on the bright side, this means iOS/tvOS can share that data. Our recommended solution for games with a guaranteed total save data size of <1MB is to use [TinyKVS](https://github.com/TheSpydog/TinyKVS).

## Content Changes

All your game assets (e.g. your Content/ directory) must be placed inside the Resources folder in your project and given the Build Action "BundleResource". Additionally, if you load any resources yourself via a FileStream, the stream must have a file access parameter of `FileAccess.Read` or you'll get a System.UnauthorizedAccessException.

### Texture Compression

iOS/tvOS do NOT support DXT compression, so you will want to build uncompressed textures at compile time to avoid our fallback decompressor, which wastes lots of time and memory. We are open to considering other texture formats (namely, those supported by [Basis](https://github.com/BinomialLLC/basis_universal)) once we have active use cases to look at.

# Simulator

To run your app in the iOS simulator on an Intel-based Mac, you must include x86_64 builds of your native libraries. For the fnalibs, these are automatically generated by the build scripts when run with "ios-sim" or "tvos-sim".

# Profiling

As of the time of this writing, the official Xamarin Profiler tool for iOS is locked behind a Xamarin Enterprise subscription. There is a workaround, however. If you manually generate debug symbol files, you can use the Xcode Instruments Time Profiler tool to profile your app on-device.

To generate debug symbol (.dsym) files, write a script with the following command, place it in the project root directory, and select it to run as a Post-Build command for your project:

```
dsymutil ./obj/iPhone/Debug/device-builds/*/mtouch-cache/arm64/*.dylib
```

Note that you may need to change the path depending on the device and architecture you are targeting. You may also need to point Instruments to the debug symbols via the `File > Symbols` window.

# Troubleshooting

* If Xamarin whines that it "Could not find any provisioning profiles for iOS", you need to create a dummy Xcode iOS project with the same name and organization identifier, which will create a provisioning profile. Then you shouldn't need to touch the Xcode project ever again.

* If you're not getting any sound, flip the ringer switch on the side of the phone to be unmuted. When you set your phone to silent, it mutes all sound from games, unlike other app types (such as media players).

* If a tvOS build fails because the linker complains about an "undefined symbol", that could mean one of two things...
	1. You forgot to add a native library to the "Additional mtouch arguments", as described earlier.
	2. There is an `extern` method somewhere in your code (or in the fnalibs) that refers to a function not defined for the tvOS platform. If it's a problem with one of the fnalibs, file an issue and we can take a look. If it's in your code, consider removing the extern declaration or wrapping it inside `#if !__TVOS__`.
