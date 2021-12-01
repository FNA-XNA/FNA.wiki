As of version 21.08, FNA has experimental support for .NET 5+.

If you choose to target this runtime, then aside from [the small list of features](https://docs.microsoft.com/en-us/dotnet/core/porting/net-framework-tech-unavailable) not supported by CoreCLR, all of your game code should remain exactly the same as it is on .NET Framework and Mono. However, the process of building and deploying applications is substantially different, so please read our instructions thoroughly when setting up your development environment and/or publishing builds.

Additionally, FNA now has support for [NativeAOT](https://github.com/dotnet/runtimelab/blob/feature/NativeAOT/README.md), an experimental .NET toolchain which allows you to build your game into an ahead-of-time compiled native executable. Despite its experimental and officially-unsupported status, NativeAOT works surprisingly well, and has been used to ship several commercial games.

* [.NET 5+](#net-5)
* [NativeAOT](#nativeaot)

***
# .NET 5+

## When Developing...
Create a new .csproj targeting the .NET 5 runtime and add a project reference to FNA.Core.csproj. After that, the dotnet build/run CLI should "just work". The only requirement is that your fnalibs must be discoverable by the runtime.
* **Windows:** Place the x64 fnalibs in the output directory next to your project's dll.
* **MacOS:** Place the osx fnalibs in `/usr/local/lib`.
* **Linux:** Place the lib64 fnalibs in your LD_LIBRARY_PATH (e.g. `/usr/local/lib64/`).

## When Publishing...
`dotnet publish -r <win-x64/linux-x64/osx-64> -c Release` will produce the executable package, but each platform has different requirements for where the fnalibs must be placed.
* **Windows:** Place the x64 fnalibs in the `publish` directory alongside your executable.
* **MacOS:** Place the osx fnalibs in the `publish` directory alongside your executable. Then use `install_name_tool -add_rpath @executable_path <your_app_executable_name>` to force the application to first look in the executable directory for the fnalibs, instead of `/usr/local/lib`.
* **Linux:** Place the lib64 fnalibs in the `publish` directory, in a sub-directory called `netcoredeps`.

## Single-File Applications
The above steps for publishing will produce a `publish` directory with an absolutely enormous amount of DLLs. If you want to build a single-file executable instead, just add this to a property group in your .csproj:
```
<PublishSingleFile>true</PublishSingleFile>
```
However, if you do this, we request that you make an exception for FNA.dll so that it is not bundled into the exe like the rest of the app. This is not required, but it is beneficial for both end users and FNA developers, since it allows for dynamically swapping out the FNA.dll in the game's files (for debugging, modding, etc.).

You can prevent FNA.dll from being bundled by changing the FNA ProjectReference in your game's .csproj to the following:
```
  <ItemGroup>
    <ProjectReference Include="path/to/FNA.Core.csproj">
      <ExcludeFromSingleFile>true</ExcludeFromSingleFile>
    </ProjectReference>
  </ItemGroup>
```

On a similar note, please do not bundle the native fnalibs into the single-file executable, for the same reasons. (Don't worry, this will not happen unless you go out of your way to explicitly include them in the project.)

***

# NativeAOT

## Project Setup

To get started, please read through the [official NativeAOT documentation](https://github.com/dotnet/runtimelab/blob/feature/NativeAOT/docs/using-nativeaot/compiling.md#compiling-with-native-aot). Install the prerequisites listed for your OS, and create the nuget.config file as instructed.

To make your .csproj compatible with NativeAOT, add the following:
```
  <ItemGroup>
    <PackageReference Include="Microsoft.DotNet.ILCompiler" Version="6.0.0-*" />
  </ItemGroup>

  <ItemGroup>
    <RdXmlFile Include="rd.xml" />
  </ItemGroup>

  <ItemGroup Condition="'$(OS)' != 'Windows_NT'">
    <NativeLibrary Include="-lSDL2" />
    <NativeLibrary Include="-lFNA3D" />
    <NativeLibrary Include="-lFAudio" />
    <NativeLibrary Include="-ltheorafile" />
  </ItemGroup>

  <ItemGroup Condition="'$(OS)' == 'Windows_NT'">
    <NativeLibrary Include="SDL2.lib" />
    <NativeLibrary Include="FNA3D.lib" />
    <NativeLibrary Include="FAudio.lib" />
    <NativeLibrary Include="libtheorafile.lib" />
  </ItemGroup>

  <ItemGroup>
    <DirectPInvokeList Include="SDLApis.txt" />
    <DirectPInvoke Include="FNA3D" />
    <DirectPInvoke Include="FAudio" />
    <DirectPInvoke Include="libtheorafile" />
  </ItemGroup>
```

You will also need to add two more files to your project directory: rd.xml and SDLApis.txt. These will be explained in the next sections.

## AOT Type Preservation

The rd.xml file informs the compiler of any types it should preserve during the linking stage. This is most often used to preserve types that are only accessed via reflection. You can read [the official doc page](https://github.com/dotnet/runtimelab/blob/feature/NativeAOT/docs/using-nativeaot/rd-xml-format.md) to learn more about it, but here's an example of what rd.xml might look like for a game that uses ContentReader to load a couple of generic types:

```
<Directives>
    <Application>
        <Assembly Name="FNA">
          <Type Name="Microsoft.Xna.Framework.Content.ListReader`1[[System.Char,mscorlib]]" Dynamic="Required All" />
          <Type Name="Microsoft.Xna.Framework.Content.ArrayReader`1[[Microsoft.Xna.Framework.Vector3,FNA]]" Dynamic="Required All" />
        </Assembly>
        <Assembly Name="mscorlib" />
    </Application>
</Directives>
```

## Native Libraries

Even though we're AOT-compiling the project, we still recommend dynamically linking the native libraries rather than statically linking them. Note that this does _not_ mean dynamic loading; the NativeLibrary and DirectPInvoke items in the .csproj ensure that native calls are inlined directly into the executable, rather than requiring a `dlopen` call to load the library at runtime. This is more performant and reliable than the standard .NET PInvoke system, and is only possible with AOT.

FNA3D, FAudio, and Theorafile can be linked in their entirety, but SDL2 is a special case, since some of its public APIs that are only available on particular platforms. In order to ensure we don't link with any platform-specific SDL APIs, we have written [a small program](https://gist.github.com/flibitijibibo/ff5b81326573fb60ced8ed93b6d75485) that automatically generates a list of all cross-platform functions. The NativeAOT toolchain will consume this and only link the functions listed.

If you don't want to run the program yourself, you can just download the latest list that we've generated from here: [SDLApis.txt](https://gist.github.com/TheSpydog/53ce4216a1ed5455dbb99d25ed2c6c6c). Then place the file in the same directory as the .csproj.

Finally, to actually link the fnalibs, follow these platform-specific instructions:

* **Windows:**
  * Download the MSVC development build of SDL2, then use it to build the other libraries from source.
  * Grab the .lib files from SDL2, FNA3D, FAudio, and Theorafile and place them in your app's .csproj directory.
  * Build the application.
  * Copy the contents of `fnalibs/x64` into the generated output directory.
* **MacOS:**
  * Build SDL2 from source or install the SDL2 development package from a package manager, then use it to build the other libraries from source.
  * Copy the resulting \*.dylib files from SDL2, FNA3D, FAudio, and Theorafile into `/usr/local/lib`.
  * Build the application.
  * Copy the contents of `fnalibs/osx` into the generated output directory.
  * Finally, to ensure your application uses the correct search path for SDL2, use `install_name_tool -change /usr/local/lib/libSDL2-2.0.0.dylib @rpath/libSDL2-2.0.0.dylib <my-app-name>`.
* **Linux:**
  * NOTE: For maximum compatibility, we recommend you build using a distro with a low glibc version, like CentOS 7.
  * Build SDL2 from source or install the SDL2 development package from a package manager, then use it to build FNA3D, FAudio, and Theorafile from source.
  * Copy all the resulting \*.so files into your LD_LIBRARY_PATH (e.g. `/usr/local/lib64`). Make sure the symversioning is preserved during the copy!
  * Build the application.
  * Copy the contents of `fnalibs/lib64` into the generated output directory.