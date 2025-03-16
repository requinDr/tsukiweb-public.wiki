As we like the project and don't want it to end sooner than needed, we aren't sharing the original ressources.
But some might be interested in reproducing every files or know what settings were used.

Global structure
```
static/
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
│  ├─ image_x2/
│  ├─ scenes/
│  ├─ wave/
├─ en-mm/
├─ .../
```
A few things to know before:  
- Every translation work with a system of fallback. We aren't duplicating ressources, what isn't found in the english folder will be taken for jp (eg the images)
- The folders were originally named to be coherent with the original game folders name.

## Scenes text
Folder: `static/<language>/scenes`
> As mentioned at the beginning, if you plan to play in Japanese you will need to get the `fullscript_jp.txt` yourself from the original game you bought.
The full translations are in this repository, to generate the scenes files you just need to go to `tools/script-convert/` and execute `node tsukihime.js`. Il will create and place every scenes in their respective folder.

## Images

## Audio