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
- Execute `npm install` at the project root
- By default a proxy fetch the assets from the server so everyone don't have to bother setting everything up. Once you have generated your local assets, open `vite.config.ts` and comment out `proxy`.

## Scenes
### Folder: `static/<language>/scenes` 
The full translations are in this repository, to generate the scenes files you just need to go to [tools/script-convert/index.js](https://github.com/requinDr/tsukiweb-public/blob/main/tools/script-convert/index.js) and execute `node index.js`. Il will create and place every scenes in their respective folder.


## Images

> [!NOTE]
> At the moment we have every images in .webp and .avif. If you plan on playing with an up to date browser, you can skip generating the .webp.

### Folders: `static/<language>/image`, `image_thumb`, `image_x2`   
1) Make the sprites transparent  
Move the `tachi` folder images from the original game to [tools/sprites-transparency/input](https://github.com/requinDr/tsukiweb-public/blob/main/tools/sprites-transparency) and execute `node index.js`.  
The result in the `output` folder is what we'll use as the `tachi` folder in the next steps.

2) Place the 3 folders from the original game, `bg`, `event` and `tachi`, inside [tools/convert-images/input](https://github.com/requinDr/tsukiweb-public/blob/main/tools/convert-images)

3) Generate the upscaled images for `bg`, `event` and `tachi`  
To upscale we use [waifu2x](https://github.com/lltcggie/waifu2x-caffe/releases).  
Execute
```
waifu2x-caffe-cui.exe -i "input_folder" -o "output_folder" -m noise_scale -n 1 -s 2 -b 8 -p cudnn -model_dir models-cunet
```  

Once done, place the output_folder content inside [tools/convert-images/input_x2](https://github.com/requinDr/tsukiweb-public/blob/main/tools/convert-images)   

4) Execute `node index.js` in [tools/convert-images](https://github.com/requinDr/tsukiweb-public/blob/main/tools/convert-images)

5) Move the 3 generated folders inside `output` to `public/static/jp`

### Folder `static/<language>/flowchart-spritesheet`
Execute `node index.js` in [tools/generate-thumbnails](https://github.com/requinDr/tsukiweb-public/blob/main/tools/generate-thumbnails). It will create all thumbnails in the correct folders.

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