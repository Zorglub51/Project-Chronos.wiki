Welcome to the PCE-mini-USB-hack wiki!  

## How to add a game:  
### Files that need to be updated :
04x/config/title_prof.json  
04x/config/title_mode.json  
system/roms/(add .pce or .pcd file)

### Tools used
FreeMoteToolkit : [download here](https://github.com/UlyssesWu/FreeMote/releases)

## Create the box art  
The image used for the CD box cover must be a PGN file with a 240x240 resolution, using RGBA 8bits format.  
In this example, let's say we have such a file : `mycover.png`  
Red and Blue channels must be swapped. To do this, you can use the `EmtConvert` tool from the FreeMoteToolkit:  
`emtconvert.exe pixel -m Switch02 mycover.png` will give you a mycover-converted.png

