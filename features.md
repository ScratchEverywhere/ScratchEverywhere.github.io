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
