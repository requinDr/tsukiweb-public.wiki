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
│  │  ├─ .../
│  ├─ image_x2/
│  │  ├─ .../
│  ├─ scenes/
│  ├─ wave/
├─ en-mm/
├─ .../
```
A few things to know before:  
- Every translation work with a system of fallback. We aren't duplicating ressources, what isn't found in the english folder will be taken for jp (eg the images and sound)
- The folders were originally named to be coherent with the original game folders name.

## Scenes text
- Folder: `static/<language>/scenes`
> As mentioned at the beginning, if you plan to play in Japanese you will need to get the `fullscript_jp.txt` yourself from the original game you bought.
 
The full translations are in this repository, to generate the scenes files you just need to go to `tools/script-convert/` and execute `node tsukihime.js`. Il will create and place every scenes in their respective folder.

## Images
At the moment we have every images in .webp and .avif.
> If you plan on playing with an up to date browser, you can skip generating the .webp.

The following assume you have extracted the assets from your game and that you were able to get the sprites (tachi folder) with transparency... They are jpg with their mask on the right side. I did it with photoshop, but I hope I'll make a script later.

- Folder: `image`  
It contains 3 folders, `bg`, `event` and `tachi`, same as the original.  
We need to convert them to .avif, which is a newer image file format. It keeps files light while keeping a great quality. It does both better than webp.
To batch convert I use the free [xnconvert](https://www.xnview.com/fr/xnconvert/)  
Here are the settings:
  - input: your bg/event/tachi
  - output:
    - Format: avif
    - Settings: Format 444, Speed 1, Color min 0 max 20, Alpha min 0 max 50


## Audio