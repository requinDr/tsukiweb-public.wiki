As we like the project and don't want it to end sooner than needed, we aren't sharing the original resources.
Some people might be interested in reproducing every file or knowing what settings were used, so this documents that process.

Global structure:
```
public/static
├─ jp
│  ├─ CD_everafter
│  ├─ CD_original
│  ├─ CD_tsukibako
│  ├─ images
│  │  ├─ bg
│  │  ├─ event
│  │  ├─ tachi
│  ├─ images_thumb
│  │  ├─ bg
│  │  ├─ event
│  │  ├─ tachi
│  ├─ scenes
│  ├─ wave
│  ├─ wave_pd
├─ en-mm
├─ ...
```
Every translation works with a system of fallback. The origin for all translations is the `jp` folder. What does not need to be modified for a language (e.g., sounds and images) will use the fallback language files, defaulting to the Japanese ones.

More info on adding a new translation can be found [here](https://github.com/requinDr/tsukiweb-public/wiki/Adding-a-translation).


## Prerequisites
- Get a copy of the original game and extract `arc.sar`
  - You can extract it by executing `node index.ts` inside [tools/helpers/extract-sar](https://github.com/requinDr/tsukiweb-public/tree/main/tools/helpers/extract-sar)
  - All languages except Japanese are in this repository. If you plan on playing in Japanese, place `nscript.dat` in [tools/helpers/extract-dat](https://github.com/requinDr/tsukiweb-public/tree/main/tools/helpers/extract-sar) and execute `node index.ts`
- Node `22.18+`
- Execute `npm install` at the project root
- By default a proxy fetches the assets from the server so that everyone don't have to bother setting everything up. To disable the proxy and use your local assets, open `vite.config.ts` and comment out `proxy`


## Scenes
### `static/<language>/scenes` 
The full translations are in this repository, to generate the scene files you just need to go to [tools/helpers/convert-scripts](https://github.com/requinDr/tsukiweb-public/blob/main/tools/helpers/convert-scripts) and execute `node index.js`. Il will create and place every scene in their respective folder.


## Images

> [!NOTE]
> At the moment the website has every images in `.avif` and an available fallback to `.webp`. However, in our testing for these particular images, `.avif` looks better and produce smaller files. Most of the tools here don't generate `.webp` at all.


### `static/jp/images`, `static/jp/images_thumb` 
1) Make the sprites transparent  
   - Move the `tachi` folder images from the original game to [tools/helpers/transform-sprites/tachi](https://github.com/requinDr/tsukiweb-public/blob/main/tools/helpers/transform-sprites)
   - Execute `node index.ts`
   - This applies transparency to every images inside the `tachi` folder. Take this transformed folder to the next step.

2) Place the 2 folders from the original game, `bg` and `event`, as well as the `tachi` folder from Step 1, inside [tools/helpers/convert-images/input](https://github.com/requinDr/tsukiweb-public/blob/main/tools/helpers/convert-images)

3) Generate the upscaled images  
   - To upscale we use [waifu2x](https://github.com/lltcggie/waifu2x-caffe/releases)
   ```
   waifu2x-caffe-cui.exe -i "tools/convert-images/input" -o "tools/convert-images/input_x2" -m noise_scale -n 0 -s 2 -b 8 -p cudnn -model_dir models-cunet
   ```

4) Execute `node index.ts` in [tools/helpers/convert-images](https://github.com/requinDr/tsukiweb-public/blob/main/tools/helpers/convert-images)

5) Generated files have been automatically moved to the destination folders in `public/static/jp`


### `res/flowchart-spritesheets`
Execute `node index.ts` in [tools/helpers/generate-thumbnails](https://github.com/requinDr/tsukiweb-public/blob/main/tools/helpers/generate-thumbnails). It will create all thumbnails in the correct folders.


## Audio
We convert the audio files to `.opus`. At the moment it seems to be the best audio format for the web.  
To improve compatibility with some Safari versions, we have to put the `.opus` files in a `.webm` container.

To do that we use [FFmpeg](https://www.ffmpeg.org/download.html) 7.0.2 (but any newer version should work the same). 

### `static/jp/CD_everafter`, `static/jp/CD_original`, `static/jp/CD_tsukibako`
> [!TIP]
> We recommend getting the .flac version of the tracks for better quality. They are in the audio CD you may have bought. If you aren't sure you have the right files you can [listen to them](https://downloads.khinsider.com/game-soundtracks/album/ever-after-music-from-tsukime-reproduction).

Here is a `.bat` script to convert all files in one go:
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
The output should be `track01.webm`, `track02.webm` ..., `track10.webm`


### `static/<language>/wave`
These folders contain the sound effects. Once extracted from your game (it's the `wave` folder), we use FFmpeg again to convert them. You can reuse the `.bat` script above.


### `static/<language>/wave_pd`
These folders contain the sound effects for Plus-Disc, and they work exactly the same as the sound effects in /wave.