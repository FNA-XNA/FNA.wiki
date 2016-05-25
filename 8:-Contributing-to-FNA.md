This is a rough guide for contributing to FNA. This should NOT be considered the be-all-end-all rulebook for FNA development, but it contains some basic examples of how the project is written and developed. In general, Rule #0 is simply to use your best judgement based on existing traditions in the code and its libraries.

## Code Style
* Line Endings: Unix newlines ('\n'), NOT Win32 newlines ('\r\n')!
* Tabs: Actual '\t' tabs, NOT SPACES!
* Blank Lines: NO TRAILING SPACE! Blank lines should be, you know, blank.
* Characters per line: ~100. When a line gets too long, start splitting it up into multiple lines. The number should only be considered a maximum value; if you find that you're doing a lot of extensive left-to-right reading rather than top-to-bottom, start splitting the lines up.
* `i++/i--`: Do `i += 1` and `i -= 1` instead unless the increment is genuinely being used to its advantage. If it's that painful to do this, consider `foreach` instead.
* Do NOT use `var`! Use the actual type name!
* `someMethod()` rather than `someMethod ()`, `someArray[x]` rather than `someArray [x]`, etc.
* `(Type) cast` rather than `(Type)cast`.
* Use braces everywhere! I don't care if the if block is one line, braces! Use them!
* Single line comments: `// This code is derp` rather than `//this code is derp`.
* Multi-line comments: Use `/* */` blocks, rather than multiple lines of `//`.

## External Libraries
As noted in the [download documentation](https://github.com/FNA-XNA/FNA/wiki/1:-Download-and-Update-FNA), we use several third-party libraries to support FNA.

A major rule for FNA is that we do NOT fork external libraries! Anything we change must be submitted to upstream, and must be of high enough quality to be merged. FNA's role is solely to reimplement XNA, nothing further. Any issue exhibited by the libraries _must be fixed in the library_ for the benefit of the greater software ecosystem.

The repositories can be found here:

- [SDL2, SDL2_image](http://hg.libsdl.org/)
 - FNA hosts its own staging repository for SDL [here](https://github.com/FNA-XNA/SDL-mirror).
- [OpenAL Soft](https://github.com/kcat/openal-soft)
- [MojoShader](https://hg.icculus.org/icculus/mojoshader/)
 - Ethan hosts his own staging repository for MojoShader [here](https://github.com/flibitijibibo/MojoShader).
- [Ogg, Vorbis, Vorbisfile, Theora](https://www.xiph.org/svn/)
- [TheoraPlay](https://hg.icculus.org/icculus/theoraplay/)
 - Ethan hosts TheoraPlay as part of [TheoraPlay#](https://github.com/flibitijibibo/TheoraPlay-CS).