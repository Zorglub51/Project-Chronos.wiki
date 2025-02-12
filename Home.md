Welcome to the PCE-mini-USB-hack wiki!  

## How to add a game:  
### Files that need to be updated :
game/04x/config/title_prof.psb.m  
game/04x/config/title_mode.psb.m  
game/04x/motion/title_(jp/us)\_titleselect\_(jp/us).psb.m  
game/system/roms/(add .pce or .pcd file)  
  
Where 04x is :  
`040` for the PC Engine mini  
`041` for the Turbografx-16 mini  
`042` for the Coregrafx mini  

### Tools used
FreeMoteToolkit : [download here](https://github.com/UlyssesWu/FreeMote/releases) or found in the `tools/fmt` folder of my package  
MArchiveBatchTool : [download here](https://github.com/farmerbb/RED-Project/releases) or found in the `tools/mabt` folder of my package  

### How to unpack / repack a file  
To unpack myfile.psb.m : `MArchiveBatchTool.exe m unpack --keep myfile.psb.m zstd 8!7ZZnJAr/wfc 64` and you will get `myfile.psb`  
or use `tools/mabt/m-unpack.bat myfile.psb.m` from my package  
To repack myfile.psb : `MArchiveBatchTool.exe m pack --keep myfile.psb zstd 8!7ZZnJAr/wfc 64` to get `myfile.psb.m`  
or use `tools/mabt/m-pack.bat myfile.psb` from my package  


## Create the box art  
The image used for the CD box cover must be a PGN file with a 240x240 resolution, using RGBA 8bits format.  
In this example, let's say we have such a file : `crush.png`  
Red and Blue channels must be swapped. To do this, you can use the `EmtConvert` tool from the FreeMoteToolkit:  
`emtconvert.exe pixel -m Switch02 crush.png` will give you a `crush.converted.png` file.  
  
![crush.png](https://github.com/user-attachments/assets/db3e73b2-ad49-4ca1-b958-abfdd3050bea) --> 
![crush.converted.png](https://github.com/user-attachments/assets/28d2ee6b-6232-42fe-861b-c6fb96649a64)

## Add the cover to the correct texture ressources  
The picture file must now be added to the other covers pictures. Use the following table to determine which motions .psb file you must edit:  
If you have a Turbografx-16 mini, your region is `us`  
If you have a PC Engine or Coregrafx mini, your region is `jp`  
If you want to add the game to the TG16 lineup, use lineup `us`  
If you want to add the game to the PC Engine/Coregrafx lineup, use lineup `jp`  
The .psb file you need to edit is `game/04x/motion/title_*region*_titleselect_*lineup*.psb.m`  
For example adding a game to the japanese pc engine lineup on a Turbografx-16 mini will require to edit `title_us_titleselect_jp.psb.m`  

Unpack and deserialize the file and you should get the following files and folder:  
> title_us_titleselect_jp (folder)  
> title_us_titleselect_us.json  
> title_us_titleselect_us.psb  
> title_us_titleselect_us.resx.json  

First open the `.resx.json` file, you should see something like this :  
![Capture d'écran 2025-02-12 224748](https://github.com/user-attachments/assets/cafb6dd2-99c5-4597-ab74-1279eabdd956)
  
To add a new cover we need to add a resources so here we will add `"2": "title_us_titleselect_jp/tex#002-texture.png"` since here resources 0 and 1 are already used. Note that the number of the resource and the number of the `tex#00X` are not correlated. Update the file accordingly (don't forget the comma at the end of the line of resource "1"):  
![Capture d'écran 2025-02-12 224649](https://github.com/user-attachments/assets/e7cb704f-2b93-4074-b8c4-5dfc8c70cd2f)

Now rename your picture from `crush.converted.png` to `tex#002-texture.png` and place it in the title_us_titleselect_jp folder.  
  
Open `title_us_titleselect_us.json` in your favorite editor to reference the new texture. The root structure looks like this:  
![Capture d'écran 2025-02-12 225010](https://github.com/user-attachments/assets/4bd2b94d-b840-4732-8809-170f3ebfc8fd)
  
Take note of the last 4-digit "icon" number. In this example it is `0031` ...  
![Capture d'écran 2025-02-12 225143](https://github.com/user-attachments/assets/b51014b2-7e55-4c00-9376-ddfb14839fd3)
  
... and add a new `"tex#002"` to the `"source"` root item, with a new `"icon"` structure by incrementing the last icon number you noted earlier, here we will choose `0032`, and with the following attributes and values:  
![Capture d'écran 2025-02-12 225847](https://github.com/user-attachments/assets/2252e803-4d4c-459a-8274-11e9c801ab49)
