[FNA3D](https://github.com/FNA-XNA/FNA3D) is a new graphics library for FNA that will be replacing all of the IGLDevice code that currently exists in FNA. It should be functionally identical, but will improve performance for just about every user (particularly for setups that were depending on the ForceToMainThread work in OpenGLDevice).

To use FNA3D, you will probably want to make a fresh clone of everything, for simplicity:

```
git clone --recursive git://github.com/FNA-XNA/FNA.git -b fna3d
cd FNA/lib/
git clone --recursive git://github.com/FNA-XNA/FNA3D.git
```

While we encourage building FNA3D from source for debugging purposes, you can also download prebuilds [here](http://fna.flibitijibibo.com/archive/fna3d_beta.tar.bz2). Updated iOS/tvOS build scripts can be found [here](https://github.com/TheSpydog/fnalibs-ios-builder/tree/fna3d). NDA project files can be found at their respective repos.

Note that shader support and image I/O are built into FNA3D, so you will no longer need MojoShader.dll or SDL2_image.dll! We're adding a new library but removing two others in the process!

Bugs should be reported in #help at the FNA Discord.

Changes to the wiki are stored [here](https://gist.github.com/flibitijibibo/7f7a567864b2b10db72d7809b90e3e29).

### Changelog

New Features:
- IGLDevice has been replaced with [FNA3D](https://github.com/FNA-XNA/FNA3D), the new graphics library for FNA!
    - Direct3D 11 rendering is now supported
    - Vulkan rendering is now available as an experimental backend
    - Metal is now the default for Apple platforms
    - ModernGL and ThreadedGL have been removed
    - `THREADED_GL` and `DISABLE_THREADING` have been removed
    - MojoShader is now statically linked directly into FNA3D
    - SDL2_image has been replaced with FNA3D_Image, which is built into FNA3D

Modified Features:
- SetStringMarkerEXT is now always present, you no longer need to wrap it in a try block
- The following environment variables have been renamed:
    - `FNA_GRAPHICS_FORCE_GLDEVICE`
    - `FNA_GRAPHICS_MOJOSHADER_PROFILE`
    - `FNA_GRAPHICS_BACKBUFFER_SCALE_NEAREST`
    - `FNA_OPENGL_DISABLE_LATESWAPTEAR`
    - `FNA_OPENGL_WINDOW_DEPTHSTENCILFORMAT`
    - `FNA_OPENGL_FORCE_ES3`
    - `FNA_OPENGL_FORCE_CORE_PROFILE`
    - `FNA_OPENGL_FORCE_COMPATIBILITY_PROFILE`
- The above variables are now under the FNA3D namespace:
    - `FNA3D_FORCE_DRIVER`
    - `FNA3D_MOJOSHADER_PROFILE`
    - `FNA3D_BACKBUFFER_SCALE_NEAREST`
    - `FNA3D_DISABLE_LATESWAPTEAR`
    - `FNA3D_OPENGL_WINDOW_DEPTHSTENCILFORMAT`
    - `FNA3D_OPENGL_FORCE_ES3`
    - `FNA3D_OPENGL_FORCE_CORE_PROFILE`
    - `FNA3D_OPENGL_FORCE_COMPATIBILITY_PROFILE`

Removed Features:
- Removed `WIIU_GAMEPAD` build option