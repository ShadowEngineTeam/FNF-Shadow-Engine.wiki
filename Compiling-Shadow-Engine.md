This page explains how to build Shadow Engine from its source code. If you only want to play or make mods, you don't need any of this: download a build instead.

> The first build is slow. It compiles the game, FFmpeg and Lime from scratch, so expect to wait a while, especially on an older PC. Later builds only compile what changed.

# 1. Install the tools

You need these on every system:

- [Git](https://git-scm.com/downloads)
- [Haxe 4.3.7](https://haxe.org/download/version/4.3.7/)
- [NASM](https://www.nasm.us), only for x86 builds (most PCs). It must be in your `PATH`. Without it the game still builds, but videos play much slower.

Then install what your target needs:

<details>
<summary><strong>Windows</strong></summary>

Install [Visual Studio](https://visualstudio.microsoft.com/downloads/) 2022 or newer, or its Build Tools, with the **Desktop development with C++** workload.

To build for Windows on ARM, also add the ARM64 build tools in the "Individual components" tab.

</details>

<details>
<summary><strong>Linux</strong></summary>

Our own builds use Ubuntu 22.04 with Clang 23 from [apt.llvm.org](https://apt.llvm.org). On Ubuntu or Debian, once Clang is installed:

```bash
sudo apt install lld-23 gcc-12 g++-12 nasm libvlc-dev libvlccore-dev libdrm-dev libgl1-mesa-dev libglu1-mesa-dev libpulse-dev libasound2-dev libx11-dev libxext-dev libxi-dev libxrandr-dev libxinerama-dev libxcursor-dev libxss-dev libpng-dev libturbojpeg-dev libuv1-dev libvorbis-dev libdbus-1-dev libpipewire-0.3-dev libudev-dev libwayland-dev libxkbcommon-dev libegl1-mesa-dev libgles2-mesa-dev libdecor-0-dev libjack-dev
```

Tell the build to use Clang, in the same terminal you build from:

```bash
export CC=clang-23 CXX=clang++-23 HXCPP_USE_LD=lld-23
```

Other distros have the same libraries under slightly different names.

</details>

<details>
<summary><strong>macOS and iOS</strong></summary>

Install Xcode from the App Store and open it once, so it can finish setting itself up. iOS builds only work on a Mac.

</details>

<details>
<summary><strong>Android</strong></summary>

Install these:

- The Android SDK (it comes with [Android Studio](https://developer.android.com/studio))
- Android NDK r30
- [JDK 25](https://adoptium.net)

You tell Lime where they are in step 3.

</details>

<details>
<summary><strong>Web</strong></summary>

Install [Emscripten](https://emscripten.org/docs/getting_started/downloads.html) 7.0.1 and set the `EMSDK` environment variable to its folder.

</details>

# 2. Get the source code

```bash
git clone --recurse-submodules https://github.com/ShadowEngineTeam/FNF-Shadow-Engine
cd FNF-Shadow-Engine
```

If you already cloned it without the submodules, run `git submodule update --init`. The game's assets are in one of them.

# 3. Install the libraries

Run these inside the `FNF-Shadow-Engine` folder. If you have never used haxelib before, run `haxelib setup` first and accept the folder it suggests.

```bash
haxelib git hmm https://github.com/ShadowEngineTeam/hmm --skip-dependencies
haxelib run hmm install
```

This puts the exact versions we use into a `.haxelib` folder inside the project, so it doesn't touch your other Haxe projects.

**Android only:** tell Lime where the tools are, with your own paths:

```bash
haxelib run lime config ANDROID_SDK "path/to/sdk"
haxelib run lime config ANDROID_NDK_ROOT "path/to/ndk"
haxelib run lime config JAVA_HOME "path/to/jdk"
haxelib run lime config ANDROID_SETUP true
```

# 4. Build Lime

Lime is the library that draws the game, plays sound and reads input. Its C++ part doesn't come ready-made, so build it once for each platform:

| Target | Command |
|---|---|
| Windows | `haxelib run lime rebuild windows -64 -release` |
| Linux | `haxelib run lime rebuild linux -64 -release` |
| macOS | `haxelib run lime rebuild mac -release` |
| Android | `haxelib run lime rebuild android -ONLY_ARM64 -release` |
| iOS | `haxelib run lime rebuild ios -release` |
| iOS simulator | `haxelib run lime rebuild ios -simulator -release` |
| Web | `haxelib run lime rebuild webassembly -release` |

The architecture must match the one you build the game for: use `-32`, `-arm64` or `-armv7` here too if you do in the next step.

You can add your own options, for example `-D HXCPP_LTO_THIN` (`-D HXCPP_OPTIMIZE_LINK` with Visual Studio) for the extra optimization our own builds use. Building the game never changes the library you made here.

# 5. Build the game

| Target | Command | Where the game ends up |
|---|---|---|
| Windows | `haxelib run lime build windows -D BC` | `export/release/windows/bin` |
| Linux | `haxelib run lime build linux -D BC` | `export/release/linux/bin` |
| macOS | `haxelib run lime build mac -D BC` | `export/release/macos/bin` |
| Android | `haxelib run lime build android -ONLY_ARM64 -D ASTC` | `export/release/android/bin/app/build/outputs/apk/release` |
| iOS | `haxelib run lime build ios -D ASTC` | `export/release/ios/build` |
| Web | `haxelib run lime build webassembly -D PNG` | `export/release/webassembly/bin` |

Use `test` instead of `build` to also start the game when it's done.

**`-D BC`, `-D ASTC` or `-D PNG`** picks which textures go into the game. Use `BC` for Macs and for PCs with an x86 processor, `ASTC` for phones and for Windows or Linux on ARM, and `PNG` for the web.

## Useful options

| Option | What it does |
|---|---|
| `-debug` | Debug build, in `export/debug` |
| `-final` | Fully optimized build, like our releases. Takes longer |
| `-32`, `-64`, `-arm64`, `-armv7` | Builds for another processor type |
| `-D NO_FEATURE_VIDEOS` | Leaves a feature out |

You can leave out other features the same way: `NO_FEATURE_LUA`, `NO_FEATURE_HSCRIPT`, `NO_FEATURE_MODS`, `NO_FEATURE_DISCORD_RPC` and so on. The full list is at the top of [project.hxp](https://github.com/ShadowEngineTeam/FNF-Shadow-Engine/blob/main/project.hxp).

## Signing Android builds

Without your own key, the APK is signed with a dummy one. It installs and runs fine, but Android won't install it over a version signed with another key: uninstall that one first, and back up your saves and mods.

To make your own key, run the `keygen-android` script in the `keystore` folder. Keep the key and its password private.

# Updating

```bash
git pull
git submodule update --init
haxelib run hmm install
```

If Lime was updated, run your command from step 4 again. It only compiles what changed.

# Common problems

**A warning about library versions**

Your libraries don't match the source code. Run `haxelib run hmm install`, or `haxelib run hmm reinstall <name>` for the one it names.

**Missing images or sounds, or the build can't find `assets`**

The submodules are missing. Run `git submodule update --init`.

**"Library ... does not exist"**

Lime isn't built for this platform or architecture yet. Go through step 4.

**The game crashes right away after an update**

Lime's library is probably older than its code. Run your command from step 4 again.

**Building Lime stops on Linux**

A library from step 1 is missing. The error names the header it couldn't find.

**The build runs out of memory or freezes the PC**

Compile fewer files at once by setting the `HXCPP_COMPILE_THREADS` environment variable, for example to `4`.

**The game builds but doesn't start**

See [Troubleshooting BGFX](https://github.com/ShadowEngineTeam/FNF-Shadow-Engine/wiki/Troubleshooting-BGFX).
