As we like the project and don't want it to end sooner than needed, we aren't sharing the original resources.
Some people might be interested in reproducing every file or knowing what settings were used, so this document that process.

## Assets maker
1) Get the original game  
    - All languages except Japanese are included in this repository. If you plan on playing in Japanese, make sure you have a Japanese copy
2) Place your CD files 1 to 10 inside the folders `CD_original`, `CD_everafter`, `CD_tsukibako` in `/tools`
   - The file names and formats don't matter as long as each file contains its number in its name
   - You are not required to fill all three folders if you only want one version
   - We recommend getting the tracks from your audio CDs in `.flac` for better quality. You can [listen to the expected result](https://downloads.khinsider.com/game-soundtracks/album/ever-after-music-from-tsukime-reproduction)
3) Run `node make-assets.ts "path/to/original-game-folder" --all` in `/tools`.  
    - Expect around 10min total to run everything, depending on your PC.
    - It can ask you to automatically download ffmpg and waifu2x if it doesn't find them in your path.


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
├─ en-mm
├─ ...
```
Every translation uses a fallback system. The base folder for all translations is the `jp` folder.

More info on adding a new translation can be found [here](https://github.com/requinDr/tsukiweb-public/wiki/Adding-a-translation).