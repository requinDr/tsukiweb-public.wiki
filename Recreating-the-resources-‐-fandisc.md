This page is for the fandisc.

## Prerequisites
- Complete [Recreating-the-resources](https://github.com/requinDr/tsukiweb-public/wiki/Recreating-the-resources)
- Get the original game
  - All languages except Japanese are included in this repository.


## Assets maker
1) Place `data.xp3` from the original game in `/tools`
2) Run `node pd-make-assets.ts` in `/tools`
3) Run the displayed steps in order
   - Some steps can take time to process.
   - Once done, they should all display a checkmark, meaning you have all resources properly generated and in place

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