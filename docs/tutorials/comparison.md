---
label: Comparison
description: Learn how to compare different video sources
image: /static/comparison/kevin.gif
---

# Comparison

Quality comparisons allow you to evaluate different video sources/releases and identify differences in visual quality, helping determine which source provides the best experience.  
This guide covers how to set up and use [VSView](https://jaded-encoding-thaumaturgy.github.io/vs-view/) with [VapourSynth](https://github.com/vapoursynth/vapoursynth) to create accurate comparisons.

## Installing

+++ uv [!badge icon=":heart:" variant="info"]

- Install [`uv`](https://docs.astral.sh/uv/getting-started/installation/)

- Make a folder that will contain all your comping related files

- Open your terminal in said folder and type `uv venv` and hit enter. 

- Paste the command below and hit enter again to install all the dependencies.
```py
uv pip install vsview[full] vsjetpack[full] awsmfunc vsfpng lvsfunc --extra-index-url https://jaded-encoding-thaumaturgy.github.io/vs-wheels/simple
```

+++ pip

- Install [`Python`](https://www.python.org/downloads/)

- Open your terminal, paste the command below, and hit enter to install all the dependencies.
```py
pip install vsview[full] vsjetpack[full] awsmfunc vsfpng lvsfunc --extra-index-url https://jaded-encoding-thaumaturgy.github.io/vs-wheels/simple
```
+++

!!! December 2026 Update

The initial script and many of the filters below have been updated, make sure you update your existing scripts accordingly.
!!!


## Scripting

In order to create a comparison, you will need to create a VapourSynth script.

Create a file called `comp.py`. Launch it in your favorite text editor and add sections as desired:

==- :icon-file-code: Initial script [!badge variant="danger" text="Required"]

The following `comp.py` script loads your sources into the previewer.

!!!
Make sure to comment (add `##` to the beginning of the line) and uncomment lines as needed.
!!!

```py
## Dependencies: Allows VSView to run [required; do not remove]
from pathlib import Path
from vstools import vs, core, depth, Matrix, Transfer, Primaries, Range, FieldBased, ChromaLocation, join, Timecodes
from vssource import FFMS2, LSMAS
from vskernels import Point, EwaLanczosSharp, Hermite
from vsdeinterlace import vfm, vdecimate
from awsmfunc.types.placebo import PlaceboColorSpace as ColorSpace
from awsmfunc.types.placebo import PlaceboTonemapFunction as Tonemap
from awsmfunc.types.placebo import PlaceboGamutMapping as Gamut
from awsmfunc.types.placebo import PlaceboTonemapOpts
from vsview import set_output
ewalanczossharp = EwaLanczosSharp()
ewalanczossharp.scale_function = core.vszip.Resample

## File paths: Hold Shift and Right-click your file, select copy as path, and paste it here. Change FFMS2 to LSMAS if you encounter any issues
clip1 = FFMS2.source(r"C:\Paste\File\Path\Here.mkv")
clip2 = FFMS2.source(r"C:\Paste\File\Path\Here.mkv")
clip3 = FFMS2.source(r"C:\Paste\File\Path\Here.mkv")

## Source: Name of the source
source1 = "FirstSourceName"
source2 = "SecondSourceName"
source3 = "ThirdSourceName"

## <Additional comp settings>
## Place any additional settings you want to use in your comp here
## <End of additional comp settings>

## Output: Comment/uncomment as needed depending on how many clips you're comparing
set_output(clip1, source1)
set_output(clip2, source2)
set_output(clip3, source3)
```

{.compact}
Section             | Description
--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------
**Dependencies**    | Dependencies required to create comparisons in VSView
**File paths**      | The location of your source file
**Source**          | The source name. This should be the name of the encoder (*not* muxer) or the specific source used for untouched releases (e.g. Beatrice-Raws, JPN BD, DSNP)
**Output**          | Parameter that allows clips to appear in VSView
==-
==- VFR Handling [!badge variant="secondary" text="Optional"]

If one of your sources is VFR, you need to make a some adjustments for it to sync correctly.

#### 1. Generate timecodes when indexing

Replace the FFMS2.source line:

```python
clip1 = FFMS2.source(r"C:\Paste\File\Path\Here.mkv")
```

With the following:

```python
clip1_path = r"C:\Paste\File\Path\Here.mkv"
timecodes_file = Path.cwd() / "timecodes" / f"{Path(clip1_path).stem}_timecodes.txt"
clip1 = FFMS2.source(clip1_path)
if not timecodes_file.is_file():
    timecodes_file.parent.mkdir(parents=True, exist_ok=True)
    timecodes = Timecodes.from_clip(clip1)
    timecodes.to_file(timecodes_file)
else:
    timecodes = Timecodes.from_file(timecodes_file, clip1)
```

#### 2. Use timecodes in set_output

Replace the set_output line:

```python
set_output(clip1, source1)
```

With the following:

```python
set_output(clip1, source1, framedurs=timecodes)
```

This will generate a timecodes file and store it in `timecodes/filename_timecodes.txt`. The first run may take a few minutes to generate.
When dealing with VFR content make sure all your frames are in sync before uploading.

==-

## Filters

!!!warning
Note the order of the following filters. They **must** be used in the exact order shown, and the Subsampling filter **must** be used.
!!!

### Inverse Telecine

IVTC filter to convert telecined clips (usually 30 fps interlaced video) to the original framerate (24 fps progressive).

```py
clip1 = vdecimate(vfm(clip1))
```

### FieldBased

Tags progressive content in interlaced container as progressive for correct chroma upscaling.

```py
clip1 = FieldBased.PROGRESSIVE.apply(clip1)
```

### Chroma Location

Changes the chroma location, only use when the source has incorrect metadata.

```py
clip1 = ChromaLocation.CENTER.apply(clip1)
```

## Subsampling [!badge variant="danger" text="(Required)"]

Converts the clip to 444, upscaling the chroma planes with EwaLanczosSharp antiring=0.6 (to match mpv high-quality). Do not use if your clip is already 444.

```py
clip1 = join(clip1, ewalanczossharp.scale(clip1.std.GPUUpload(), format=vs.YUV444PS, antiring=0.6).std.GPUDownload())
```

### Frame Rate

Sets the source frame rate (fps) based on fractional input (`fpsnum`/`fpsden`). For example, `fpsnum=24000` and `fpsden=1001` forces the clip frame rate to 23.976 fps. *This should be used on sources that have different frame rates that don't automatically stay in sync. If they do stay in sync, note that the source has dropped or duplicate frames.*

```py
clip1 = core.std.AssumeFPS(clip1, fpsnum=24000, fpsden=1001)
```

### Trimming

Removes the first *n* frames from the source. For example, `[24:]` will skip the first 24 frames and start the source at frame 25. *This should be used on sources that are out of sync.*
To get the frame difference, find a unique frame (e.g. scene changes) in the correct and incorrect source. Note the frame numbers each one begin at, then set the difference of the two for the incorrect source.

```py
clip1 = clip1[24:]
```

!!!secondary
For more advanced trimming such as chaining, splicing, and looping, see [Vapoursynth's docs](https://www.vapoursynth.com/doc/pythonreference.html#slicing-and-other-syntactic-sugar).
!!!

### Cropping

Crops the source video by *n* pixels from the selected side. For example, `left=20` will remove 20 horizontal pixels starting from the left side. *This should be used on sources that use letterboxing or other form of borders.* Make sure to check for variable aspect ratios throughout the file and only crop the smallest border.

```py
clip1 = core.std.Crop(clip1, left=240, right=240, top=0, bottom=0)
```


### Color Spaces

Sets the correct color information, should be used on sources with incorrect/missing metadata.

```py
clip1 = Primaries.BT709.apply(Transfer.BT709.apply(Matrix.BT709.apply(clip1)))
```
==- Example adjustments

HD BD/WEB
```py
clip1 = Primaries.BT709.apply(Transfer.BT709.apply(Matrix.BT709.apply(clip1)))
```

NTSC DVD
```py
clip1 = Primaries.ST170_M.apply(Transfer.BT601.apply(Matrix.ST170_M.apply(clip1)))
```

PAL DVD
```py
clip1 = Primaries.BT470_BG.apply(Transfer.BT601.apply(Matrix.BT470_BG.apply(clip1)))
```

HDR
```py
clip1 = Primaries.BT2020.apply(Transfer.ST2084.apply(Matrix.BT2020_NCL.apply(clip1)))
```

HD BD/WEB with incorrectly tagged matrix (Reds/greens will look off)
```py
clip1 = Primaries.BT709.apply(Transfer.BT709.apply(Matrix.ST170_M.apply(clip1)))
```

HD BD/WEB with incorrectly converted matrix (Inverse of the above, use this if that method makes colors look worse)
```py
clip1 = Point().resample(clip1, matrix=Matrix.ST170_M, format=vs.YUV444PS)
clip1 = Matrix.BT709.apply(clip1)
```
===

### Double-Range Compression

Reverses Double-Range Compression to fix washed out colors.

```py
clip1 = depth(Range.LIMITED.apply(depth(clip1, 16, range_in=Range.LIMITED, range_out=Range.FULL)), 32)
```
Sets the range as full for incorrectly tagged sources to fix blown out highlights and crushed blacks.
```py
clip1 = depth(Range.FULL.apply(depth(clip1, 16)),32)
```

### Clipping
Sometimes an HDR source will be mostly or even entirely within the SDR range, often seen with anime on Netflix. In these cases you can clip the source to get an exact match to SDR, unlike with traditional tonemapping.
Clipping should always be attempted first before resorting to tonemapping, even if some highlights get blown out. You may also need to apply a 0.92  [gamma adjustment](#gamma) afterwards.

Clip HDR source to SDR
```py
clip1 = Point().resample(clip1, matrix=Matrix.BT709, transfer=Transfer.BT709, primaries=Primaries.BT709, format=vs.YUV444PS)
```
Clip DV (Profile 5) source to SDR
```py
clip1args = PlaceboTonemapOpts(source_colorspace=ColorSpace.DOVI, target_colorspace=ColorSpace.HDR10, use_dovi=True)
clip1 = depth(core.placebo.Tonemap(depth(clip1, 16), **clip1args.vsplacebo_dict()), 32)
clip1 = Primaries.BT2020.apply(Transfer.ST2084.apply(Matrix.BT2020_NCL.apply(clip1)))
clip1 = Point().resample(clip1, matrix=Matrix.BT709, transfer=Transfer.BT709, primaries=Primaries.BT709, format=vs.YUV444PS)
```

### Tonemapping

Converts the dynamic range of the source (i.e. HDR/DV -> SDR).

- For converting HDR (washed out colors) -> SDR, set `ColorSpace.HDR10`
- For converting DV (green/purple hue) -> SDR, set `ColorSpace.DOVI`

```py
clip1args = PlaceboTonemapOpts(source_colorspace=ColorSpace.HDR10, target_colorspace=ColorSpace.SDR, tone_map_function=Tonemap.Spline, gamut_mapping=Gamut.Perceptual, peak_detect=True, use_dovi=True, contrast_recovery=0.3 ,dst_max=100)
clip1 = depth(core.placebo.Tonemap(depth(clip1, 16), **clip1args.vsplacebo_dict()), 32)
clip1 = Primaries.BT709.apply(Transfer.BT709.apply(Matrix.BT709.apply(clip1)))
```

### Gamma

Adjusts the gamma level of the video. *Should be used to fix the QuickTime gamma bug (0.88) or similar where one source is brighter than others.*

```py
clip1 = core.std.Levels(clip1, gamma=0.88, planes=0)
```

### Debanding

Otherwise competitive sources with obvious banding should be debanded to see how they'd fare with [mpv's](/tutorials/mpv/) built-in deband filter. The debanded clip should *never* replace the original. Instead, it should be added as an additional node.

```py
clip1 = core.vszip.DebandPlacebo(clip1, threshold=48 / 16.384, grain=32 / 8.192)
```

### Scaling

Upscales lower resolution sources to match the highest resolution source. **(Recommended)**
  ```py
  clip1 = Point().resample(clip1, format=vs.RGBS)
  clip1 = ewalanczossharp.scale(clip1, 3840, 2160, sigmoid=True, antiring=0.6)
  ```

Downscales higher resolution sources to match a lower resolution source. **Only use this for demonstrative purposes**
  ```py
  clip1 = Hermite().scale(clip1, 1920, 1080, linear=True)
  ```

## Running

+++ uv

To run your comparison script, launch a terminal window in your comp folder and run the following:

```powershell
uv run vsview comp.py
```

Alternatively, you can create a `comp.bat` file, replacing `C:\path\to\comp.py` with the exact file path to your script:

```powershell
uv run vsview "C:\path\to\comp.py"
```
+++ pip

To run your comparison script, launch a terminal window in your comp folder and run the following:

```powershell
vsview comp.py
```

Alternatively, you can create a `comp.bat` file, replacing `C:\path\to\comp.py` with the exact file path to your script:

```powershell
vsview "C:\path\to\comp.py"
```
+++

## First-time Setup

1. Open the settings menu in the top left

2. Under *Plugins - Comparison*, set the following:
   - Set *TMDB Format name* to `{name} ({year}) - S01E01 - {vs_names}`
   - Enter your [slow.pics](https://slow.pics) credentials (optional)

3. Under *Timeline*
   - Set *Display Mode* to `Time` (optional, but required for VFR)

==- Optional QoL Changes

These are some subjective changes which make skimming around for manual frame selecting easier

1. Open the settings menu in the top left

2. Under *View*, set the following:
    - Untick enable zoom animation

3. Under Shortcuts, set the following:
    - Play/Pause: Ctrl+Space
    - Seek Previous Frame: Shift+Left
    - Seek Next Frame: Shift+Right
    - Seek N Frames Back: Left
    - Seek N Frames Forward: Right
    - Add Current Frame: Space

4. Right click the *Play* button in the bottom left. Set seek step to a random odd number (e.g `97`)
==-

Once complete, close and relaunch VSView to apply these changes.

## Comparing

### Basic Keybinds

For the purpose of making comparisons, you will only need the following binds:

Key                        | Action
---------------------------|------------------------------------------------------------------
`Left` | Moves back 1 frame
`Right`  | Moves forward 1 frame
`Shift`+`Left` | Moves back *n* frames (default: *n = 24*)
`Shift`+`Right`  | Moves forward *n* frames (default: *n = 24*)
`Number keys`              | Switches to source *n* (e.g. `2` switches to the second source)
`Ctrl`+`Space`             | Marks the current frame number
`Ctrl`+`P`                 | Opens the plugins window

!!!
If you wish to manually set your keybinds, you can find them under *Settings* -> *Shortcuts*.
!!!

### Capturing

1. Open the *Plugins* window and select the *Comparisons* tab

2. Under *TMDB Name* search for the show/movie and select it, change/remove the episode number if needed

3. Before creating a comparison, skim through all your sources and ensure that they are displaying correctly and stay in sync throughout the entire runtime. Most issues can be fixed using [filters](#scripting) in your comparison script

4. Select the frames to be uploaded. There are multiple methods to doing so:
   - **Manual:** Scrub through the video and mark each frame using `Ctrl`+`Space`
   - **Automatic:** Specify an amount of random frames in the *Plugin* menu and click *Select frames*
   - Frames should ideally show a variety of scenarios (e.g. light/dark, static/high-motion, flat/grainy, etc.). Make sure to include scenes with on-screen text and bright reds when possible
   - An average of 50 frames is recommended, which is the maximum allowed for automatic comparisons. You can still add more manual frames on top of this if needed

5. Hit the *Extract & Upload* button. VSView will automatically screenshot all selected frames and upload a comparison to [slow.pics](https://slow.pics)

## Choosing Sources (Anime)
**The following will help make your comparison as effective as possible**
- Include every available Blu-ray, you generally will need to check U2 (Private tracker)
- If 2 sources have identical video, only include 1 and label it as such (eg JPN/USA BD)
- We generally recommend choosing episode 2 to ensure both the OP and ED are shown
- Include at least 1 web source when available
- Include all relevant encodes, see below

==- Source Hierarchy
+++ Tier 1
**These sources should always be included**
- **Any BD/WEB fansub release**
- Akatomba-Raws
- Beatrice-Raws
- H-Enc
- HQR
- Kagura
- Kawaiika-Raws
- km
- Kuroi-raws
- mottoj
- NanoAlchemist
- neko-raws
- Raws-Maji/KnK
- Salender-Raws
- SCY
- Seicher
- sergey_krs
- SOFCJ-Raws
- UQW
- Urotsuki
- VCB-Studio
- YURASUKA
- Yurasyk/Chyrka
- Yousei-raws
- Zagzad
- `=^_^=`/frost

+++ Tier 2
**These sources should be included when the previous tier is not available, or when the only existing muxes use them**
- Almighty
- ANK-Raws
- CBM
- DmonHiro
- IrizaRaws
- iAHD
- jsum
- Koten_Gars
- kuchikirukia
- Lowpower-Raws
- moscowgolem
- Moozzi2
- philosophy-raws
- ReinForce
- SEV
- Snow-Raws
- UCCUSS

+++ Tier 3
**These sources should generally never be included unless the only existing muxes use them**
- **Any mini-encode**
- **Any re-encode**
- 7³ACG
- AI-RAWS
- Centaurea-Raws
- DarkDream
- DBD-Raws
- Deadmau- RAWS
- FY-Raws
- GHOST
- Salieri
- Shiniori-Raws

+++ Web
**Generally you will only need 1 web source in the comparison, which should be picked in the following order**
1. Crunchyroll (CR) - Should be the latest 8Mbps stream, if not publicly available [check this list](https://bin.theindex.moe/?c7a22bd18ce6d196#9Uxu6xHeZbYTV1wkM3FWhebLiPdUx37XkBQzF7CBvhHG)
1. Disney+ (DSNP)
1. Netflix (NF)
1. Amazon (AMZN)
1. Animation Digital Network (ADN)
1. HIDIVE (HIDI)

==-

## Checking for BD changes

Similar to the main script but for comparing the differences between 2 sources, usually BD vs WEB. You'll want to do as little processing as possible since each step slows down the diffing process, which can take a while depending on your CPU. They must be synced first.

This will show all the frames with differences, from which you can manually go through and select one example frame from each change. False positives like compression and lowpassing may show up which can be ignored (or showcased if that's your intention)

==- :icon-file-code: Diff script


```py
from lvsfunc import FindDiff
from vstools import vs, core, depth, Matrix, Transfer, Primaries, Range, FieldBased, ChromaLocation, join
from vssource import FFMS2, LSMAS
from vskernels import Point, EwaLanczosSharp, Hermite
from vsdeinterlace import vfm, vdecimate
from vsview import set_output
ewalanczossharp = EwaLanczosSharp()
ewalanczossharp.scale_function = core.vszip.Resample

clip1 = FFMS2.source(r"C:\Paste\File\Path\Here.mkv")
clip2 = FFMS2.source(r"C:\Paste\File\Path\Here.mkv")

## clip1 = clip1[24:]

fdiff = FindDiff()
clip1_diff, clip2_diff, diff = fdiff.get_diff_full(clip1, clip2)

set_output(clip1_diff, "FirstSourceName")
set_output(clip2_diff, "SecondSourceName")
set_output(diff, "Diff")
```
==-
