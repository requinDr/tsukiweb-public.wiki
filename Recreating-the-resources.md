As we like the project and don't want it to end sooner than needed, we aren't sharing the original resources.
Some people might be interested in reproducing every file or knowing what settings were used, so this documents that process.


## Prerequisites
- Get a copy of the original game
  - All languages except Japanese are in this repository. If you plan on playing in Japanese, make sure you have a Japanese copy and place `nscript.dat` in [tools/helpers/extract-dat](https://github.com/requinDr/tsukiweb-public/tree/main/tools/helpers/extract-sar) and execute `node index.ts`
- Download and install [Node.js 22.18+](https://nodejs.org/en/download) 22.18+
  - Then execute `npm install` at the project root
- Download [waifu2x 1.2.0.4](https://github.com/lltcggie/waifu2x-caffe/releases/tag/1.2.0.4) 1.2.0.4
  - Then extract it somewhere
  - See [this issue](https://github.com/requinDr/tsukiweb-public/issues/116#issuecomment-4563704577) if you use AMD
- Download and install [FFmpeg 7.0.2+](https://www.ffmpeg.org/download.html)


## Assets maker
1) Place `arc.sar` from the original game in `/tools`
2) Open `tools/my-config.ts` and edit the path to your `WAIFU2X` executable
3) Run `node make-assets.ts` in `/tools`
4) Place your CD(s) files 1 to 10 inside the newly created `CD_original`, `CD_everafter`, `CD_tsukibako` inside `/tools`
   - The files name and format doesn't matter as long as the files contain their number in the name.
   - You don't need to fill all three folders if you only want one version
   - We recommend getting the tracks from your audio CDs in `.flac` for better quality. You can [listen to the expected result](https://downloads.khinsider.com/game-soundtracks/album/ever-after-music-from-tsukime-reproduction)
4) Run the displayed steps in order
   - Some steps can take time to be processed. Expect around 20min total
   - Once done they should all display a checkmark, meaning you have all resources properly generated and in place

> [!WARNING]
> By default a proxy fetches the assets from the server instead of your computer. To disable the proxy and use your local assets, open [vite.config.ts](https://github.com/requinDr/tsukiweb-public/blob/main/vite.config.ts) and comment out proxy

## Expected result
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