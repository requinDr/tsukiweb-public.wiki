This page is for the fandisc.

**Complete [Recreating-the-resources](https://github.com/requinDr/tsukiweb-public/wiki/Recreating-the-resources) before**


## Assets maker
1) Get the original fandisc  
    - All languages except Japanese are included in this repository. If you plan on playing in Japanese, make sure you have a Japanese copy
3) Run `node pd-make-assets.ts "path/to/fandisc-game-folder" --all` in `/tools`.  
    - Expect around 2min total to run everything, depending on your PC.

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
Every translation uses a fallback system. The base folder for all translations is the `jp` folder.

More info on adding a new translation can be found [here](https://github.com/requinDr/tsukiweb-public/wiki/Adding-a-translation).