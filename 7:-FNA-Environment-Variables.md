FNA will check for certain environment variables to perform certain tasks in a non-default manner. For the most part these are meant to be used by both developers and customers, but there are also cases where we use environment variables as a means of working around a specific problem without requiring a build-time option/configuration.

- [FNA_AUDIO_DEVICE_NAME](#fna_audio_device_name)
- [FNA_AUDIO_DISABLE_SOUND](#fna_audio_disable_sound)
- [FNA_GRAPHICS_ENABLE_HIGHDPI](#fna_graphics_enable_highdpi)
- [FNA_KEYBOARD_USE_SCANCODES](#fna_keyboard_use_scancodes)
- [FNA_GAMEPAD_NUM_GAMEPADS](#fna_gamepad_num_gamepads)
- [FNA_SONG_DISABLE_THREADS](#fna_song_disable_threads)
- [FNA_WORKAROUND_INVERT_YAXIS](#fna_workaround_invert_yaxis)
- [FNA_OPENGL_DISABLE_LATESWAPTEAR](#fna_opengl_disable_lateswaptear)
- [FNA_OPENGL_BACKBUFFER_SCALE_NEAREST](#fna_opengl_backbuffer_scale_nearest)
- [FNA_OPENGL_FORCE_CORE_PROFILE](#fna_opengl_force_core_profile)
- [FNA_OPENGL_FORCE_ES3](#fna_opengl_force_es3)

### FNA_AUDIO_DEVICE_NAME
This is an environment variable that can be used to select an audio device other than the default as determined by FNA's sound backend. For example, this name might be something like "SB X-Fi Analog Stereo" for OpenAL Soft on Linux. Simply set this variable to the appropriate device name before running/initializing the game and FNA will use that device for audio contexts.

### FNA_AUDIO_DISABLE_SOUND
XNA4's behavior upon not finding any audio devices is to throw a `NoAudioHardwareException` when the game attempts to use the Audio namespace. While we follow this behavior in FNA, there are certain cases where having no sound may be your only option. Ideally this would be handled in the game engine, but in case of emergency, you can use this to run a NullDevice that tries to no-op as much as possible. This device's behavior is undefined, however, so use with caution!

Additionally, you may wish to use this environment variable if you intend to use a sound engine other than the XNA Audio/Media namespaces, such as Wwise, FMOD, etc.

To use the NullDevice for sound, run this line somewhere before initializing your Game:

`Environment.SetEnvironmentVariable("FNA_AUDIO_DISABLE_SOUND", "1");`

### FNA_GRAPHICS_ENABLE_HIGHDPI
While many modern displays are capable of much higher DPIs (such as "Retina" displays on macOS), XNA does not have any mechanism for supporting high-DPI rendering.

Enabling this feature is as simple as setting this before creating your Game:

`Environment.SetEnvironmentVariable("FNA_GRAPHICS_ENABLE_HIGHDPI", "1");`

After calling your Game constructor, you can then check to see if high-DPI creation was successful:

`Settings.HighDPI = Environment.GetEnvironmentVariable("FNA_GRAPHICS_ENABLE_HIGHDPI") == "1";`

While it is possible for us to create windows with high-DPI drawing space, we cannot guarantee that it will be available at all times. Worse, we can only acquire this feature on startup, so toggling high-DPI mode will require restarting your game.

When this is enabled, the drawable size will take priority over the window size. So, when running at 1920x1080 in windowed mode, the _drawable_ size will be 1920x1080, but the _window_ size will be 960x540. This allows users to set the game resolution to the maximum resolution allowed by the OS while having the appropriate window size.

In fullscreen mode we will continue to run at the desktop resolution with a faux-backbuffer for non-native resolutions, but in high-DPI mode the native resolution will now be the _actual_ native resolution rather than the _simulated_ resolution.

As always, be sure that your RenderTargets and Viewports match the backbuffer size and NOT the window size!

Lastly, when packaging for macOS, be sure this is in your app bundle's Info.plist:
```
	<key>NSHighResolutionCapable</key>
	<string>True</string>
```

### FNA_KEYBOARD_USE_SCANCODES
XNA keys are based on keycodes, rather than scancodes.

With SDL2, for example, you can actually pick between SDL_Keycode and SDL_Scancode, but scancodes will not be accurate to XNA4. The benefit is that scancodes will ignore "foreign" keyboard layouts, making default keyboard layouts work out of the box everywhere (unless the actual symbol for the keys matters in your game).

While FNA provides the [GetKeyFromScancodeEXT](https://github.com/FNA-XNA/FNA/wiki/5:-FNA-Extensions#getkeyfromscancodeext) extension and developers are encouraged to use it, this is not a required function and users may benefit from this environment variable in the event that layouts are not checked in-game.

In either case, [TextInputEXT](https://github.com/FNA-XNA/FNA/wiki/5:-FNA-Extensions#textinputext) will still read the actual chars correctly, so you can (mostly) have your cake and eat it too if you don't care about your bindings menu not making a lot of sense on foreign layouts.

To use scancodes instead of keycodes, set this variable to "1" before starting the game.

### FNA_GAMEPAD_NUM_GAMEPADS
XNA4 supports four controllers, per XInput's limitations. However, SDL2 gives us the ability to support more controllers when available. You can set this environment variable on/before program startup to set a controller count without modifying FNA:

`Environment.SetEnvironmentVariable("FNA_GAMEPAD_NUM_GAMEPADS", "8");`

### FNA_SONG_DISABLE_THREADS
We use a thread to stream Songs specifically, because if the game hangs, the Song needs to keep playing, as Windows Media Player would in XNA4.

If you know that won't happen and want to cut out a thread, simply set this to "1" on startup.

### FNA_WORKAROUND_INVERT_YAXIS
As of SDL 2.0.5, SDL_GameController does not provide a method of inverting controller inputs, which can make compatibility with certain hardware (read: Nintendo controllers) more difficult than it should be. This environment variable allows users to invert the Y axis value for the left/right stick values on FNA's end. Simply set this variable to "1" and all controllers will have their Y axes inverted.

*UPDATE:* As of December 2016, input inversion is now available in SDL. When SDL 2.0.6 is released, this will be removed.

### FNA_OPENGL_DISABLE_LATESWAPTEAR
By default FNA attempts to use [EXT_swap_control_tear](https://www.khronos.org/registry/OpenGL/extensions/EXT/GLX_EXT_swap_control_tear.txt) VSync to improve performance when games temporarily perform below the display's refresh rate. Some may prefer traditional VSync, however, and some games may actually require it (FMV games, for example). Additionally, some graphics drivers (read: AMD Windows) will lie about supporting EXT_swap_control_tear and crash on startup as a result.

To fall back to traditional VSync, set this variable to "1" on startup or before calling ApplyChanges.

### FNA_OPENGL_BACKBUFFER_SCALE_NEAREST
When using the faux-backbuffer, we use a linear filter to blit to the window's backbuffer. However, some games may prefer to use a point/nearest-neighbor filter to scale in specific scenarios (such as pixel art games running in multiples of the desktop resolution). To use that filter instead, set this variable to "1" before running the game.

### FNA_OPENGL_FORCE_CORE_PROFILE
FNA currently aims for OpenGL 2.1 with a handful of ARB extensions for features like multisampling, hardware instancing, and so on. However, we are also capable of targeting the OpenGL 3.2 Core Profile, with a small handful of mostly-harmless changes. [RenderDoc](https://renderdoc.org/) requires this to capture frames; set this variable to "1" in the capture GUI before launching to successfully capture frames.

While this does enable Core Profile features, note that we still do what your engine tells us to do. For example, even though client-side vertex/index data is forbidden, we still still attempt to render as such, and ARB_debug_output as well as the RenderDoc capturing system will throw errors (and possibly crash) because you are not using buffer objects.

Note that this is probably useless in every situation other than accommodating graphics debuggers.

### FNA_OPENGL_FORCE_ES3
FNA currently has unofficial support for OpenGL ES 3.0. Currently it is only known to work with Google's ANGLE project (D3D11 only) and, to some extent, some Android hardware. In addition to those looking to add Direct3D support to their game, this may also be useful to those that would like to try to port to new ES platforms (WebAssembly, Android, iOS, etc.). Simply set this to "1" on startup and an ES context will be used instead of a desktop context.