# th07-3ds

I use AI for translation. Sorry for my poor English!

Nintendo 3DS port of Touhou 7, based on the portable TH07 decompilation
(th07-portable) with the TH06 3DS port as a rendering reference. The renderer
was replaced with a Citro3D backend for the PICA200.
It runs fine on the New 3DS, but it might be a bit iffy on the old 3DS.
This project does not include any game data. You must own the original game.

## Building

Requirements:

- devkitPro with devkitARM, libctru and Citro3D
- SDL2, SDL2_image and SDL2_ttf for 3DS
- OpenDSP (bundled in `refs/OpenDSP`, installed by the dependency script)

The SDL libraries and OpenDSP can be built from the sources in `refs/`:

```sh
# from a devkitPro msys2 shell
scripts/build-deps-win.sh
```

Then build the game:

```sh
export DEVKITPRO=/c/devkitpro
export DEVKITARM=$DEVKITPRO/devkitARM
make -j4
```

The output is `th07-3ds.3dsx` (and `th07-3ds.smdh`).

## Installing

Copy the 3dsx to your SD card, and put the game data in `sdmc:/th07/`:

```
sdmc
 |- th07
     |- th07.dat        (contains the .ver file, ANM data, SFX and MIDI BGM)
     |- thbgm.dat       (optional, WAV background music)
     |- msgothic.ttc    (font; msgothic.ttf / kochi-gothic.ttf also work)
     |- score.dat       (optional, to keep existing scores)
```

 `thbgm.dat` can be omitted, in which case the game uses
MIDI mode (currently silent on the 3DS).

The game also looks in `sdmc:/3ds/th07/` if the first folder does not exist,
and otherwise falls back to the current working directory of the 3dsx.
`th07.cfg`, `score.dat`, replays and `log.txt` are written to the same folder.

## Controls

| 3DS | Action |
| --- | --- |
| A | Shoot |
| B | Bomb |
| L / R | Focus |
| START | Menu / pause |
| X | Skip |
| Y | S |
| D-Pad / Circle Pad | Move |

## Current status

Working:

- Citro3D renderer for TH07's `ZunGraphics` interface
- Textures, sprites, 2D and 3D quad drawing, texture-matrix paths
- Screen-space and projected vertices
- Depth test, alpha test, alpha blending, color/texture combiners
- Fog lookup table derived from the projection matrix
- 3DS hardware input (buttons, D-Pad, Circle Pad)
- 5:3 fullscreen (or centred 4:3 when `windowed` is set in `th07.cfg`)
- Shift-JIS text conversion (generated from Unicode's public mapping data)
- Audio through libctru NDSP and the bundled OpenDSP firmware:
  BGM is streamed from `thbgm.dat`, sound effects are loaded from `th07.dat`

Known limitations:

- Audio, fog and the matrix/depth conventions still need testing on hardware.
- `ReadPixels` is a stub, so screenshots are black.
- The 3D stereoscopic slider and the 800px antialiased mode are not used.

## Credits

- ZUN / Team Shanghai Alice for the original game
- th07-portable (portable TH07 decompilation) https://github.com/some100/th07
- Faveing2's th06-3ds-native (3DS rendering reference)  https://github.com/Faveing2/th06-3ds-native
- devkitPro, libctru, Citro3D, SDL
thank you!
