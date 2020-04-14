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