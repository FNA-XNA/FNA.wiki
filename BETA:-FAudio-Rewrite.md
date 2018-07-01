# FNA, Meet FAudio
We are currently in the process of rewriting the FNA subsystem to use FAudio, a new XAudio/XACT reimplementation written entirely in native code as a separate library from FNA. As of FNA 18.07 this rewrite is now in beta, and we are expecting to ship it officially in FNA 18.10.

This is a very large rewrite, with over 30,000 lines of changes, one new library, and two removed libraries all in a single change. It is extremely important that this be tested before release.

# Downloading the FAudio Branch
To download the rewrite, clone a fresh FNA repo with the `fact` branch checked out:

```
git clone --recursive git://github.com/FNA-XNA/FNA.git -b fact
```

This downloads all of the new code, including the FAudio source.

# Building the FAudio Branch
FNA should build exactly as it did before. The new part is FAudio - this will be provided in fnalibs when it's finished, but for now you need to compile from source. You will find FAudio in `lib/FAudio/` within the FNA repo.

Linux/macOS users can simply type `make` and have it build (provided SDL2 is installed on the system), and VS users can refer to these folders:

[Windows](https://github.com/flibitijibibo/FACT/tree/master/visualc)

[Xbox One](https://github.com/flibitijibibo/FACT/tree/master/visualc-winrt)

Be sure to build with debug symbols and enable native debugging in your project settings!

# It Broke!
Reports should be sent to this thread:

https://github.com/FNA-XNA/FNA/issues/90