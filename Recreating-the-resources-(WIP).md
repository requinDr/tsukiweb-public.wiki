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
- Get a copy of the original game
  - Note: All languages except Japanese are in this repository. If you plan on playing in Japanese, make sure you have a Japanese copy and place `nscript.dat` in [tools/extract-dat](https://github.com/requinDr/tsukiweb-public/tree/main/tools/extract-sar) and execute `node index.ts`
- Download and install [Node.js](https://nodejs.org/en/download) 22.18+
- Execute `npm install` at the project root
- Download [waifu2x](https://github.com/lltcggie/waifu2x-caffe/releases/tag/1.2.0.4) 1.2.0.4
- Download and install [FFmpeg](https://www.ffmpeg.org/download.html) 7.0.2 (but any newer version should work the same)
- By default a proxy fetches the assets from the server so that everyone don't have to bother setting everything up. To disable the proxy and use your local assets, open `vite.config.ts` and comment out `proxy`
- Create a folder inside `/tools` for each CD you want to use (`CD_original`, `CD_everafter`, `CD_tsukibako`) and place the tracks (1 to 10) inside
  - We recommend getting the .flac version of the tracks for better quality. You get them from the audio CD you may have bought. If you aren't sure you have the right files you can [listen to them](https://downloads.khinsider.com/game-soundtracks/album/ever-after-music-from-tsukime-reproduction).

## All-in-one installer
1) Place `arc.sar` from the original game in `/tools`
2) Open `tools/my-config.ts` and edit the path to your `WAIFU2X` executable
3) Run `node make-assets.ts` in `/tools`
4) Do the steps displayed in order
