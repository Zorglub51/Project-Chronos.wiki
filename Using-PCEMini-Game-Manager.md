**Pre-requisites:**
_PCEMini Game Manager (or PMGM) looks for a folder named "game" located in the same folder as where the program executable is launched.  This folder is best created by using the "Extract from Backup" option in the Setup application._

## Starting the Application
Execute pmgm.exe.  After a brief intro image, the primary window (listed here as "Lineup" below) will appear displaying a chosen game lineup derived from the "game" folder.
* Remember: This program ONLY makes changes to the game folder extracted from a NAND backup described in [Initial Setup](https://github.com/Zorglub51/PCE-mini-USB-hack/wiki/Initial-Setup).  Adding, Editing, and Deleting via PMGM will not modify any files on the mini system itself. 

## Using the Application
### Removing a Game from the Lineup
Highlight the desired game to be removed and click the Delete Game button.  After a brief pause, the Lineup will display the decremented game total and the removed item should no longer be present in the Lineup.

### Editing a Game on the Lineup
Highlight the desired game to be modified and click the PC-Engine mascot icon in the lower-right.  An Edit Game dialog will appear.  Click the Save button after making adjustments to the title display, title banner, file path, and other metrics in order to save the changes to the item.  A new cover image can be used by dragging the desired image into the white square to the right.  
* Please note that PMGM will **NOT** allow direct edits to cover art for the games already included on the mini system, due to way these images are stored.  Instead, to change the boxart for a stock game, delete the item and re-add it to the library via the Add Game button using the desired boxart.

### Adding a Game to the Lineup
Click the Add Game button.  An Add Game dialog will appear and prompt input for several fields:

* Lineup - A selection here will determine if the added game will appear in the PC-Engine or TurboGrafx16 versions of the mini's frontend.  This selection does nothing to influence the region or launch options of the game itself.
* Title Name Default - Initial display value matching either EN or JP fields below.
* Title Name EN - Displayed value on front-end when mini language selected is English.
* Title Name JP - Displayed value on front-end when mini language selected is Japanese.
* Platform - Informs m2engage of the type of game that will be loaded from the Rom Path:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * TG16 - Base PCEngine/CoreGrafx/TurboGrafx Hucard .pce file

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * TG16CD - Non-SuperCD .pcd file 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * TG16CD-Super - SuperCD .pcd file

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * TG16CD-Arcade - Arcade SuperCD .pcd file

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * SuperGrafx - PC Engine SuperGrafx .pce

* Box Color - Appearance of the frame around the added game boxart.  
* Title Button - changes the badge located on the left side of the title banner.
* Number of Players - changes the series of controller icons visible under the title banner on the mini frontend.
* Rom Path - dropdown describing the Case-Sensitive filepath to be loaded by the Lineup item.  This dropdown lists all files that were visible in \game\system\roms at the time of the Add Game click.
* Import .pce / .cue - Click this button to add a new file to the rom path via a File Browser. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * Imported Split .bin/.cue CD image bundles will be turned into .pcd files at this time.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * Imported .pce files will be packed, placing them in the rom path with a .m extension suffix. 

* Boxart Preview - drag an image to this window in order to associate it with the Lineup item.

After all of the above fields are ready, click the Save button.  After a brief pause, the Add Game dialog will disappear and the new Lineup item will be visible.

