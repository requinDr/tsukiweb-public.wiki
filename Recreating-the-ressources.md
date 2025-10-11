As we like the project and don't want it to end sooner than needed, we aren't sharing the original ressources.
But some might be interested in reproducing every files or know what settings were used.

Global structure
```
public/static
├─ jp
│  ├─ CD_everafter
│  ├─ CD_original
│  ├─ CD_tsukibako
│  ├─ flowchart-spritesheet
│  ├─ image
│  │  ├─ bg
│  │  ├─ event
│  │  ├─ tachi
│  ├─ image_thumb
│  │  ├─ ...
│  ├─ image_x2
│  │  ├─ ...
│  ├─ scenes
│  ├─ wave
│  ├─ wave-pd
├─ en-mm
├─ ...
```
- Every translation work with a system of fallback. The origin for all is the `jp` folder. What does not need to be modified for a language (e.g., sounds and images) will use the fallback language files, defaulting to the Japanese ones. More info [here](https://github.com/requinDr/tsukiweb-public/wiki/Adding-a-translation).
- The folders were originally named to be coherent with the original game folders name.

## Prerequisites
- Get a copy of the original game and extract `arc.sar`. You can use many programs, one of them being [ONScripter Tools](https://kaisernet.org/onscripter/).  
- All languages except Japanese are in this repository. If you plan on playing in Japanese you will need to extract `nscript.dat`, convert it to UTF-8, and rename it to `fullscript_jp.txt`.  
- By default a proxy fetch the assets from the server so everyone don't have to bother setting everything up. Once you have generated your local assets, open `vite.config.ts` and comment out `proxy`.

## Scenes
### Folder: `static/<language>/scenes` 
The full translations are in this repository, to generate the scenes files you just need to go to [tools/script-convert/index.js](https://github.com/requinDr/tsukiweb-public/blob/main/tools/script-convert/index.js) and execute `node index.js`. Il will create and place every scenes in their respective folder.


## Images
At the moment we have every images in .webp and .avif.
> [!NOTE]
> If you plan on playing with an up to date browser, you can skip generating the .webp.

> [!IMPORTANT]
> The following assume you have extracted the assets from your game and that you were able to get the sprites (tachi folder) with transparency. They are jpg with their mask on the right side. You can make them transparent by executing [tools/sprites-transparency/index.js](https://github.com/requinDr/tsukiweb-public/blob/main/tools/sprites-transparency/index.js). Place your tachi files in the input folder, execute and get the result in output.

### Folder: `static/<language>/image`  
It contains 3 folders, `bg`, `event` and `tachi`, same as the original game.  
We need to convert the images to [.avif](#avif)  
To batch convert we use the free [xnconvert](https://www.xnview.com/fr/xnconvert/)  
Here are the settings:
```
  - input: your original bg, event and tachi (transparent)
  - output:
    - Format: avif
    - Settings: Format 444, Speed 1, Color min 0 max 20, Alpha min 0 max 50
```
### Folder: `static/<language>/image_thumb`  
Same structure as `image`.  
Here are the settings:
```
  - input: your original bg, event and tachi (transparent)
  - output:
    - Format: avif
    - Actions: activate Resize and put width 200px, no gamma correction, Lanczos
    - Settings: Format 444, Speed 1, Color min 0 max 55, Alpha min 0 max 50
```
### Folder: `static/<language>/image_x2`  
Same structure as `image`.  
These are upscaled images. To upscale we use [waifu2x](https://github.com/lltcggie/waifu2x-caffe/releases).  
You can use `waifu2x-caffe-cui.exe -i "input_folder" -o "output_folder" -m noise_scale -n 1 -s 2 -b 8 -p cudnn -model_dir models-cunet`  
Or if you want to use the GUI:  
```
  - Input: your original bg, event and tachi (transparent)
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
  - input: your original bg/event and transparent tachi
  - output:
    - Format: avif
    - Settings: Format 444, Speed 1, Color min 0 max 50, Alpha min 0 max 50
```

### Folder `static/<language>/flowchart-spritesheet`
Go to [tools/generate-thumbnails/index.js](https://github.com/requinDr/tsukiweb-public/blob/main/tools/generate-thumbnails/index.js) and execute `node index.js`. It will create all thumbnails in the correct folders.

## Audio
### Folders `static/<language>/CD_everafter`, `CD_original`, `CD_tsukibako`
> [!TIP]
> We recommend getting the .flac version of the tracks for better quality. They are in the audio CD you may have bought. If you aren't sure you have the right files you can [listen to them](https://downloads.khinsider.com/game-soundtracks/album/ever-after-music-from-tsukime-reproduction)

We need to convert the audio files to .opus. At the moment it seems to be the best audio format for the web.  
Thanks to Safari that doesn't support playing opus files directly, we also need to put the opus files in a .webm container.

To do that we use [ffmpeg](https://www.ffmpeg.org/download.html) 7.0.2 (but any newer version should work the same). 

Here is a .bat script to convert all files in one go.
```bat
@echo off
setlocal enabledelayedexpansion

for %%f in (*.flac *.ogg *.wav) do (
  set "input=%%f"
  set "output=%%~nf.webm"
  ffmpeg.exe -i "!input!" -c:a libopus -b:a 96k -vbr on -mapping_family 0 -compression_level 10 -application audio -map_metadata -1 -f webm "!output!"
)

endlocal
pause
```
The output should be `track01.webm`, `track02.webm`...

### Folder `static/<language>/wave`
They are the sound effects. Once extracted from your game, we will use ffmpeg again to get them in opus inside a webm container.  
You can reuse the bat script above.


### Folder `static/<language>/wave-pd`
Sound effects for Plus-Disc, work the same as /wave.