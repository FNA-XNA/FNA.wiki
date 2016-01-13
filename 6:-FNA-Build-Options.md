FNA's implementation of certain features may be configurable at build time - that is, parts of the implementation may be optional depending on how your game works. Additionally, there are ways in which functionality can be changed, potentially to the benefit of your game. These options are noted at the top of each file in the source tree, and the list of current options is as follows:

- [BASIC_PROFILER](#basic_profiler)
- [DISABLE_FAUXBACKBUFFER](#disable_fauxbackbuffer)
- [THREADED_GL](#threaded_gl)
- [DISABLE_THREADING](#disable_threading)
- [VERBOSE_AL_DEBUGGING](#verbose_al_debugging)
- [USE_SCANCODES](#use_scancodes)
- [WIIU_GAMEPAD](#wiiu_gamepad)
- [NO_STREAM_THREAD](#no_stream_thread)

### BASIC_PROFILER
**Affected file: src/Game.cs**
Sometimes you need a really quick way to determine if performance is either CPU- or GPU-bound. For XNA games, the fastest generic way is to just time the Update() and Draw() functions, respectively. This is not to say that each function can only have problems for either the CPU or GPU, but the graph can say a lot about one of the two processes if either is notably slower than the other one.

This option will draw a rectangle on the right side of the screen. The two colors indicate a rough percentage of time spent in both Update() and Draw(). Blue is Update(), Red is Draw(). There may be time spent in other parts of the frame (usually GraphicsDevice.Present if you're faster than the display's refresh rate), but compares to these two functions, the time spent is likely marginal in comparison.

If you want _real_ profile data, use a _real_ profiler!

### DISABLE_FAUXBACKBUFFER
**Affected file: src/Graphics/OpenGLDevice.cs**

If you want to debug GL without the extra FBO in your way, you can use this. Note that we only enable a faux-backbuffer when the window size is not equal to the backbuffer size!

### THREADED_GL
**Affected file: src/Graphics/OpenGLDevice.cs**

Ah, so I see you've run into some issues with threaded GL...

This class is designed to handle rendering coming from multiple threads, but if you're too wreckless with how many threads are calling the GL, this will hang. With THREADED_GL we instead allow you to run threaded rendering using multiple GL contexts. This is more flexible, but much more dangerous.

Basically, if you have to enable this, you should feel very bad.

### DISABLE_THREADING
**Affected file: src/Graphics/OpenGLDevice.cs**

Perhaps you read the above option and thought to yourself: "Wow, only an idiot would need threads for their graphics code!"

For those of you who are particularly well-behaved with your renderer and don't ever call anything on a thread at all, you can enable this define and cut out a _ton_ of garbage generation that's caused by our attempt to force things to the main thread.

Enjoy the boost, you've earned it.

### VERBOSE_AL_DEBUGGING
**Affected file: src/Audio/OpenALDevice.cs**

OpenAL does not have a function similar to ARB_debug_output. Because of this, we only have alGetError to debug. In DEBUG, we call this once per frame.

If you enable this define, we call this after every single AL operation, and throw an Exception when any errors show up. This makes finding problems a lot easier, but calling alGetError so often can slow things down.

### USE_SCANCODES
**Affected file: src/SDL2/SDL2_GamePlatform.cs**

XNA Keys are based on keycodes, rather than scancodes.

With SDL2 you can actually pick between SDL_Keycode and SDL_Scancode, but scancodes will not be accurate to XNA4. The benefit is that scancodes will essentially ignore "foreign" keyboard layouts, making default keyboard layouts work out of the box everywhere (unless the actual symbol for the keys matters in your game).

At the same time, the TextInputEXT extension will still read the actual chars correctly, so you can (mostly) have your cake and eat it too if you don't care about your bindings menu not making a lot of sense on foreign layouts.

### WIIU_GAMEPAD
**Affected file: src/Graphics/GraphicsDevice.cs**

This is something flibit added for himself, because he is a complete goof.

You should NEVER enable this in your shipping build.

Let your hacker customers self-build FNA, they'll know what to do.

### NO_STREAM_THREAD
**Affected file: src/Media/Xiph/Song.cs**

We use a thread to stream Songs specifically, because if the game hangs, the Song needs to keep playing, as Windows Media Player would in XNA4.

If you know that won't happen and want to cut out a thread, or you want to use this with XNA4 somehow, you can uncomment this define.