As we like the project and don't want it to end sooner than needed, we aren't sharing the original ressources.
But some might be interested in reproducing every files or know what settings were used.

Global structure
```
public/static/
├─ jp/
│  ├─ CD_everafter/
│  ├─ CD_original/
│  ├─ CD_tsukibako/
│  ├─ flowchart-spritesheet/
│  ├─ image/
│  │  ├─ bg/
│  │  ├─ event/
│  │  ├─ tachi/
│  ├─ image_thumb/
│  │  ├─ .../
│  ├─ image_x2/
│  │  ├─ .../
│  ├─ scenes/
│  ├─ wave/
├─ en-mm/
├─ .../
```
A few things to know before:  
- Every translation work with a system of fallback. We aren't duplicating ressources, what isn't found in the english folder will be taken from jp (eg the images and sound).
- The folders were originally named to be coherent with the original game folders name.
- The following is meant to be placed in the `jp` folder.

## Scenes text
### Folder: `static/<language>/scenes` 
The full translations are in this repository, to generate the scenes files you just need to go to `tools/script-convert/` and execute `node tsukihime.js`. Il will create and place every scenes in their respective folder.
> As mentioned at the beginning, if you plan to play in Japanese you will need to get the `fullscript_jp.txt` yourself from the original game you bought.

## Images
At the moment we have every images in .webp and .avif.
> If you plan on playing with an up to date browser, you can skip generating the .webp.

The following assume you have extracted the assets from your game and that you were able to get the sprites (tachi folder) with transparency... They are jpg with their mask on the right side. I did it with photoshop, but I hope to make a script later.

### Folder: `static/<language>/image`  
It contains 3 folders, `bg`, `event` and `tachi`, same as the original.  
We need to convert them to .avif, which is a newer image file format. It keeps files light while keeping a great quality. It does both better than webp.
To batch convert I use the free [xnconvert](https://www.xnview.com/fr/xnconvert/)  
Here are the settings:
```
  - input: your original bg/event and transparent tachi
  - output:
    - Format: avif
    - Settings: Format 444, Speed 1, Color min 0 max 20, Alpha min 0 max 50
```
### Folder: `static/<language>/image_thumb`  
Same structure as `image`.  
Here are the settings:
```
  - input: your original bg/event and transparent tachi
  - output:
    - Format: avif
    - Actions: activate Resize and put width 200px, no gamma correction, Lanczos
    - Settings: Format 444, Speed 1, Color min 0 max **55**, Alpha min 0 max 50
```
### Folder: `static/<language>/image_x2`  
Same structure as `image`.  
These are upscaled images. To upscale I use [waifu2x](https://github.com/lltcggie/waifu2x-caffe/releases).  
waifu2x settings:  
```
  - Input: your original bg/event and transparent tachi
  - Ouput: png
  - bits: 8
  - conversion mode: noise reduction and size increase (not sure about the english name, but at the moment it's the first option)
  - noise reduction: 1
  - size increase: 2
  - Model: cUnet  
```

Once done we convert them to avif, same as before:  
settings:
```
  - input: your original bg/event/tachi
  - output:
    - Format: avif
    - Settings: Format 444, Speed 1, Color min 0 max **50**, Alpha min 0 max 50
```

### Folder `static/<language>/flowchart-spritesheet`
Go to `tools/generate-thumbnails` and execute `node generate_spritesheets.js`. It will create all thumbnails in `output folder`, you just need to move them to `static/jp/flowchart-spritesheet`

## Audio
### Folders `static/<language>/CD_everafter`, `.../CD_original`, `.../CD_tsukibako`
> The following assume you have bought the CD and have the tracks in .flac. If you aren't sure you have the right files you can [listen to them](https://downloads.khinsider.com/game-soundtracks/album/ever-after-music-from-tsukime-reproduction)

We need to convert the .flac files to .opus. At the moment it seems to be the best audio format for the web.
For that I used the official tool: [opus-codec.org](https://opus-codec.org/downloads/)  
Here is my .bat script to convert them all in one go.
```bat
@echo off
setlocal enabledelayedexpansion

for %%f in (*.flac) do (
    set "input=%%f"
    set "output=%%~nf.opus"
    opusenc.exe --music --bitrate 96 "!input!" "!output!"
)

endlocal
pause

```

Then, thanks to Safari that doesn't support playing opus files directly, we need to put them in a .webm container.  
To do that I use [ffmpeg](https://www.ffmpeg.org/download.html) 7.0.2 (but any newer version should work the same).
Once more here is my .bat script (don't forget to change the ffmpeg_path to match yours).
```bat
@echo off
setlocal enabledelayedexpansion

rem Define the path to ffmpeg executable
set ffmpeg_path="ffmpeg-7.0.2-essentials_build/bin/ffmpeg.exe"

rem Loop through all .wav files in the current directory
for %%f in (*.wav) do (
    set "input=%%f"
    set "output=%%~nf.webm"
    !ffmpeg_path! -i "!input!" -c:a libopus "!output!"
)

endlocal
pause
```

### Folder `static/<language>/wave`
They are the sound effects. Once extracted from your game, we will use ffmpeg again. Here is my .bat script
```bat
@echo off
setlocal enabledelayedexpansion

rem Define the path to ffmpeg executable
set ffmpeg_path="ffmpeg-7.0.2-essentials_build/bin/ffmpeg.exe"

rem Loop through all .wav files in the current directory
for %%f in (*.wav) do (
    set "input=%%f"
    set "output=%%~nf.webm"
    !ffmpeg_path! -i "!input!" -c:a libopus "!output!"
)

endlocal
pause
```

At the moment of writing, both wave and CD folders have .mp3 and .wav files fallbacks, but I plan on removing them, they are inefficient and are currently used 0% of the time