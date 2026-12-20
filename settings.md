# Settings

Scratch Everywhere! has several options for configuring the behavior of the
runtime.

## Project Settings

These settings can be changed on a per-project basis. Select a project in the
main menu to open its project page, which has the settings listed below. Some
settings are only available on certain platforms.

The default values of these settings can be changed for all projects using
[Default Project Settings](#default-project-settings).

### Group

Projects can be organized into groups (folders) from the main menu. **Move to
Group** lets you move the project into an existing group or create a new one.

### Clear Cached Icon

Deletes the cached icon of the project, the icon is not cleared on its own, you
should use this when replacing adding a new icon to your project. It will be
regenerated the next time the project is played.

### Replays

Opens the list of replays that have been recorded for this project. See
[Record a Replay](#record-a-replay).

### Change Controls

Allows you to change the mapping of buttons to key presses in the project. Only
shown when a controller is connected.

### On-Screen Controls

Whether or not to show on-screen controls. Can be `AUTO`, `On`, or `Off`.

**Exclusive to platforms with a touchscreen and no mouse.** Defaults to `AUTO`.

### Mouse Mode

Allows the mouse to be controlled with a controller by holding L (see the
[controls page](/controls)). Disabling this can prevent the mouse from
interfering with projects that use the L and R buttons.

**Exclusive to platforms with neither a mouse nor a touchscreen.** Enabled by
default.

### Bottom Screen

Whether to show the project on the bottom screen instead of the top.

**Exclusive to 3DS/DS(i)/Wii U.** Disabled by default.

### Debug Overlay

Shows the debug overlay modules (such as FPS) while running the project. Which
modules are shown can be changed in the [Overlay](#overlay) settings. Disabled
by default.

### Unpack Project / Use Unpacked Project

Allows a project to be unzipped.

Unpacked projects allow the project and its assets to exist outside of RAM,
while still increasing performance. They do take up slightly more space, and
they must be unpacked again if the original project file changes. Unpacking can
be aborted while it is in progress.

If the project has already been unpacked, this option will be named **Use
Unpacked Project** instead.

Enabled by default for `.sb3` files on PC, Switch, Wii U, PS4, and Playdate.
Disabled by default otherwise.

### Runtime

The runtime to use while running the project. Can be either `JIT`, `Bytecode`,
or `Interpreter`.

JIT has the highest performance, but isn't supported for all platforms.
Interpreter should only be used for troubleshooting or if the platform doesn't
support anything else, as it is much slower than the other runtimes.

Defaults to Interpreter on PSP, GameCube, and DS(i), JIT for platforms that
support it, and Bytecode for everything else (including Playdate).

The `--runtime` command line flag can be used to override this setting on
platforms that support command line arguments.

### Image Quality

The quality level of bitmap images, and vector images (SVGs) if
`High Quality SVGs` is disabled. Can be either `High`, `Medium`, or `Low`.

- `High`: Best image quality, but uses more RAM.
- `Medium`: Images are compressed to RGBA4 for images with transparency, or
  RGB565 otherwise. A good middle ground.
- `Low`: Images are compressed, and bitmap images are reduced to half size. Uses
  the least RAM, but looks the worst.

The default depends on the platform:

- `Low`: GameCube, DS, 3DS, PSP, and Playdate
- `Medium`: Wii and Vita
- `High`: Everything else

### Cache Images to Storage

Caches images to your device's storage. Cached images load much faster, but take
up storage space. Not available on Playdate, DS, Original Xbox, Xbox 360, or
Flatland.

Enabled by default on all supported platforms.

### Accurate Floats

Makes the JIT do accurate double precision math using software routines, which
is slower. Only shown on platforms that don't have a double precision FPU, such
as PSP and Playdate.

### High Quality SVGs

Whether to resize vector images (SVGs) as they are scaled, so they stay sharp.
Disabling this is faster, but may cause some images to look blurry.

Defaults to the same value as
[Unpack Project](#unpack-project-use-unpacked-project). Disabled by default on
Playdate.

### Accurate Pen

Determines whether the pen has rounded edges or flat edges. Rounded edges are
more accurate, but cause a significant performance hit.

- Enabled: The pen has round edges.
- Disabled: The pen has flat edges.

Enabled by default.

### Accurate Collision

Determines the behavior of the ::sb touching [ v]:: block.

- Enabled: The standard behavior that matches Scratch. Collisions are
  pixel-perfect, but are slower.
- Disabled: Collisions are determined by the bounding box (edges) of the
  sprite's costume. Increases performance at the cost of potentially breaking
  projects that use it.

Enabled by default, except on DS(i), 3DS, PSP, and Playdate.

### Warp Timer

If this is enabled, scripts will check if they've been running for a long time
(500 ms), and run at a low framerate instead of getting stuck until the loop
finishes.

This can fix crashes/freezes related to infinite loops, but it may also cause a
performance impact. It is enabled by default.

### Record a Replay

Records everything that happens in the next run of the project so that it can be
played back later, for example to reproduce a bug. Recordings are saved
automatically when the project stops and can be found in the project's
[Replays](#replays) menu.

From there, replays can be played, renamed, and deleted. While watching a
replay, the pause menu allows you to step forward by 1 or 10 frames and, if
**Real-Time Playback** is enabled, change the playback speed. If the project
runs differently than when it was recorded, you will be told which frame it went
out of sync on.

### Keep Project in RAM

Whether or not to store the project in RAM. This can boost performance when
loading a new costume or sound, but may cause problems on lower-end platforms.
Only shown if the project is not unpacked.

Enabled by default on all platforms except for DS(i), GameCube, PSP, and
Original Xbox. On 3DS it is only enabled by default on New 3DS.

### Playdate Settings

These settings are exclusive to Playdate.

#### Crank

How the crank is used. Can be `None` (default), `Horizontal`, `Vertical`, or
`Both Axes`.

- `Horizontal`/`Vertical`: Turning the crank moves the mouse along that axis.
- `Both Axes`: Turning the crank moves the mouse horizontally (or vertically
  while holding B), and A clicks while the crank is undocked.

In the menus, the crank is always used to switch between tabs.

#### Dithering

How colors are converted to the Playdate's 1-bit display. Can be `Ordered`,
`Coarse Ordered`, `Error Diffusion`, or `Threshold`. Defaults to `Ordered`.

#### 1-Bit Brightness

Makes the dithered image darker or lighter. Can be `Darkest`, `Darker`,
`Normal`, `Lighter`, or `Lightest`. Defaults to `Normal`.

## Global Settings

These settings can be found on the main menu. They apply to all projects.

### Language

The language to display the menus in.

### Set Screen Safe Area

Opens a screen that lets you adjust the safe area of the screen, in case parts
of the menu are cut off on your display. Not available on DS(i), 3DS, PSP, Vita,
or Playdate.

### Audio

Whether or not audio is enabled. Enabled by default. Audio can have significant
overhead on some platforms like DS(i) or Playdate.

### Menu Music

Whether or not to play music while in the main menu. Enabled by default.

### Seasonal Features

Whether or not to enable seasonal splash texts and menu music around certain
holidays or events. Enabled by default.

### Custom Project Path

Allows changing the path where Scratch Everywhere! looks for project files. This
is usually a path relative to the root of the default storage device (such as
the console's SD card). Only shown on platforms where the project path is not
the same as the settings path.

#### Change Project Path

Change the path that Scratch Everywhere! uses.

### Clear Cache

Deletes the cache (icons, images, bytecode, etc.). The current size of the cache
is displayed next to the button.

### Overlay

Configures the modular debug overlay. Each module can be set to `Never`,
`Always`, or `Debug Overlay` (only when the project's
[Debug Overlay](#debug-overlay) setting is on), moved between the left and right
sides of the screen, and reordered. **Reset Layout** restores the default
layout.

The available modules are:

- **Recording Info** and **Replay Info:** The status of the current
  [replay](#record-a-replay).
- **FPS:** The current framerate. Can optionally show the average, lowest, and
  highest framerate.
- **Memory:** The amount of memory used and free. Can optionally show a bar
  breaking down what the memory is used for.
- **Script Time** and **Frame Time:** How long scripts and rendering take each
  frame.
- **Sprites:** The number of sprites and clones.
- **Runtime:** The runtime being used, and the number of threads.
- **Passes:** The number of times scripts are run per frame.
- **Turbo:** Whether Turbo Mode is on.

### Default Project Settings

Opens the project settings menu, but changes the default values that are used
for every project that hasn't had that setting changed.

### Custom Project Username

Whether or not to replace the default username (your user/device name) with a
custom one when using the ::sb username:: block.

#### Change Username

The custom username to be displayed.

### Use DECtalk / SharpVox For Text-to-Speech

Enables the local text-to-speech engine for text-to-speech if the platform
supports it. Depending on how Scratch Everywhere! was built, this is either
DECtalk or [SharpVox](https://github.com/dectalk/SharpVoxTTS).

### Renderer

Select a different renderer to use. Can help with troubleshooting. Only
renderers that work with the selected [window backend](#window-backend) can be
chosen.

### Window Backend

Select a different windowing backend to use. Can help with troubleshooting.

### Audio Backend

Select a different audio backend to use. Can help with troubleshooting.

### Controller Deadzone

How far the analog sticks have to be moved before they register. Can be between
10% and 60%. Defaults to 30%.

### Discord Presence

Whether or not to show the project you're playing as your Discord status. Only
available on PC builds that were built with Discord Rich Presence enabled.
Enabled by default.

### Show Free Heap in Memory Warning

Scratch Everywhere! warns you when a project is close to using all of the
device's memory. This option additionally shows how much of the memory is unused
heap space in that warning. Disabled by default.

## Pause Menu Settings

These settings are found in the pause menu (accessible by holding Start for 3
seconds, or by selecting Pause in the system menu on Playdate).

### Unpause Project

Closes the pause menu and resumes the project.

### Click Green Flag / Click Stop Button

Clicks the green flag or the stop button of the project.

### Turbo Mode

Enables Turbo Mode, which removes some script delays, causing projects to run
much faster.

### Exit Project

Stops the project and returns to the menu. While watching a replay, this is
named **Stop Replay**.
