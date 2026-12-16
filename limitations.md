# Limitations

Scratch Everywhere! doesn't support everything that Scratch does, and some
features are only available on certain platforms. This page lists the known
limitations.

## General Limitations

- Some blocks may lead to crashing/unintended behavior (please open an issue if
  you know of a block that's causing problems).
- Performance is poor when running complex projects, specifically those with
  many clones or lots of blocks running at once.
  - Some older platforms (Original Xbox, DS(i), GameCube, PSP, Playdate)
    especially struggle due to memory constraints. Try to keep projects small on
    these platforms.
- Sounds may take time to load when playing them for the first time.
- If a project uses almost all of your device's memory, you will see a
  [memory warning](/features#memory-warnings) and your device may crash.

## Unimplemented Blocks

<!-- deno-fmt-ignore -->
- ::sb change [ v] effect by ():: and ::sb set [ v] effect to ():: (except for
`Ghost` and `Brightness`)
  - All Looks effects are supported using the `opengl_core`, `d3d9`, and `gx2` renderers. See the
  [compile flag documentation](/build.md#supported-renderers) to see which
  platforms support these renderers.

### Unimplemented Extensions

- Video Sensing
- Face Sensing
- micro:bit
- LEGO MINDSTORMS EV3
- LEGO BOOST
- LEGO Education WeDo 2.0
- Go Direct Force & Acceleration

## Platform-Specific

Some platforms may not support some features. These tables describe which
features support specific features.

### Features

| Platform      | Cloud Variables | Native Extensions | Lua Extensions | JavaScript Extensions | Just-in-Time Compiler |
| ------------- | --------------- | ----------------- | -------------- | --------------------- | --------------------- |
| GameCube      | ❌              | ❌                | ✅             | ✅                    | ✅[^4]                |
| DS(i)         | ❌              | ❌                | ❌             | ❌                    | ❌                    |
| Wii           | ✅              | ❌                | ✅             | ✅                    | ✅                    |
| Wii U         | ✅              | ❌                | ✅             | ✅                    | ✅                    |
| 3DS           | ✅              | ❌                | ✅             | ✅                    | ✅                    |
| Switch        | ✅              | ❌                | ✅             | ✅                    | ✅                    |
| PSP           | ✅              | ❌                | ❌             | ❌                    | ✅[^4]                |
| Vita          | ✅              | ❌                | ✅             | ✅                    | ✅                    |
| PS4           | ✅              | ❌                | ❌             | ✅                    | ✅                    |
| webOS         | ✅              | ❌                | ✅             | ✅                    | ✅[^3]                |
| Ubuntu Touch  | ✅[^1]          | ✅[^1]            | ✅             | ✅                    | ✅                    |
| Original Xbox | ✅              | ❌                | ✅             | ✅                    | ✅                    |
| Xbox 360      | ✅              | ❌                | ✅             | ✅                    | ✅                    |
| Playdate      | ❌              | ❌                | ❌             | ❌                    | ✅[^4][^7]            |
| Windows       | ✅              | ❌                | ✅             | ✅                    | ✅[^2]                |
| macOS         | ✅              | ✅                | ✅             | ✅                    | ✅[^2]                |
| Linux         | ✅              | ✅                | ✅             | ✅                    | ✅[^2]                |
| Libretro      | ✅              | ❌                | ❌             | ❌                    | ✅[^2]                |
| WASM          | ❌              | ❌                | ✅             | ✅                    | ✅                    |

[^1]: Ubuntu Touch 16.04 does not support these features.

[^2]: PC and Libretro only support JIT on `x86_64` (`amd64`), `aarch64`
    (`arm64`), `i386` and `i686` (`x86`), and `riscv64`.

[^3]: webOS only supports JIT on `aarch64` (`arm64`).

[^4]: GameCube, PSP, and Playdate currently have the JIT compiler disabled by
    default. You will need to manually enable it in the project settings.

[^7]: The Playdate simulator does not support the JIT compiler, only the device
    does.

### Extensions

| Platform      | Pen | Text to Speech[^5] | Makey Makey | Translate |
| ------------- | --- | ------------------ | ----------- | --------- |
| GameCube      | ✅  | 🟡                 | ✅          | ❌        |
| DS(i)         | ❌  | ❌                 | ✅          | ❌        |
| Wii           | ✅  | ✅                 | ✅          | ✅        |
| 3DS           | ✅  | ✅                 | ✅          | ✅        |
| Wii U         | ✅  | ✅                 | ✅          | ✅        |
| Switch        | ✅  | ✅                 | ✅          | ✅        |
| PSP           | ✅  | ✅                 | ✅          | ✅        |
| Vita          | ✅  | ✅                 | ✅          | ✅        |
| PS4           | ✅  | ✅                 | ✅          | ✅        |
| webOS         | ✅  | ✅                 | ✅          | ✅        |
| Ubuntu Touch  | ✅  | 🟡[^6]             | ✅          | ✅[^6]    |
| Original Xbox | ✅  | ✅                 | ✅          | ✅        |
| Xbox 360      | ✅  | ✅                 | ✅          | ✅        |
| Playdate      | ✅  | ❌                 | ✅          | ❌        |
| Windows       | ✅  | ✅                 | ✅          | ✅        |
| macOS         | ✅  | ✅                 | ✅          | ✅        |
| Linux         | ✅  | ✅                 | ✅          | ✅        |
| Libretro      | ✅  | ✅                 | ✅          | ✅        |
| WASM          | ✅  | 🟡                 | ✅          | ❌        |

[^5]: Text-to-Speech can use either the official Scratch servers (if the
    platform supports it), or DECtalk, which runs locally but is not 100%
    accurate. Platforms marked with a 🟡 support DECtalk only, while those with
    a ✅ support both.

[^6]: Ubuntu Touch 16.04 does not support DECtalk or downloading (official Text
    to Speech or Translate).

### Misc Notes

<!-- deno-fmt-ignore -->
- **[Wii, Wii U, GameCube, Switch, PS4, Original Xbox]** The first controller
  connected will be the only one that will work.
- **[DS(i)]** Dual screen mode will not be supported.
- **[DS(i)]** Only WAV audio is supported at the moment.
- **[DS(i)/3DS]** ::sb touching color [#754D75]?:: and ::sb color [#754D75] is touching [#754D75]?:: are unimplemented.
- **[Wii]** If you're using a PAL Wii, you must use 50Hz.
- **[3DS]** If a project has a bunch of large images, some may not load.
- **[3DS]** Some vector images will appear bigger than they should.
- **[PSP]** Images cannot be over 512x512.
- **[Vita]** Back touch will not be supported.
- **[Playdate]** The screen is 1-bit, so all images are dithered. The dithering
  can be changed in the project's settings (see the
  [settings page](/settings#playdate-settings)).
- **[Playdate]** There is no mouse or touchscreen. The crank can be used to move
  the mouse (see the [controls page](/controls)).
- **[Playdate]** Projects must be kept small, and loading a project for the
  first time may take a while as its images and MP3s are converted.
- **[Original Xbox]** UI and projects might fail to load graphical assets from
  time to time. Rebooting your Xbox should fix this.
- **[Original Xbox]** It is recommended to upgrade your hard drive to run at
  7200 RPM, or upgrade to an SSD.
- **[Original Xbox]** Not all projects will look correct upon launch. "Fuzzy"
  assets is a known quirk of the renderer, and will be addressed in future
  releases.
