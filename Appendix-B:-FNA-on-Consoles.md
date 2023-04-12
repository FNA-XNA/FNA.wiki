As of version 18.10, FNA supports deploying to Xbox (via UWP or NativeAOT, currently an NDA'd port) and Nintendo Switch (via NativeAOT, with an NDA'd port). FNA does not have any private branches for each platform; the public master branch of FNA is exactly what is used to ship for these targets. The platform code is contained entirely in SDL.

- [Xbox UWP](#xbox-uwp)
- [Xbox GDK](#xbox-gdk)
- [Nintendo Switch](#nintendo-switch)
- [PlayStation 4](#playstation-4)

***

## Xbox UWP
### Building FNA
Reference FNA.Core when building a UWP-compatible version of your game. Your minimum version will be 10.0.16299.

### Building fnalibs
[SDL](https://github.com/libsdl-org/SDL/), FNA3D, FAudio, and Theorafile all have VisualC-WinRT folders with UWP projects. Compile, grab the DLLs, add them to your project.

### Code Differences
Your code should be able to stay the same except for the Main function. You do not need a XAML app wrapper or whatever it is Microsoft is currently trying to make everyone use:

```
    [STAThread]
    static void Main(string[] args)
#if WINDOWS_UWP
    {
        realArgs = args;
        SDL2.SDL.SDL_SetHint("SDL_WINRT_HANDLE_BACK_BUTTON", "1");
        SDL2.SDL.SDL_main_func mainFunction = FakeMain;
        SDL2.SDL.SDL_WinRTRunApp(mainFunction, IntPtr.Zero);
    }

    static string[] realArgs;
    static int FakeMain(int argc, IntPtr argv)
    {
        RealMain(realArgs);
        return 0;
    }

    static void RealMain(string[] args)
#endif
    {
        // blah blah blah
    }
```

For added robustness, you may want to look at the `SDL_APP_*` events that are unique to platforms like iOS/Android/UWP:

https://wiki.libsdl.org/SDL_EventType

These events can be tracked with [SDL_AddEventWatch](https://wiki.libsdl.org/SDL_AddEventWatch).

### Additional Resources

UWP requires special resources for certain features to work (the mouse, mainly). For C# projects, the process is as follows, from the "Developer Command Prompt":

```
# Assuming your put your SDL2 source folder in lib/...
cd FNA\lib\SDL2\src\main\winrt
rc SDL2-WinRTResources.rc
```

From there, copy `SDL2-WinRTResources.res` into your main project folder and add this by hand to the first `<PropertyGroup>` block in your main csproj (yes, they seriously expect you to do this):

```
<Win32Resource>SDL2-WinRTResources.res</Win32Resource>
```

Visual Studio may ask to install additional components, let it do its thing and then mouse support should be fully functional!

## Xbox GDK
GDK support is now available to ID@Xbox licensees, and will eventually be replacing the UWP target. SDL supports GDK on both PC and Xbox, and FAudio/Theorafile work as-is. FNA3D is currently targeting GDKX via a port of GLon12, which we upstreamed for release in Mesa 23.1. We are currently using NativeAOT as our runtime and also intend to send these changes to upstream dotnet. Developers are encouraged to migrate to this runtime today!

## Nintendo Switch
While there is no special code needed for Nintendo Switch support (100% of the platform code is in SDL and NativeAOT, two separate projects), all consulting and documentation is private, per NDA requirements. If you are a licensed developer, please get access to SDL-switch (search the licensee forums) and then get in touch with flibit on Discord. If you are NOT a licensed developer, you're on your own. None of us are able to get you hooked up, so please only get in touch AFTER you have Switch SDK access.

That said, there are some things you can do to make your game more robust that just-so-happens to make Switch support easier. If you're familiar with the console, none of these should be surprising:

### Window Size Changes
Even if your window is not resizable, operating systems (including Windows!) may forcibly change the window size for a multitude of reasons, and so the graphics device will reset.

Consider the following code:

```
void ApplyVideoSettings(int width, int height, bool fullscreen, bool vsync);
{
    // Update GraphicsDeviceManager...
    graphics.PreferredBackBufferWidth = width;
    graphics.PreferredBackBufferHeight = height;
    graphics.SynchronizeWithVerticalRetrace = vsync;
    graphics.IsFullScreen = fullscreen;

    // Apply!
    graphics.ApplyChanges();

    // A bunch of engine stuff
    menu.ResizeScreen();
    renderer.RecreateRenderTargets();
}
```

This is actually kind of wrong; even in fullscreen mode it is possible for the operating system to affect your window size and break your game. But you don't need to go through a bunch of trouble to support `AllowUserResizing` or anything like that, as XNA internally hooks up `ClientSizeChanged` to `GraphicsDeviceManager.ApplyChanges()`, which should lead to a reset that you can catch with `GraphicsDeviceManager.DeviceReset` events:

```
public MyGame() : base()
{
    graphics = new GraphicsDeviceManager(this);
    graphics.DeviceCreated += OnDeviceCreated;
    graphics.DeviceReset += OnDeviceReset;
}

private void OnDeviceCreated(object sender, EventArgs e)
{
    // A bunch of engine size stuff before Initialize()
}

private void OnDeviceReset(object sender, EventArgs e)
{
    // A bunch of engine stuff
    menu.ResizeScreen();
    renderer.RecreateRenderTargets();
}

void ApplyVideoSettings(int width, int height, bool fullscreen, bool vsync);
{
    // Update GraphicsDeviceManager...
    graphics.PreferredBackBufferWidth = width;
    graphics.PreferredBackBufferHeight = height;
    graphics.SynchronizeWithVerticalRetrace = vsync;
    graphics.IsFullScreen = fullscreen;

    // Apply!
    graphics.ApplyChanges();

    // A bunch of engine stuff used to be here. It's gone now.
}
```

Even if you do not support resizable windows, you need to be prepared for resizes to happen at absolutely any time in your program.

### Filesystem Portability (Again)

Unless you're working with savedata, using `System.IO.File` is highly discouraged. (And even then, savedata was supposed to be done with `Microsoft.Xna.Framework.Storage` in the XBLIG world). If you're loading files with `File.Open` specifically, your game may not even work on PC because the player may have the game installed in a location without write permissions!

To load files, use `TitleContainer.OpenStream` instead. Save data should be handled with `Microsoft.Xna.Framework.Storage`, but if you already have established savedata out in the wild, isolate your filesystem calls as much as possible. Lord knows how many times I've done [this](https://github.com/FNA-XNA/FNA/wiki/4:-FNA-and-Windows-API#environmentspecialfolder) to make Linux savedata not go directly in `$HOME`...

## PlayStation 4

FNA for PlayStation 4 (and 5) is now in progress - the first draft of SDL-playstation was recently finished, with FNA3D support coming up next. FAudio and Theorafile are already working on PlayStation targets! For runtimes we are currently using NativeAOT, with Mono as our fallback plan. We expect to have all of FNA ready by the end of 2023.

If you are a licensee, please get in touch!