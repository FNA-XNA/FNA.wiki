FNA will check for certain environment variables to perform certain tasks in a non-default manner. For the most part these are meant to be used by both developers and customers, but there are also cases where we use environment variables as a means of working around a specific problem without requiring a build-time option/configuration.

- [FNA_AUDIO_DEVICE_NAME](#fna_audio_device_name)
- [FNA_AUDIO_DISABLE_SOUND](#fna_audio_disable_sound)
- [FNA_GRAPHICS_ENABLE_HIGHDPI](#fna_graphics_enable_highdpi)
- [FNA_KEYBOARD_USE_SCANCODES](#fna_keyboard_use_scancodes)
- [FNA_GAMEPAD_NUM_GAMEPADS](#fna_gamepad_num_gamepads)
- [FNA_SONG_DISABLE_THREADS](#fna_song_disable_threads)
- [FNA_WORKAROUND_WINDOW_RESIZABLE](#fna_workaround_window_resizable)
- [FNA_WORKAROUND_INVERT_YAXIS](#fna_workaround_invert_yaxis)
- [FNA_OPENGL_FORCE_CORE_PROFILE](#fna_opengl_force_core_profile)
- [FNA_OPENGL_FORCE_ES2](#fna_opengl_force_es2)

### FNA_AUDIO_DEVICE_NAME
This is an environment variable that can be used to select an audio device other than the default as determined by FNA's sound backend. For example, this name might be something like "SB X-Fi Analog Stereo" for OpenAL Soft on Linux. Simply set this variable to the appropriate device name before running/initializing the game and FNA will use that device for audio contexts.

### FNA_AUDIO_DISABLE_SOUND
XNA4's behavior upon not finding any audio devices is to throw a `NoAudioHardwareException` when the game attempts to use the Audio namespace. While we follow this behavior in FNA, there are certain cases where having no sound may be your only option. Ideally this would be handled in the game engine, but in case of emergency, you can use this to run a NullDevice that tries to no-op as much as possible. This device's behavior is undefined, however, so use with caution!

Additionally, you may wish to use this environment variable if you intend to use a sound engine other than the XNA Audio/Media namespaces, such as Wwise, FMOD, etc.

To use the NullDevice for sound, run this line somewhere before initializing your Game:

`Environment.SetEnvironmentVariable("FNA_AUDIO_DISABLE_SOUND", "1");`

### FNA_GRAPHICS_ENABLE_HIGHDPI
While many modern displays are capable of much higher DPIs (such as "Retina" displays on macOS), XNA does not have any mechanism for supporting high-DPI rendering.

While it is possible for us to create windows with high-DPI drawing space, we cannot fully automate the GL side of things, because XNA has a habit of coupling the window size with the GraphicsDevice backbuffer size. For both FNA and the application using FNA, it's easier to simply say "we've made the window, now you're on your own."

Enabling this feature is as simple as setting this before creating your Game:

`Environment.SetEnvironmentVariable("FNA_GRAPHICS_ENABLE_HIGHDPI", "1");`

After calling your Game constructor, you can then check to see if high-DPI creation was successful:

`Settings.HighDPI = Environment.GetEnvironmentVariable("FNA_GRAPHICS_ENABLE_HIGHDPI") == "1";`

The tricky part is then adding an extra GraphicsDevice reset to use a properly-sized backbuffer _after_ calling ApplyChanges, so that the window size is correct while having the correct backbuffer size:

```
void ApplyVideoSettings(int width, int height, bool fullscreen)
{
    graphicsDeviceManager.PreferredBackBufferWidth = width;
    graphicsDeviceManager.PreferredBackBufferHeight = height;
    graphicsDeviceManager.IsFullScreen = fullscreen;
    graphicsDeviceManager.ApplyChanges();

    if (Settings.HighDPI && graphicsDeviceManager.IsFullScreen)
    {
        // FNA's faux-backbuffer will handle the fullscreen case!
        PresentationParameters pp = graphicsDeviceManager.GraphicsDevice.PresentationParameters.Clone();
        pp.BackBufferWidth = width * 2;
        pp.BackBufferHeight = height * 2;
        graphicsDeviceManager.GraphicsDevice.Reset(pp);
    }
}
```

After that, high DPI should fully function in windowed and fullscreen modes. Be sure that your RenderTargets and Viewports match the backbuffer size and NOT the window size!

### FNA_KEYBOARD_USE_SCANCODES
XNA keys are based on keycodes, rather than scancodes.

With SDL2, for example, you can actually pick between SDL_Keycode and SDL_Scancode, but scancodes will not be accurate to XNA4. The benefit is that scancodes will ignore "foreign" keyboard layouts, making default keyboard layouts work out of the box everywhere (unless the actual symbol for the keys matters in your game).

While FNA provides the [GetKeyFromScancodeEXT](https://github.com/FNA-XNA/FNA/wiki/5:-FNA-Extensions#getkeyfromscancodeext) extension and developers are encouraged to use it, this is not a required function and users may benefit from this environment variable in the event that layouts are not checked in-game.

In either case, [TextInputEXT](https://github.com/FNA-XNA/FNA/wiki/5:-FNA-Extensions#textinputext) will still read the actual chars correctly, so you can (mostly) have your cake and eat it too if you don't care about your bindings menu not making a lot of sense on foreign layouts.

To use scancodes instead of keycodes, set this variable to "1" before starting the game.

### FNA_GAMEPAD_NUM_GAMEPADS
XNA4 supports four controllers, per XInput's limitations. However, SDL2 gives us the ability to support more controllers when available. You can either edit PlayerIndex.cs to add more index names and thus hardcode a different default value, or you can set this environment variable on/before program startup to set a controller count without modifying FNA.

### FNA_SONG_DISABLE_THREADS
We use a thread to stream Songs specifically, because if the game hangs, the Song needs to keep playing, as Windows Media Player would in XNA4.

If you know that won't happen and want to cut out a thread, simply set this to "1" on startup.

### FNA_WORKAROUND_WINDOW_RESIZABLE
SDL2 does not provide a means of enabling/disabling window resizability after the window has been created, so we check for this variable before window creation to determine whether or not to create the window with the SDL_WINDOW_RESIZABLE flag. Note that this still does not allow toggling AllowUserResizing!

**UPDATE:** As of June 2016 we now have code to make AllowUserResizing work, but you MUST use the fnalibs.tar.bz2 version of SDL2! When SDL 2.0.5 is released and the relevant code is merged, this variable will be removed.

To make your FNA window resizable, simply add this line before initializing your Game:

`Environment.SetEnvironmentVariable("FNA_WORKAROUND_WINDOW_RESIZABLE", "1");`

### FNA_WORKAROUND_INVERT_YAXIS
SDL_GameController does not provide a method of inverting controller inputs, which can make compatibility with certain hardware (read: Nintendo controllers) more difficult than it should be. This environment variable allows users to invert the Y axis value for the left/right stick values on FNA's end. Simply set this variable to "1" and all controllers will have their Y axes inverted.

A mailing list thread for this SDL issue can be found [here](http://lists.libsdl.org/pipermail/sdl-libsdl.org/2015-May/000410.html).

### FNA_OPENGL_FORCE_CORE_PROFILE
FNA currently aims for OpenGL 2.1 with a handful of ARB extensions for features like multisampling, hardware instancing, and so on. However, we are also capable of targeting the OpenGL 3.2 Core Profile, with a small handful of mostly-harmless changes. Some graphics debugging tools may require this profile, so enable this if you would like to force-enable it. Note that this is probably useless in every other situation.

### FNA_OPENGL_FORCE_ES2
FNA currently does not have support for OpenGL ES. However, we have provided a basis for porting FNA's OpenGL renderer to ES, and those that would like to try to port to ES platforms (ANGLE, Emscripten, Android, etc.) without having to deploy to those platforms can force enabling an ES context on desktop platforms. More information about this can be found [here](https://plus.google.com/+flibitijibibo/posts/A4MWDGYdCtn).