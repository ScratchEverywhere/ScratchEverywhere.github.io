# Unique Features

## 3DS/Wii U Screen Modes

- **[3DS]** Any project with an unmodified resolution setting will be displayed
  on the top screen only.
- **[Wii U]** Any project with an unmodified resolution setting will be
  displayed on both the TV and GamePad screen.
- If using a modded Scratch client like TurboWarp, you can go into the project's
  Advanced Settings and change the resolution.
  - Setting it to `400x480` will enable both the top (TV) and bottom (GamePad)
    screen.
  - Setting it to `320x240` will enable only the bottom (GamePad) screen.
  - Setting it to `400x240` will make the project perfectly fit to the top (TV)
    screen.
  > [!NOTE]
  > Make sure to click `Store Settings In Project` on TurboWarp to properly
  > apply the settings.

## Main Menu

The main menu has several features that make managing lots of projects easier:

- **Search and sort:** Projects can be searched by name and sorted by name, last
  played, last modified, or size.
- **Groups:** Projects can be moved into groups (folders) from the project's
  page.
- **Recently played:** The most recently played project is shown on the main
  menu for quick access.
- **News:** News posts from [ScratchBox](https://scratchbox.dev) are shown on
  the main menu, along with a notice when an update is available (on platforms
  with internet access).

## Project Icons

Projects shown in the menu can have an icon. There are three ways to set one,
checked in this order:

1. **Image file:** Place an image with the same name as the project next to it
   (for example, `My Project.png` next to `My Project.sb3`). PNG, JPEG, BMP,
   GIF, TGA, and SVG are supported.
2. **`_icon` backdrop/sprite:** Name a costume in the project `_icon`, either on
   the stage or on a sprite also named `_icon`. It is saved the first time the
   project is played.
3. **Automatic:** If neither of the above exists, a snapshot of the project's
   first frame is taken the first time it is played.

Icons from methods 2 and 3 are cached. Use
[Clear Cached Icon](/settings#clear-cached-icon) in the project's settings to
regenerate them. Icons are not shown on DS(i).

## Replays

A project can be recorded and played back later, which is useful for reproducing
bugs. See [Record a Replay](/settings#record-a-replay).

## Memory Warnings

When a project is close to using all of the device's memory, Scratch Everywhere!
pauses it and shows a warning that it may crash or run poorly. The warning shows
how much memory is used, and a bar breaking down what it is being used for
(costumes, audio, fonts, project data, JIT code, etc.). You can then choose to
**Continue** playing anyway or **Stop Project**.

If you see this warning often, try a smaller project, or lower memory usage by
turning off [Keep Project in RAM](/settings#keep-project-in-ram) or enabling
[Unpack Project](/settings#unpack-project-use-unpacked-project). The
[debug overlay](/settings#overlay) can also show memory usage while playing, and
[Show Free Heap in Memory Warning](/settings#show-free-heap-in-memory-warning)
adds the amount of unused heap to the warning.

## Differently Implemented Blocks

- The ::sb username:: block returns the username of the device.
  - The username differs between platforms, but generally uses the name of the
    currently active user (or the console's name if the platform does not have a
    user system).
- The ::sb touching [ v]:: block has two different modes:
  - `Accurate`: The standard behavior that matches Scratch.
  - `Fast`: Uses (non-rotated!) rectangles for collision.
  - You can switch between these with the Project Settings menu (see the
    [settings page](/settings)).

## Special Custom Blocks

Like TurboWarp, we have special custom blocks that only work on SE!. You can
find a project containing and explaining them here:
https://scratchbox.dev/project/K26OtTN2WDJ9

## Extensions

Scratch Everywhere! supports several types of extensions that allow you to add
new functionality to the runtime. See the
[introduction to custom extensions](/extensions/intro.md).

## Project Settings

Some settings related to the runtime can be changed. See the
[settings page](/settings).
