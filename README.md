# Magical 8bit Plug 2
By Yokemura @ [YMCK](http://ymck.net/)

Magical 8bit Plug is a software synthesizer to generate the tones like the old 8bit game consoles.

Naming "2" of course means there was the first version, but the code base of it is already obsolate and hard to maintain, so this version is developed from scratch with only very little code snippet brought from the previous version.

Upon rewriting from scratch I set the base to [JUCE](https://juce.com/). Thanks to this awesome framework I was able to build it fast and able to add more functionality than the previous version.



# Getting Started

To build from the source:

- Install CMake 3.22 or newer and a native C++ development environment, such as Xcode, Visual Studio, GCC, or Clang.
- Get the JUCE submodule: `git submodule update --init --recursive`
- Configure the project: `cmake -S . -B Builds -DCMAKE_BUILD_TYPE=Release`
- Build the project: `cmake --build Builds --config Release`

The build output is in `Builds/Magical8bitPlug2_artefacts/Release`.

GitHub Actions builds VST3 and Standalone packages for Linux, macOS, and Windows. The macOS package also contains AU. A tag that starts with `v`, such as `v1.1.0`, creates a GitHub Release with all three packages.

# License

This software is released under GPL v3 license.

This project uses JUCE 7.0.12 under the GPLv3 option.

See [LICENSE](./LICENSE) for details.

# Donation

You can support developing Magical 8bit Plug not only by the contribution of source code but by the donation as well. We really appreciate your support.

You can make donation from [this page](http://ymck.net/app/magical-8bit-plug-en/) ([日本語](http://ymck.net/app/magical-8bit-plug))
