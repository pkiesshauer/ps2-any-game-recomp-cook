# PS2: try any game (experimental)

A [Recomp Cook](https://github.com/pkiesshauer/recomp-cook) recipe that tries to turn your own **PlayStation 2** disc into a Windows program. It builds exoteric33's [ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp) (MIT) on your PC and runs its own steps: read the disc, translate the game's code to C++, test-run it to find code it missed, and compile it.

**This is an experiment.** Some games run well, many don't yet. There's nothing to configure per game: if a game doesn't start or looks wrong, that game probably isn't supported by ps2-native-recomp yet. Its README lists [what runs](https://github.com/exoteric33/ps2-native-recomp#what-runs).

**No game files are included or downloaded.** You need your own disc as an `.iso` file. Everything built from it stays on your PC. Don't share the finished folder: it contains a translation of the game's program code.

## What you need

- Windows 10 or 11, 64-bit, a graphics card with DirectX 12 or Vulkan
- Your own PS2 disc as an `.iso`
- Recomp Cook 0.11.0 or newer
- About 6 GB of free space on drive C: while building, and an internet connection. Recomp Cook downloads its portable build tools (about 330 MB) and shows you the list first. The build also downloads wgpu-native, SDL2 and DXC from their own release pages.

## How to use it

1. Add the `.recipe` to Recomp Cook, choose your `.iso` and an output folder, and click **Run**. A build takes 5 to 20 minutes.
2. Open the new `PS2 <serial>` folder in your output folder and start **Play.cmd**.
3. Keep the `.iso` where it is: the game reads it while you play.

In the game: **F1** shows the keys and the quick menu, **F5**/**F8** quick save and load, **F11** full screen. A controller works too. Saves are in `game\memory-card.ps2`.

The folder also has a copy of the compiler (about 410 MB): parts of the game the build didn't reach are translated while you play, which can pause the game for a few seconds the first time. They're kept for the next start.

## Settings

- **Widescreen (16:9)**: looks for a widescreen patch for the game in [PCSX2's community patches](https://github.com/PCSX2/pcsx2_patches) and builds it in. It's downloaded on your PC during the build. Without one the game stays 4:3.
- **Resolution**: 1× to 4× the PS2's. Change it later in `Play.cmd` (`PS2_SCALE`).
- **Test runs** (advanced): how often the build test-runs the game to find code it missed. More can help a game that stops at startup.

## What's in this repository

`recipe/` is the recipe: `recipe.json` and `build.sh`. A recipe for one game can use the same `build.sh` with a `game.sh` beside it, for what that game needs beyond the defaults (see the Warriors Orochi native recipe).

## Licence

MIT, see [LICENSE](LICENSE). ps2-native-recomp is MIT too. The tools and libraries downloaded during the build keep their own licences.
