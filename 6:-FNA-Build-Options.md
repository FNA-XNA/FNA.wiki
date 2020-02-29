FNA's implementation of certain features may be configurable at build time - that is, parts of the implementation may be optional depending on how your game works. Additionally, there are ways in which functionality can be changed, potentially to the benefit of your game. To enable these options, create a file next to your .sln file called `FNA.Settings.props`, which will look something like this:

```
<?xml version="1.0" encoding="utf-8"?>
<Project DefaultTargets="Build" ToolsVersion="4.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
        <PropertyGroup>
                <DefineConstants>DISABLE_THREADING;$(DefineConstants)</DefineConstants>
        </PropertyGroup>
</Project>
```

The supported build options are listed below!

- [THREADED_GL](#threaded_gl)
- [DISABLE_THREADING](#disable_threading)
- [VERBOSE_PIPELINECACHE](#verbose_pipelinecache)
- [CASE_SENSITIVITY_HACK](#case_sensitivity_hack)
- [WIIU_GAMEPAD](#wiiu_gamepad)

### THREADED_GL
**Affected file: src/FNAPlatform/OpenGLDevice.cs**

Ah, so I see you've run into some issues with threaded GL...

This class is designed to handle rendering coming from multiple threads, but if you're too wreckless with how many threads are calling the GL, this will hang. With THREADED_GL we instead allow you to run threaded rendering using multiple GL contexts. This is more flexible, but much more dangerous.

Basically, if you have to enable this, you should feel very bad.

### DISABLE_THREADING
**Affected file: src/FNAPlatform/OpenGLDevice.cs**

Perhaps you read the above option and thought to yourself: "Wow, only an idiot would need threads for their graphics code!"

For those of you who are particularly well-behaved with your renderer and don't ever call anything on a thread at all, you can enable this define and cut out a _ton_ of garbage generation that's caused by our attempt to force things to the main thread.

Enjoy the boost, you've earned it.

### VERBOSE_PIPELINECACHE
**Affected file: src/Graphics/PipelineCache.cs**

If you want to debug the PipelineCache to make sure it's interpreting your Effects' render state changes properly, you can enable this and get a bunch of messages logged to FNALoggerEXT.

### CASE_SENSITIVITY_HACK
**Affected file: src/TitleContainer.cs**

On Linux, the file system is case sensitive. This means that unless you really focused on it, there's a good chance that your filenames are not actually accurate! The result: File/DirectoryNotFound.

This is a quick alternative to MONO_IOMAP=all, but the point is that you should NOT depend on either of these two things. PLEASE fix your paths!

### WIIU_GAMEPAD
**Affected file: src/Graphics/GraphicsDevice.cs**

This is something flibit added for himself, because he is a complete goof.

You should NEVER enable this in your shipping build.

Let your hacker customers self-build FNA, they'll know what to do.