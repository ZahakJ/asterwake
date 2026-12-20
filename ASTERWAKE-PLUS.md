# Asterwake+

Hey! This is my unofficial build of [Asterwake](https://github.com/Link-248/asterwake) 1.3.4 with a few speed-ups
I made for Ocarina of Time on my AYN Thor. All the real work is the Asterwake developers'. I just pushed a bit more
out of the Thor's GPU. I'd love to get this upstream once it's tidy.

**Download:** [Asterwake+ plus-1](https://github.com/ZahakJ/asterwake/releases/tag/plus-1)

## What's different

- **Guest memory the GPU reads in place** (`DM_VK_GIDENT`, `DM_VK_RAWLOAD=2`, `DM_GUEST_BASE`). The game's memory gets
  imported straight into the GPU with `VK_EXT_external_memory_host`, so a guest address is its GPU address and shaders
  load from it directly. Kokiri standing view at 720p: 44.6 → 40.5 ms GPU, same picture.
- **Instanced draw runs** (`DM_VK_INSTANCE`). Runs of draws that only move vertices get merged into one instanced draw.
- **`DM_VK_TS_GAIN`** scales the GPU time the game reads, so the game's own dynamic resolution reacts sooner.
- **`scene_res.py --levels`** writes your own resolution ladder for the game's dynamic resolution (see below).
- A few profiling switches (`DM_VK_GPUPROF_CS`, `DM_VK_SCENE_LOG`, `DM_VK_ANISO_MAX`, `DM_XP_SHCODE`, `DM_VK_XP_NOBAR`).
  They're off unless you set them, and you don't need any of them to play.
- **A patched Turnip driver comes built in.** It's Asterwake's Universal v3 Turnip (Mesa c5ef4bd) plus
  [one patch](android/tools/thor-turnip/plus/gident-import.patch) that adds `VK_EXT_external_memory_host`.

## How much faster

Ocarina of Time on my Thor, Kokiri Forest:

| Setup | Before | Asterwake+ |
|---|---|---|
| Fixed 720p (Balanced), cap 30, standing | about 21.6 fps | about 24 fps |
| Dynamic resolution 720p to 576p, cap 30, walking | | about 29 fps, far fewer stutters |
| Lighter areas, dynamic resolution | | locked 30 |

The GPU is the limit at 680 MHz, so the busiest spots still dip a bit.

## Install

1. Grab `asterwake-plus-1.apk` from the [release](https://github.com/ZahakJ/asterwake/releases/tag/plus-1) and
   install it. It's a separate app (`dev.nxnative.android.awk`, named **Asterwake+**), so it sits next to the
   official Asterwake and leaves that one alone.
2. Add your game and tap **Prepare**, just like in the official app ([Install](README.md#install)). This build only
   has the Ocarina of Time profile.
3. The first start compiles pipelines for a good while (about 18 minutes on mine). Keep it charging and let it finish.

You need your own game dump, your own `prod.keys` (and `title.keys` if it asks) and firmware, all from your own
Switch. I never share any of those, so please don't ask.

## The driver

You don't need to do anything: the patched Turnip is built in and is the default (**Turnip_c5ef4bd_universal_oq**).
If you ever switch drivers and want it back, the release also has `turnip-c5ef4bd-universal-plus.zip`. Add it with
the game's driver picker like any other driver zip.

## Ocarina of Time settings

In Asterwake+ open Ocarina of Time's game settings:

- **Resolution:** Balanced (native 720p scene).
- **Frame rate cap:** 30.
- **Skip occlusion counts:** on.
- **Advanced › Extra environment:** paste these 5 lines:

```
TU_AUTOTUNE_ALGO=prefer_sysmem
DM_GUEST_BASE=2000000000
DM_VK_GIDENT=1
DM_VK_RAWLOAD=2
DM_VK_INSTANCE=1
```

That's the fixed 720p setup.

## Dynamic resolution (optional)

This lets the game drop from 720p to 576p in heavy views and come back up when it can. It's where the 29 fps walking
number comes from.

The overlay is a tweaked copy of one of the game's own files, so I can't share it. You make it from your own dump on a
PC with Python 3.14:

```
git clone -b asterwake-plus https://github.com/ZahakJ/asterwake
cd asterwake
python3.14 dm/tools/nup.py "/path/to/Ocarina of Time.nup"
python3.14 dm/tools/scene_res.py "/path/to/Ocarina of Time.nup:<the update line nup.py printed>/romfs" out \
  --game 0400486024DEC000 --name drs --levels 0.666667,0.62963,0.592593,0.555556,0.533334
```

That writes `out/drs`. Copy that `drs` folder into the game's pack on the Thor:

```
adb push out/drs /sdcard/Android/data/dev.nxnative.android.awk/files/packs/0400486024DEC000/scene_res/
```

Then add these 2 lines under the other 5 in **Extra environment**:

```
DM_ROMFS_OVERLAY=/storage/emulated/0/Android/data/dev.nxnative.android.awk/files/packs/0400486024DEC000/scene_res/drs
DM_VK_TS_GAIN=55
```

**To turn it off**, delete the `DM_ROMFS_OVERLAY` line. Fixed 720p is back the next time you start the game.

## Updates

The APK is signed with an Asterwake+ key of its own, so later Asterwake+ releases install over this one and keep your
saves. It can't install over the official Asterwake or over a build signed with another key. For those you have to
uninstall the old one first, and that wipes its data, so back up your saves.

## Building it yourself

It builds like Asterwake ([ASTERWAKE.md](ASTERWAKE.md)). From `android/app`:

```
./gradlew apk -PnxApp=awk -PnxLabel='Asterwake+' -PnxGames=0400486024DEC000 -PnxPackStage=<stage> \
  -PnxThorDriver=<patched turnip zip>
```

For the driver, run `android/tools/thor-turnip/universal/build-universal.sh` with
[gident-import.patch](android/tools/thor-turnip/plus/gident-import.patch) applied on top.

Unofficial, not affiliated with Nintendo or the Asterwake developers. GPL-3.0 like Asterwake. The Turnip driver is
Mesa (MIT).
