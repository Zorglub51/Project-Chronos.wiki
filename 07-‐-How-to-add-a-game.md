### Files that need to be updated :
game/04x/config/title_prof.psb.m  
game/04x/config/title_mode.psb.m  
game/04x/motion/title_(jp/us)\_titleselect\_(jp/us).psb.m  
game/system/roms/(add .pce or .pcd file)  
  
Where 04x is :  
`040` for the PC Engine mini  
`041` for the Turbografx-16 mini or Coregrafx mini  

### Tools used
FreeMoteToolkit : [download here](https://github.com/UlyssesWu/FreeMote/releases) or found in the `tools/fmt` folder of my package  
MArchiveBatchTool : [download here](https://github.com/farmerbb/RED-Project/releases) or found in the `tools/mabt` folder of my package  

### How to unpack / repack a file  
To unpack myfile.psb.m : `MArchiveBatchTool.exe m unpack --keep myfile.psb.m zstd 8!7ZZnJAr/wfc 64` and you will get `myfile.psb`  
or use `tools/mabt/m-unpack.bat myfile.psb.m` from my package  
To repack myfile.psb : `MArchiveBatchTool.exe m pack --keep myfile.psb zstd 8!7ZZnJAr/wfc 64` to get `myfile.psb.m`  
or use `tools/mabt/m-pack.bat myfile.psb` from my package  

### How to deserialize / serialize a .psb file

To deserialize myfile.psb : `PsbDecompile.exe myfile.psb` from `tools/fmt` and you will get two files at least : `myfile.json` and `myfile.resx.json`
To serialize myfile.json : `PsBuild.exe myfile.json` from `tools/fmt` to get `myfile.psb`

# Steps to add a HuCard game

In this tutorial, we will add the game "Devil's Crush" to a Turbografx-16 mini, to its Japan/PC Engine lineup.

## Add the rom

Our rom file is `DevilsCrush.pce`  
Copy the rom file to the `game/system/roms` folder of the USB stick root directory.  
Unpack the `game/04x/config/title_prof.psb.m` file and open the `title_prof.json` file.  
  
Need to add a line in "game_versions" ?  
We are going to add a new `"GAMEXXX"` entry, positionned in `root/m2epi/version`. Note the number of the last `GAMEXXX` in your file. In my case it is `GAME060` (in green below). Add the following block (in red below), and do not forget the comma "," before inserting it :  
![Capture d'écran 2025-02-15 145351](https://github.com/user-attachments/assets/2f1aadaf-9572-40d3-9bfb-4f26d6b38ad0)
  
Since the system is case sensitive, make sure that the case of the rom path matches exactly the case of the name of the file.  
Note or remember the `GAMEXXX` : this is the ID of the GAME that we will use in other files in the next steps. For me here it is `GAME061`.  
`"preamp"` can be 0, it doesn't seem to change anything.  
`"arch"` must be `"tg16"` for any TG16 or PC Engine/Coregrafx Hucard game. Other possible values are `"tg16cd"` for any CD game and `"sgx"` for a Supergrafx Hucard.  
`"country"` must be `"jp"` if you want to add the game to the Japan/PC Engine/Goregrafx lineup, and `"us"` if you want to add the game to the TG16/US lineup.  
  
`TO BE ADDED : need to add a game_version as well`  

Serialize and repack `game/04x/config/title_prof.json` into `game/04x/config/title_prof.psb.m`.  
You can leave the `title_prof.resx.json` and `title_prof.json` files for further edits or delete them.  

## Add the box art  
The image used for the CD box cover must be a PGN file with a 240x240 resolution, using RGBA 8bits format.  
In this example, let's say we have such a file : `crush.png`  
Red and Blue channels must be swapped. To do this, you can use the `EmtConvert` tool from the FreeMoteToolkit:  
`emtconvert.exe pixel -m Switch02 crush.png` will give you a `crush.converted.png` file.  
  
![crush.png](https://github.com/user-attachments/assets/db3e73b2-ad49-4ca1-b958-abfdd3050bea) --> 
![crush.converted.png](https://github.com/user-attachments/assets/28d2ee6b-6232-42fe-861b-c6fb96649a64)

### Add the cover to the correct texture ressources  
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

Now we need to add an item in `object/pkg/motion/layer/frameList`.  
Have a look at the start of the file:  

![Capture d'écran 2025-02-15 162202](https://github.com/user-attachments/assets/d39c750f-6cdc-471a-bcb0-c59e030ff6c3)  
  
Increase the value of `lastTime` by 1 (I increased it from 50 to 51 in this example).  
Add an item to the frameList as follows (in blue in the picture below):  
* for `"icon"` use the 4-digit icon number you created and added just previously (`0032` in this example)  
* for `"src"` use the texture number you used when adding the image (`tex#002` in this example)  
* for `"time"` increase the last frameList item time value by 1 (24 to 25 in this example) --> note this number carefully and remember it as "image/time"  
  
Finally increase the overall `"time"` value by 1 (from 50 to 51 in this example - in red in the picture below)  
  
![Capture d'écran 2025-02-15 163010](https://github.com/user-attachments/assets/f7bbcc12-1183-4b69-b852-471bf57295e9)  

Serialize and repack `game/04x/motion/title_*region*_titleselect_*lineup*.json` into `game/04x/motion/title_*region*_titleselect_*lineup*.psb.m`.  
You can leave the `.resx.json` and `.json` files and the folder with textures for further edits or delete them.  

## Add UI entry
Unpack the `game/04x/config/title_mode-top.psb.m` file and open the `title_mode_top.json` file.  

Before modifying the file, let's understand its content.  
Here is the root structure of the JSON file :  

![Capture d'écran 2025-02-15 174555](https://github.com/user-attachments/assets/d5f389f7-dd1c-4fef-8498-5a8cb9e83c56)  

* "items" : contains the list of games displayed in the user interface of the console  
* "titleNum" : is the number of entries in the PC Engine / Japan lineup  
* "titleNumTG" : is the number of entries in the TG16 / US lineup  
  
Now here is what an item looks like :  

![Capture d'écran 2025-02-15 175005](https://github.com/user-attachments/assets/8f904bad-4ffa-4e0a-8982-b6fab5d09b81)  

The details of of every attribute is described in another section of this wiki.  
By default, the PC Engine mini is configured to handle a maximum of 50 games per lineup : 50 TG16 games and 50 PC Engine games.  
This number car be changed by editing the constant `LINEUPMAX` in `game/system/script/mode_title_select.nut`. This is not covered in this tutorial.  
The `items` are organized as follows :  
* 1 to 50 : items describing games of the PC Engine / JP lineup with japanese titles  
* 51 to 100 : items describing games of the TG16 / US lineup with japanese titles  
* 101 to 150 : items describing games of the PC Engine / JP lineup with english titles  
* 151 to 200 : items describing games of the TG16 / US lineup with english titles  
  
Each new game must have two entries in the items list : one for japanese title, and one for the english title.  
We want to add our game to the PC Engine lineup, so we must configure one item in the 001-050 section, and one item in the 101-150 section.  
Find the first item in this section that has "DUMMY" for its "regionTag" and its "name".  
Update the attributes values as follows:  
* ccolor : 0 for a black CD blox, 1 for a white CD, 3 for Supergrafx or larger and boxless covers  
* csize : 0 for PC Engine HuCard, 1 for Supergrafx, 2 for CDROM², 3 for Super CDROM², 4 for Arcade CDROM - changes the game loading animation type   
* image : copy the time/image number you created earlier, used to reference the cover texture (25 in this example)  
* name : "Devilscrush" for example, this string is not used to be displayed on the screen so it doesn't really matter what you put  
* players : the number of maximum players for your game, 2 for Devil's Crush  
* regionTag : the GAME ID used in title_prof.json (GAME061 in this example, yours may be different)  
* regionTagE/S1/S2 : "NO" - used to access hidden games by pressing SELECT+I or SELECT twice or three times then I, not covered here  
* sor_xxxx : put the same number as "image" (25 in this example) - used to give the sorting order of the item  
* titlebar : 4 for example, different values will display different colors and patterns for the title banner, use 9 for TG16 games and 10 for TG16CD games, more details in an other section of the wiki  
* tname : translated name, in english for the item in the english titles section, in japanese for the item in the japanese titles section  
  
Finally increase `"titlenum"` (if you're adding a game to the PC Engine lineup) or `"titlenumTG"` (if you're adding a game to the TG16 lineup) by 1 at the end of the file. If you need to go ever 50, this is not covered in this tutorial but you can figure it out with the information provided so far.  
  
Serialize and repack `title_mode_top.json` into `title_mode_top.psb.m` and voilà, you can play your new game from the USB stick ! :)
