# Starfield

A Windows screensaver: an original starship cruising through deep space at
warp. It drops out of warp at strange stars, orbits procedurally generated
planets and docks at space elevators. Everything is drawn and its music
synthesized by a single C++ program with no installer and no internet access.

| | |
|---|---|
| ![Docked at a wheel station above an Earth-like world](docs/station.jpg) | ![Streaking through a starfield at warp](docs/warp.jpg) |
| *Departing a wheel station* | *At warp* |
| ![Approaching a space elevator station](docs/elevator.jpg) | ![In orbit over a yellow world](docs/orbit.jpg) |
| *Docking at a space elevator* | *In orbit* |

## Installing

1. Download `Starfield.scr` from the [Releases](../../releases) page, or
   build it yourself (see [Building](#building)).
2. Right-click `Starfield.scr` and choose **Install**.
3. Pick it in **Screen Saver Settings**.

Windows 10 or 11. Windows SmartScreen may warn about an unsigned program the
first time; choose **More info → Run anyway**.

To just watch it, run `Starfield.exe` (or `Starfield.scr /w`) to open it in a
window. Esc closes it, and S saves a JPEG of the screen to your Downloads
folder.

## What you'll see

- It opens with the ship docked at the hub of a rotating wheel of a space
  station, parked between an Earth-like world and its Moon, not far from
  the Moon. The camera starts far off to the side, with the Earth and the
  Moon both in view, and closes in over 30 seconds until the wheel fills
  the screen; then the ship backs slowly out of the hub, heads briskly
  away from the Moon and goes to warp.
- Stars stream past with motion blur and Doppler colour, and the ship flies
  on through drifting nebulae. A chase camera follows an original
  saucer-and-twin-pod starship, registry FSS-908, its engine rings pulsing,
  its red beacon blinking, rows of red tail lights flashing outwards along
  its wings, and ion trails streaming from its exhausts and spine.
- Close passes bend the ship's course by gravity. A very close pass captures
  it: it drops out of warp at a red giant, yellow star, brown dwarf, pair of
  brown dwarfs circling each other, neutron star (one visit in twenty), or
  red giant with a neutron star pulling a stream of gas off it into a
  glowing disc (one in forty). It then shuts down its main engines (until
  its next jump to warp) and descends into a low orbit around one of ten
  kinds of procedural planet, with up to three moons (molten ones round a
  lava world), while the camera follows above and behind it. Planets vary
  in size, and some are huge. After two laps of an inhabited world, or one of an
  empty one, the ship jumps back to warp.
- Brown dwarfs' planets are the most often inhabited, then yellow stars';
  red giants' and neutron stars' never are. Inhabited worlds have fields,
  roads and towns by day and city lights by night. Half of them have a
  space elevator: a tether rising from the surface, with a climber riding
  it, to a station with solar wings and a counterweight above. The ship
  slows to the station, its main engines going dark, and settles onto one
  of its two docking pads on the bottom of its saucer (another ship,
  FSS-117, is docked on the other), while the camera drifts round to look down the
  tether; then it lifts off and heads away. Of the rest, half are wary of
  visitors: once the ship has settled into orbit they send up two spinning
  guide buoys to fly alongside it and escort it away.
- Now and then (about one inhabited world in seven) a dark grey Borg cube,
  five times the ship's length, is circling the planet. As soon as the ship
  has it in sight in orbit, it opens fire. The cube breaks orbit and flees,
  and the ship gives chase, raking it with phasers and pouring photon
  torpedoes into it, each hit leaving it burning, until it blows apart, the
  whole screen flashing blue-white. The ship then heads back to orbit the
  planet and look for survivors.
- Original music, synthesized at startup, crossfades between a cruise theme
  and a calmer orbit theme. If `geoffharvey-starfleet-command-150605.mp3` (or
  whatever `kTrackFile` in `src/music.h` names) is beside the program, it
  plays at warp instead.

## Building

Needs [MSYS2](https://www.msys2.org/) with the UCRT64 toolchain
(`pacman -S mingw-w64-ucrt-x86_64-gcc`), installed in `C:\msys64`. Then run:

```
build.bat
```

This builds `Starfield.scr` (the screensaver) and `Starfield.exe` (the same
program, which opens in a window when double-clicked; Esc closes it, and S
saves a JPEG of the screen in your Downloads folder). It also builds
`StarfieldBorg.exe`, the same program again, which meets a Borg cube at
every planet it visits.

To install it as your screensaver, right-click `Starfield.scr` and choose
**Install**.

## Command line

- `/s` run full screen
- `/p <hwnd>` run in the Screen Saver Settings preview
- `/c` settings (there are none)
- `/w` run in a resizable window
- `/b` run in a window, with a Borg cube at every planet the ship visits
- `/x <name> [seconds]` fly for that many seconds, then save three frames as
  `<name>_0.bmp` .. `<name>_2.bmp`

`shots.ps1` uses `/x` to render test frames as PNGs, and `tools/make_icon.py`
makes `app.ico` from one of them.
