# Building

In order to embed a Scratch project in the executable, you'll need to compile
the source code.

## Docker

The recommended way to compile Scratch Everywhere! is with Docker. It does most
of the heavy lifting for you! Look at our [Building with Docker](/docker)
section for more info.

If you would rather compile manually, continue reading for how to do it.

## Change App Information

If you would like to change the name of the app or any other information, you
can do so with the following compile flags (see the section below):

- `SE_APP_NAME`: The name of the app.
- `SE_APP_DESCRIPTION`: The description of the app.
- `SE_APP_AUTHOR`: The author of the app.
- `SE_APP_VERSION`: The version of the app.
- `SE_APP_TITLEID`: The title ID of the app. **Only applies to Vita and PS4.**

Images for the various banners and icons can be found in `gfx/`.

> [!NOTE]
> If you're going to use custom LiveArea images on Vita, you must run them
> through pngquant (install with your package manager) with --posterize set to 4
> first before packaging.

## Dependencies

If you are compiling with cloud variables, you will need to have DevkitPro's
SDKs and [Mist++](https://github.grady.link/mistpp) installed.

- **For the GameCube**, you need the DevkitPPC toolchain, libogc, and the
  following SDL2-gamecube libraries:
  - SDL2
  - sdl2_ttf
- **For DS(i)**, you'll need [BlocksDS](https://blocksds.skylyrac.net/) (which
  uses the [Wonderful Toolchain](https://wonderful.asie.pl/)).
- **For the 3DS**, you will need the DevkitARM toolchain, libctru,
  [bannertool](https://github.com/carstene1ns/3ds-bannertool), and
  [makerom](https://github.com/3DSGuy/Project_CTR).
  - If you want to compile with audio support, you will also need a 3DS compiled
    version of SDL3. See the
    [Nightly Build commands](https://github.com/ScratchEverywhere/ScratchEverywhere/blob/main/.github/workflows/nightly-3ds.yml)
    for a reference on how to compile SDL3 3DS for yourself.
- **For the Wii**, you need the DevkitPPC toolchain, libogc, and the following
  SDL2-wii libraries:
  - SDL2
  - sdl2_ttf
- **For the Wii U**, you will need the DevkitPPC toolchain, WUT, and the
  following SDL2-wiiu libraries:
  - SDL2
  - sdl2_ttf
- **For the Switch**, you need the DevkitA64 toolchain, libnx, and the following
  SDL2-switch libraries:
  - SDL2
  - sdl2_ttf
- **For the PSP**, all you need is the [PSPSDK](https://pspdev.github.io)
  toolchain. It includes every SDL2 thing you might need.
- **For the Vita**, all you need is the [vitasdk](https://vitasdk.org)
  toolchain. It includes every SDL2 thing you might need.
- **For the PS4**, you'll need
  [Pacbrew](https://github.com/ps4-homebrew-dev/pacbrew) and the
  [OpenOrbis toolchain](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain).
  For the latter, you only need the headers (`include/orbis/`) copied to
  `/opt/ps4-homebrew-sdk/target/include/orbis`.
- **For webOS**, all you need is the webosbrew Native SDK installed to your home
  directory and ares-cli.
- **For Ubuntu Touch**, all you need is
  [`clickable`](https://clickable-ut.dev/en/latest/).
- **For Original Xbox**, all you need is
  [nxdk](https://github.com/xboxDev/nxdk).
- **For Xbox 360**, all you need is [xsdk](https://github.com/xenosworks/xsdk).
  You will need to follow the setup guide to build `libxsdk.a`.
- **For Playdate**, you need the [Playdate SDK](https://play.date/dev/) (set the
  `PLAYDATE_SDK_PATH` environment variable to its location), the `arm-none-eabi`
  GCC toolchain with newlib, `cmake`, and `ninja`.
- **For PC and Libretro**, the only thing you need is `cmake`, as all other
  dependencies will be automatically downloaded.

  > [!NOTE]
  > The version of `lunasvg` packaged in the AUR is outdated and has many
  > issues. You will need to have SE! automatically download and build it from
  > source.

> [!NOTE]
> DevkitPro's install instructions are available at:
> https://devkitpro.org/wiki/Getting_Started

Download the source code from the
[Releases tab](https://github.com/ScratchEverywhere/ScratchEverywhere/releases)
and unzip it.

## Embedding a Scratch Project (optional)

Make a `romfs` folder inside the unzipped source code and put the Scratch
project inside of that.

- The Scratch project **MUST** be named `project.sb3`, all lowercase.
- For faster load times/less limitations, you can also unzip the sb3 project
  file and put the contents into a new folder called `project`.

## Compile Commands

Then you need to compile the projects into proper Homebrew packages. This is
done with `cmake`, though the exact commands differ between platforms:

- **For the GameCube**, you need to run
  `$DEVKITPRO/libogc2/gamecube/bin/powerpc-eabi-cmake -B build-gamecube && cmake --build build-gamecube`.
- **For the DS(i)**, you need to run
  `cmake -B build-nds -DCMAKE_TOOLCHAIN_FILE=$BLOCKSDS/cmake/BlocksDS.cmake && cmake --build build-nds`.
- **For the Wii**, you need to run
  `$DEVKITPRO/portlibs/wii/bin/powerpc-eabi-cmake -B build-wii && cmake --build build-wii`.
- **For the 3DS**, you need to run
  `$DEVKITPRO/portlibs/3ds/bin/arm-none-eabi-cmake -B build-3ds -DSE_MAKEROM=/path/to/makerom -DSE_BANNERTOOL=/path/to/bannertool && cmake --build build-3ds`.
  Replace `/path/to/makerom` and `/path/to/bannertool` with the actual paths to
  the executables.
- **For the Wii U**, you need to run
  `$DEVKITPRO/portlibs/wiiu/bin/powerpc-eabi-cmake -B build-wiiu && cmake --build build-wiiu && cmake --build build-wiiu --target package_wiiu`.
- **For the Switch**, you need to run
  `cmake -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake -B build/switch && cmake --build build/switch`.
- **For the PSP**, you need to run
  `psp-cmake -B build/psp -S . -DSE_SYSTEM=ON -DSE_CLOUDVARS=OFF && make -C build/psp`.
- **For the Vita**, you need to run
  `cmake -DCMAKE_TOOLCHAIN_FILE=$VITASDK/share/vita.toolchain.cmake -B build/vita && cmake --build build/vita`.
- **For the PS4**, you need to run
  `/opt/ps4-homebrew-sdk/bin/orbis-cmake -B build-ps4 && cmake --build build-ps4`.
- **For webOS**, you need to run
  `cmake -B build/webos -S . -DCMAKE_TOOLCHAIN_FILE="~/arm-webos-linux-gnueabi_sdk-buildroot/share/buildroot/toolchainfile.cmake" -DSE_CLOUDVARS=OFF -DWEBOS=ON -DSE_RENDERER=sdl2 && make -C build/webos all package`.
  > [!NOTE]
  > webOS **requires** the `WEBOS=ON` flag. It will not compile without it.
- **For Ubuntu Touch**, you need to run `clickable build -c <clickable>`.
  Replace `<clickable>` with `clickable.yml` for the 24.04 build and
  `clickable-16.04.yml` for the 16.04 build.
- **For the Original Xbox**, you need to run
  `cmake -B build/xbox -DCMAKE_TOOLCHAIN_FILE="$NXDK_DIR/share/toolchain-nxdk.cmake" -DXBOX=ON && cmake --build build/xbox`.
  > [!NOTE]
  > Original Xbox requires the `XBOX=ON` flag.
- **For Xbox 360**, you need to run:
  ```
  cmake -S . -B build/xbox360 -G Ninja \
    -DCMAKE_TOOLCHAIN_FILE="$PWD/cmake/xbox360-toolchain.cmake" \
    -DXSDK_ROOT="$HOME/xsdk" \
    -DXSDK_TOOLCHAIN="$PWD/build/xsdk-gcc" \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_EXPORT_COMPILE_COMMANDS=ON

  cmake --build build/xbox360 -j "$(nproc)"
  ```
- **For Playdate**, you need to run
  `cmake -B build/playdate -S . -G Ninja -DCMAKE_TOOLCHAIN_FILE=cmake/playdate-toolchain.cmake -DCMAKE_BUILD_TYPE=Release && cmake --build build/playdate`.
  This produces a `.pdx` folder, which can be sideloaded onto your Playdate.
- **For Windows**, you need to run
  `cmake -B build-windows && cmake --build build-windows`.
- **For macOS**, you need to run
  `cmake -B build-macOS && cmake --build build-macOS`.
- **For Linux**, you need to run
  `cmake -B build-linux && cmake --build build-linux`.
- **For libretro**, you need to run
  `mkdir build && cd build && cmake .. -DLIBRETRO=ON && cmake --build .`.
  > [!NOTE]
  > Creating the `build` directory and using the `LIBRETRO=ON` flag is required
  > for libretro builds.
- **For WASM**, you need to run
  `emcmake cmake -B build/wasm && cmake --build build/wasm`

## Final Packages

The final packages are found in the `build-<platform>` folder and can be
installed in the same way as the official releases (see the
[installation guide](/install.md)).

## Compilation Flags

Compilation flags are used to select which features will be enabled in the
compiled version of Scratch Everywhere!. To use a compilation flag, simply add
it to the end of the `cmake` configure command (e.g.
`cmake -B build -DSE_LOADSCREEN=OFF`).

### `SE_APP_AUTHOR`

The author or developer of the outputted app. Defaults to
`"Scratch Everywhere! Contributors"`.

### `SE_APP_DESCRIPTION`

The description of the outputted app. Defaults to
`"Play Scratch games on anything!"`.

### `SE_APP_TITLEID`

The title ID of the outputted app (**only applies to Vita and PS4**). Defaults
to `"NTXS00053"` on Vita and `"NTXS10053"` on PS4.

### `SE_APP_VERSION`

The version of the outputted app. Defaults to the current SE! version.

### `SE_APP_NAME`

The name of the outputted app. Defaults to `"Scratch Everywhere!"`.

### `SE_AUDIO`

Whether or not audio is enabled. Defaults to `ON`.

### `SE_ZIP_BACKEND`

The zip backend to be used for reading the contents of `.sb3` and `.sb2` files.
Can be either `miniz` or `minizip`.

### `SE_AUDIO_ENGINE`

The audio backend to be used. Can be one of `sdl2`, `sdl1`, `sdl3`, `libpulse`,
`winmm`, `coreaudio`, `nds`, `wiiu`, `xbox`, `xbox360`, `playdate`, `libretro`,
`flatland`, `headless`, or `all`.

#### Supported Audio Engines

| Platform      | `sdl1` | `sdl2` | `sdl3` | `libpulse` | `winmm` | `coreaudio` | `nds` | `wiiu` | `xbox` | `xbox360` | `playdate` | `libretro` | `flatland`[^1] | `headless` |
| ------------- | ------ | ------ | ------ | ---------- | ------- | ----------- | ----- | ------ | ------ | --------- | ---------- | ---------- | -------------- | ---------- |
| GameCube      | ❌     | ✅     | ❌     | ❌         | ❌      | ❌          | ❌    | ❌     | ❌     | ❌        | ❌         | ❌         | ❌             | ✅         |
| DS(i)         | ❌     | ❌     | ❌     | ❌         | ❌      | ❌          | ✅    | ❌     | ❌     | ❌        | ❌         | ❌         | ❌             | ✅         |
| Wii           | ✅     | ✅     | ❌     | ❌         | ❌      | ❌          | ❌    | ❌     | ❌     | ❌        | ❌         | ❌         | ❌             | ✅         |
| 3DS           | ❌     | ✅     | ✅     | ❌         | ❌      | ❌          | ❌    | ❌     | ❌     | ❌        | ❌         | ❌         | ❌             | ✅         |
| Wii U         | ❌     | ✅     | ❌     | ❌         | ❌      | ❌          | ❌    | ✅     | ❌     | ❌        | ❌         | ❌         | ❌             | ✅         |
| Switch        | ❌     | ✅     | ❌     | ❌         | ❌      | ❌          | ❌    | ❌     | ❌     | ❌        | ❌         | ❌         | ❌             | ✅         |
| PSP           | ❌     | ✅     | ❌     | ❌         | ❌      | ❌          | ❌    | ❌     | ❌     | ❌        | ❌         | ❌         | ❌             | ✅         |
| Vita          | ✅     | ✅     | ✅     | ❌         | ❌      | ❌          | ❌    | ❌     | ❌     | ❌        | ❌         | ❌         | ❌             | ✅         |
| PS4           | ❌     | ✅     | ❌     | ❌         | ❌      | ❌          | ❌    | ❌     | ❌     | ❌        | ❌         | ❌         | ❌             | ✅         |
| webOS         | ❌     | ✅     | ❌     | ❌         | ❌      | ❌          | ❌    | ❌     | ❌     | ❌        | ❌         | ❌         | ❌             | ✅         |
| Ubuntu Touch  | ❌     | ✅     | ✅[^2] | ❌         | ❌      | ❌          | ❌    | ❌     | ❌     | ❌        | ❌         | ❌         | ❌             | ✅         |
| Original Xbox | ❌     | ❌     | ✅     | ❌         | ❌      | ❌          | ❌    | ❌     | ✅     | ❌        | ❌         | ❌         | ❌             | ✅         |
| Xbox 360      | ❌     | ❌     | ❌     | ❌         | ❌      | ❌          | ❌    | ❌     | ❌     | ✅        | ❌         | ❌         | ❌             | ✅         |
| Playdate      | ❌     | ❌     | ❌     | ❌         | ❌      | ❌          | ❌    | ❌     | ❌     | ❌        | ✅         | ❌         | ❌             | ✅         |
| Windows       | ✅     | ✅     | ✅     | ❌         | ✅      | ❌          | ❌    | ❌     | ❌     | ❌        | ❌         | ❌         | ✅             | ✅         |
| macOS         | ✅     | ✅     | ✅     | ❌         | ❌      | ✅          | ❌    | ❌     | ❌     | ❌        | ❌         | ❌         | ✅             | ✅         |
| Linux/BSD     | ✅     | ✅     | ✅     | ✅         | ❌      | ❌          | ❌    | ❌     | ❌     | ❌        | ❌         | ❌         | ✅             | ✅         |
| Libretro      | ❌     | ❌     | ❌     | ❌         | ❌      | ❌          | ❌    | ❌     | ❌     | ❌        | ❌         | ✅         | ❌             | ❌         |
| WASM          | ❌     | ✅     | ❌     | ❌         | ❌      | ❌          | ❌    | ❌     | ❌     | ❌        | ❌         | ❌         | ❌             | ✅         |

[^1]: The `flatland` audio backend should only be used when `flatland` is also
    set for `SE_WINDOWING` and `SE_RENDERER`.

Setting `SE_AUDIO_ENGINE` to `all` will include all supported audio engines in
the build. This is always allowed regardless of platform.

The default value is defined by platform, then by renderer. If a platform does
not have a preference, then the preference of the renderer will be used instead.

#### Default by Platform

- **GameCube:** No preference
- **DS(i):** No preference
- **Wii:** No preference
- **3DS:** `3ds`
- **Wii U:** No preference
- **Switch:** No preference
- **PSP:** No preference
- **Vita:** No preference
- **PS4:** No preference
- **webOS:** No preference
- **Ubuntu Touch:** No preference
- **Original Xbox:** `xbox`
- **Xbox 360:** `xbox360`
- **Playdate:** `playdate`
- **Windows:** `all`
- **macOS:** `all`
- **Linux/BSD:** `all`
- **Libretro:** `libretro`
- **WASM:** No preference

#### Default by Renderer

- **`sdl1`:** `sdl1`
- **`sdl2`:** `sdl2`
- **`sdl3`:** `sdl3`
- **`opengl`:** `sdl2`
- **`opengl_core`:** `sdl2`
- **`d3d9`:** `winmm`
- **`gdi`:** `winmm`
- **`metal`:** No preference
- **`citro2d`:** `3ds`
- **`gl2d`:** `nds`
- **`xbox`:** `xbox`
- **`xbox360`:** `xbox360`
- **`playdate`:** `playdate`
- **`gx2`:** `wiiu`
- **`flatland`:** `flatland`
- **`headless`:** `headless`

### `SE_BANNERTOOL`

The path to the `bannertool` executable. **Only relevant on 3DS.**

### `SE_BITMAP`

Whether or not bitmap images are supported. Defaults to `ON`.

### `SE_CACHING`

Whether or not to cache pointers in `Block`, `Monitor`, and `ParsedInput`
structs. This improves performance, but causes slightly longer load times and
more RAM usage. Defaults to `ON`.

### `SE_CLOUDVARS`

Whether or not cloud variables are supported. If set to `OFF`, cloud variables
are treated like normal variables.

If your project doesn't use cloud variables, it is recommended to leave this
turned off. If you run into errors while building, try turning this off and see
if it fixes the errors.

Defaults to `ON` on all supported platforms.

### `SE_DECTALK`

Whether or not to allow using DECtalk for text-to-speech. If set to `OFF`,
DECtalk options will not be available.

Defaults to `ON` on PC, Switch, Vita, and Wii U.

### `SE_DECTALK_BACKEND`

Which local text-to-speech implementation to use when `SE_DECTALK` is `ON`. Can
be either `sharpvox` or `dectalkmini`. SharpVox is an independent implementation
of DECtalk that isn't affected by the licensing issues of `dectalkmini`.
Defaults to `sharpvox` (`dectalkmini` on Vita and Original Xbox).

### `SE_DECTALK_DEFAULT`

Whether or not to use DECtalk for text-to-speech by default. Also turns
`SE_DECTALK=ON`. Defaults to `ON` on Switch, Vita, and Wii U.

### `SE_DISCORD_RPC`

Whether or not to enable Discord Rich Presence, which shows the project you're
playing as your Discord status. Requires `SE_DISCORD_APP_ID` to be set. Only
available on PC (except Ubuntu Touch). Defaults to `OFF`.

### `SE_DISCORD_APP_ID`

The ID of the Discord application used for Rich Presence. You can create one in
the [Discord developer portal](https://discord.com/developers/applications).
Required when `SE_DISCORD_RPC` is `ON`.

### `SE_DOWNLOAD`

Whether or not to allow downloading files. This is used for Translate and Text
to Speech (with DECtalk disabled). Defaults to `ON` on all supported platforms.

### `SE_FLATLAND`

Whether or not to enable the Flatland renderer, windowing, and audio backends,
which run SE! as a Minecraft server. Setting this also sets `SE_RENDERER`,
`SE_WINDOWING`, and `SE_AUDIO_ENGINE` to `flatland`. Not available on Windows,
Libretro, or when cross compiling. Defaults to `OFF`.

### `SE_INSPECTOR`

Whether or not the runtime inspector is enabled. Defaults to `ON`.

### `SE_JIT`

Whether or not to use the just-in-time compiler to compile bytecode into machine
code, massively improving performance. Defaults to `ON` for all supported
platforms.

### `SE_JIT_BACKEND`

The JIT backend to use for the first tier of compilation. Can be one of:

- `sljit`: Works on every platform that supports the JIT.
- `asmjit`: Only on x86_64 PC (not Windows).
- `llvm`: Only on x86_64 PC, and requires LLVM to be installed.
- `wasm`: The only option on WASM.

Defaults to the first of `sljit`, `asmjit`, and `llvm` that is supported
(usually `sljit`).

### `SE_JIT_OPT_BACKEND`

The optimizing JIT backend, which is used to recompile hot loops after
`SE_JIT_BACKEND` has already compiled them. Can be `none` (no second tier) or
any of the backends supported by `SE_JIT_BACKEND` besides the one that's already
selected. Defaults to the first of `llvm` and `asmjit` that is supported, or
`none`.

### `SE_JIT_BACKGROUND`

Whether or not to compile hot loops on a worker thread instead of pausing the
project while they compile. Defaults to `ON` on PC and `OFF` on everything else.

### `SE_JIT_SOFT_F64`

Whether or not the `sljit` backend should do double precision math with software
routines instead of hardware instructions. This is useful for CPUs without a
double precision FPU, and is automatically enabled on PSP and Playdate. Defaults
to `OFF`.

### `SE_JIT_LLVM_STATIC`

Whether or not to link LLVM into the executable instead of depending on the
shared `libLLVM`. Only relevant when the `llvm` JIT backend is used. Defaults to
`OFF`.

### `SE_JS_EXTENSIONS`

Whether or not to enable support for JavaScript extensions (using
[quickjs-ng](https://github.com/quickjs-ng/quickjs)). Defaults to `ON` on all
platforms that support them (see the
[limitations page](/limitations.md#platform-specific)).

### `SE_LOADSCREEN`

Whether or not to show the leading screen while loading a project. If set to
`OFF`, the screen will simply be black while loading.

This option crashes on Wii and GameCube when trying to load large projects.

Defaults to `ON` on every platform except Libretro.

### `SE_MAKEROM`

The path to the `makerom` executable. **Only relevant on 3DS.**

### `SE_MENU`

Whether or not the main menu will appear. Defaults to `ON` on every platform
except Libretro.

### `SE_OUTPUT_NAME`

The file name given to the final executable file. The default depends on the
target platform.

### `SE_RAM`

The amount of RAM that will be available to SE!, in MB. **Only on 3DS.**
Defaults to `80`.

### `SE_RENDERER`

The renderer backend to be used. Can be one of `sdl1`, `sdl2`, `sdl3`, `opengl`,
`opengl_core`, `gdi`, `d3d9`, `metal`, `citro2d`, `gl2d`, `xbox`, `xbox360`,
`gx2`, `playdate`, `flatland`, `headless`, or `all`.

> [!NOTE]
> The old `nv2a` renderer for Original Xbox has been renamed to `xbox`. For
> compatibility, `SE_RENDERER` will use the `xbox` renderer when `nv2a` is
> specified, but this may be removed in the future.

#### Supported Renderers

| Platform      | `metal` | `d3d9` | `opengl_core` | `xbox` | `xbox360` | `gx2` | `sdl2` | `sdl3` | `opengl` | `gdi` | `sdl1` | `citro2d` | `gl2d` | `playdate` | `flatland` | `headless` |
| ------------- | ------- | ------ | ------------- | ------ | --------- | ----- | ------ | ------ | -------- | ----- | ------ | --------- | ------ | ---------- | ---------- | ---------- |
| GameCube      | ❌      | ❌     | ❌            | ❌     | ❌        | ❌    | ✅     | ❌     | ❌       | ❌    | ❌     | ❌        | ❌     | ❌         | ❌         | ✅         |
| DS(i)         | ❌      | ❌     | ❌            | ❌     | ❌        | ❌    | ❌     | ❌     | ❌       | ❌    | ❌     | ❌        | ✅     | ❌         | ❌         | ✅         |
| Wii           | ❌      | ❌     | ❌            | ❌     | ❌        | ❌    | ✅     | ❌     | ❌       | ❌    | ✅     | ❌        | ❌     | ❌         | ❌         | ✅         |
| 3DS           | ❌      | ❌     | ❌            | ❌     | ❌        | ❌    | ❌     | ❌     | ❌       | ❌    | ❌     | ✅        | ❌     | ❌         | ❌         | ✅         |
| Wii U         | ❌      | ❌     | ❌            | ❌     | ❌        | ✅    | ✅     | ❌     | ❌       | ❌    | ❌     | ❌        | ❌     | ❌         | ❌         | ✅         |
| Switch        | ❌      | ❌     | ✅            | ❌     | ❌        | ❌    | ✅     | ❌     | ❌       | ❌    | ❌     | ❌        | ❌     | ❌         | ❌         | ✅         |
| PSP           | ❌      | ❌     | ❌            | ❌     | ❌        | ❌    | ✅     | ❌     | ❌       | ❌    | ❌     | ❌        | ❌     | ❌         | ❌         | ✅         |
| Vita          | ❌      | ❌     | ❌            | ❌     | ❌        | ❌    | ✅     | ✅     | ❌       | ❌    | ✅     | ❌        | ❌     | ❌         | ❌         | ✅         |
| PS4           | ❌      | ❌     | ✅            | ❌     | ❌        | ❌    | ✅     | ❌     | ❌       | ❌    | ❌     | ❌        | ❌     | ❌         | ❌         | ✅         |
| webOS         | ❌      | ❌     | ❌            | ❌     | ❌        | ❌    | ✅     | ❌     | ❌       | ❌    | ❌     | ❌        | ❌     | ❌         | ❌         | ✅         |
| Ubuntu Touch  | ❌      | ❌     | ❌            | ❌     | ❌        | ❌    | ✅     | ✅[^2] | ❌       | ❌    | ❌     | ❌        | ❌     | ❌         | ❌         | ❌         |
| Original Xbox | ❌      | ❌     | ❌            | ✅     | ❌        | ❌    | ❌     | ❌     | ❌       | ❌    | ❌     | ❌        | ❌     | ❌         | ❌         | ❌         |
| Xbox 360      | ❌      | ❌     | ❌            | ❌     | ✅        | ❌    | ❌     | ❌     | ❌       | ❌    | ❌     | ❌        | ❌     | ❌         | ❌         | ✅         |
| Playdate      | ❌      | ❌     | ❌            | ❌     | ❌        | ❌    | ❌     | ❌     | ❌       | ❌    | ❌     | ❌        | ❌     | ✅         | ❌         | ✅         |
| Windows       | ❌      | ✅     | ✅            | ❌     | ❌        | ❌    | ✅     | ✅     | ✅       | ✅    | ✅     | ❌        | ❌     | ❌         | ✅         | ✅         |
| macOS         | ✅      | ❌     | ✅            | ❌     | ❌        | ❌    | ✅     | ✅     | ✅       | ❌    | ✅     | ❌        | ❌     | ❌         | ✅         | ✅         |
| Linux/BSD     | ❌      | ❌     | ✅            | ❌     | ❌        | ❌    | ✅     | ✅     | ✅       | ❌    | ✅     | ❌        | ❌     | ❌         | ✅         | ✅         |
| Libretro      | ❌      | ❌     | ✅            | ❌     | ❌        | ❌    | ❌     | ❌     | ✅       | ❌    | ❌     | ❌        | ❌     | ❌         | ❌         | ❌         |
| WASM          | ❌      | ❌     | ✅            | ❌     | ❌        | ❌    | ✅     | ❌     | ❌       | ❌    | ❌     | ❌        | ❌     | ❌         | ❌         | ❌         |

[^2]: Ubuntu Touch 16.04 does not support `sdl3`.

SE! prioritizes renderers in the following order: `metal`, `d3d9`,
`opengl_core`, `xbox`, `gx2`, `sdl2`, `sdl3`, `opengl`, `gdi`, `sdl1`,
`citro2d`, `gl2d`, `playdate`, and finally `headless`. It will pick the first
renderer in that order that is supported by the target platform, unless the
renderer is manually set. `flatland` is not automatically selected.

Setting `SE_RENDERER` to `all` will include all supported renderers in the
build. This is always allowed regardless of platform, and is the default.

### `SE_SOUND_CACHE`

Whether or not to cache extracted sounds in memory instead of extracting them
from the project every time they're played. This improves performance, but uses
more RAM. Defaults to `ON` on platforms with enough memory to support it.

### `SE_SOUND_CACHE_MB`

The maximum size of the sound cache, in megabytes. Only used when
`SE_SOUND_CACHE` is `ON`. Defaults to `96` on PC, `32` on WASM, and `48` on
other platforms.

### `SE_SVG`

Determines whether or not vector (SVG) images are supported. Defaults to `ON`.

### `SE_SVG_GROWTH_PERCENT`

When a vector (SVG) costume grows larger, it's rasterized at a larger size than
needed so that it doesn't need to be redrawn every frame. This is how much
larger it is rendered than the previous size, as a percent. `100` disables this.
Defaults to `150` on PC, Switch, Wii U, and PS4, `125` on WASM and Libretro, and
`100` on other platforms.

### `SE_TLS_BACKEND`

The TLS library used for HTTPS and secure WebSocket connections. Only relevant
when `SE_DOWNLOAD` or `SE_CLOUDVARS` is `ON` (and not on WASM). Can be one of
`openssl`, `mbedtls`, `securetransport` (macOS only), or `schannel` (Windows
only). The default is `schannel` on Windows, `securetransport` on macOS,
`openssl` on Linux/BSD and PS4, and `mbedtls` on all other platforms.

### `SE_WINDOWING`

The windowing backend to be used. Can be one of `sdl1`, `sdl2`, `sdl3`, `glfw`,
`win32`, `cocoa`, `3ds`, `nds`, `playdate`, `wiiu`, `xbox`, `xbox360`,
`libretro`, `flatland`, `headless`, or `all`.

> [!NOTE]
> The old `nv2a` windowing backend for Original Xbox has been renamed to `xbox`.
> For compatibility, `SE_WINDOWING` will use the `xbox` windowing backend when
> either `nv2a` or `sdl3` are specified on Original Xbox, but this may be
> removed in the future.

#### Supported Windowing Backends

| Renderer              | `cocoa` | `glfw` | `xbox` | `xbox360` | `sdl3` | `sdl2` | `sdl1` | `win32` | `3ds` | `nds` | `playdate` | `wiiu` | `headless` | `libretro` | `flatland` |
| --------------------- | ------- | ------ | ------ | --------- | ------ | ------ | ------ | ------- | ----- | ----- | ---------- | ------ | ---------- | ---------- | ---------- |
| `sdl1`                | ❌      | ❌     | ❌     | ❌        | ❌     | ❌     | ✅     | ❌      | ❌    | ❌    | ❌         | ❌     | ❌         | ❌         | ❌         |
| `sdl2`                | ❌      | ❌     | ❌     | ❌        | ❌     | ✅     | ❌     | ❌      | ❌    | ❌    | ❌         | ❌     | ❌         | ❌         | ❌         |
| `sdl3`                | ❌      | ❌     | ❌     | ❌        | ✅     | ❌     | ❌     | ❌      | ❌    | ❌    | ❌         | ❌     | ❌         | ❌         | ❌         |
| `opengl`[^4]          | ❌      | ✅     | ❌     | ❌        | ✅     | ✅     | ✅     | ✅      | ❌    | ❌    | ❌         | ❌     | ❌         | ✅         | ❌         |
| `opengl_core`[^3][^4] | ✅      | ✅     | ❌     | ❌        | ✅     | ✅     | ✅     | ✅      | ❌    | ❌    | ❌         | ❌     | ❌         | ✅         | ❌         |
| `gdi`                 | ❌      | ❌     | ❌     | ❌        | ❌     | ❌     | ❌     | ✅      | ❌    | ❌    | ❌         | ❌     | ❌         | ❌         | ❌         |
| `d3d9`                | ❌      | ❌     | ❌     | ❌        | ❌     | ❌     | ❌     | ✅      | ❌    | ❌    | ❌         | ❌     | ❌         | ❌         | ❌         |
| `metal`               | ✅      | ❌     | ❌     | ❌        | ❌     | ❌     | ❌     | ❌      | ❌    | ❌    | ❌         | ❌     | ❌         | ❌         | ❌         |
| `citro2d`             | ❌      | ❌     | ❌     | ❌        | ❌     | ❌     | ❌     | ❌      | ✅    | ❌    | ❌         | ❌     | ❌         | ❌         | ❌         |
| `gl2d`                | ❌      | ❌     | ❌     | ❌        | ❌     | ❌     | ❌     | ❌      | ❌    | ✅    | ❌         | ❌     | ❌         | ❌         | ❌         |
| `playdate`            | ❌      | ❌     | ❌     | ❌        | ❌     | ❌     | ❌     | ❌      | ❌    | ❌    | ✅         | ❌     | ❌         | ❌         | ❌         |
| `xbox`                | ❌      | ❌     | ✅     | ❌        | ❌     | ❌     | ❌     | ❌      | ❌    | ❌    | ❌         | ❌     | ❌         | ❌         | ❌         |
| `xbox360`             | ❌      | ❌     | ❌     | ✅        | ❌     | ❌     | ❌     | ❌      | ❌    | ❌    | ❌         | ❌     | ❌         | ❌         | ❌         |
| `gl2`                 | ❌      | ❌     | ❌     | ❌        | ❌     | ❌     | ❌     | ❌      | ❌    | ❌    | ❌         | ✅     | ❌         | ❌         | ❌         |
| `flatland`            | ❌      | ❌     | ❌     | ❌        | ❌     | ❌     | ❌     | ❌      | ❌    | ❌    | ❌         | ❌     | ❌         | ❌         | ✅         |
| `headless`            | ❌      | ❌     | ❌     | ❌        | ❌     | ❌     | ❌     | ❌      | ❌    | ❌    | ❌         | ❌     | ✅         | ❌         | ❌         |

[^3]: When using the OpenGL Core renderer on Switch or WASM, only the `sdl2`
    windowing backend is supported.

[^4]: When using the OpenGL and GL Core renderers on Libretro, only the
    `libretro` windowing backend is supported.

SE! prioritizes windowing backends in the following order: `xbox`, `cocoa`,
`win32`, `glfw`, `sdl3`, `sdl2`, `sdl1`, `3ds`, `nds`, `playdate`, `wiiu`,
`headless`, and finally `libretro`. It will pick the first backend in that order
that is supported by the chosen renderer, unless the windowing backend is
manually set.

Setting `SE_WINDOWING` to `all` will include all supported windowing backends in
the build. This is always allowed regardless of renderer, and is the default.
