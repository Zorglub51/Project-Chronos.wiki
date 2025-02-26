### WARNING

> * Any modification to your stock mini console carries an element of risk.  Corruption of internal storage, bricking, damage to hardware **_(see below)_**, and other unexpected symptoms may occur through use of this software.  
# 
At the most basic level, PCE-mini-USB-hack works in this way:
1. Backup the console before making changes
2. Extract the internal file system into a single folder
3. Modify the contents of this folder to create new menu entries, boxarts, or deletions
4. Copy the entire modified game folder to the root of a **SAFE** USB mass storage device
5. Plug the USB mass storage device into the mini console via OTG cable or front USB ports
6. Power on and enjoy! 
    - Modified gamelist will be displayed while USB mass storage is connected.
    - Stock gamelist will be displayed while USB mass storage is disconnected.
#

I. Execute setup.bat at the command line.  Several options are displayed:
1. **Check USB Installation**
* This acts as a method to refresh the red/green "status" of the top menu listings, allowing the user to see if a Full or Partial Backup has been performed and if the Console has been placed into Recovery Mode.
2. **Enter Recovery Mode**
* Used to connect directly to a mini console in the PC-Engine/CoreGrafx/TurboGrafx line.
3. **Backup nand and partitions**
* To be used after successful USB connection via Option 2.  Extracts all system partitions to a folder titled "BACKUP" located at the root of the setup.bat executable.
4. **Extract files from backup**
* To be used after successful backup of internal storage via Option 3. Extracts files from each of the partition folders in the BACKUP folder and places these files in a folder titled "game" also located at the root of the setup.bat executable.
5. **Restore kernel partition**
* Used after mini console is plugged in, powered on, and is in Recovery Mode via Option 2. Overwrites the console's kernel partition with the contents of kernel partition folder located in the BACKUP folder.
6. **Restore saves partition**
* Used after mini console is plugged in, powered on, and is in Recovery Mode via Option 2. Overwrites the console's saves partition with the contents of saves partition folder located in the BACKUP folder.
7. **Restore filesystem partition**
* Used after mini console is plugged in, powered on, and is in Recovery Mode via Option 2. Overwrites the console's filesystem partition with the contents of filesystem partition folder located in the BACKUP folder.
8. **Restore games partition**
* Used after mini console is plugged in, powered on, and is in Recovery Mode via Option 2. Overwrites the console's games partition with the contents of games partition folder located in the BACKUP folder.
9. **Inject USB Hack**
* Used after mini console is plugged in, powered on, and is in Recovery Mode via Option 2. This installs the hook that watches for a USB mass storage device during the console boot procedure.


II. **Enter Recovery Mode**
* Connect a USB Micro cable to the rear power port of the mini console. Be sure the cable contains data lines, as some micro cables are intended for power delivery only.
* Select option 2 from the Menu. Text displaying "Searching for device" should appear.
* Power on the mini console. If all goes well, text displaying "Found <mini console name here>! Sending magic bytes" should appear.  The setup menu will re-appear after a delay.


III. **Backup the internal storage**
* Select option 3 from the menu.  A series of progress meters will be displayed as the BACKUP folder is created and populated with the contents of each mini console system partition.

IV. **Create the game folder**
* Select option 4 from the menu.  This option works on the BACKUP folder already created on the PC and can be done at any time to essentially get a "fresh extract".  Using this option will result in a folder named "game".  This folder contains the files that will eventually be copied to the USB mass storage device to enjoy the mod.  See here for help with adding and removing items in this folder: [Using PCEMini Game Manager](https://github.com/Zorglub51/PCE-mini-USB-hack/wiki/Using-PCEMini-Game-Manager)

V. **Install the USB Mod**
* Select option 9 from the menu. After this process is done, the menu should reappear.  Power down the mini console.

**Congratulations!** 
Your mini console will now watch for a game folder stored on a connected USB mass storage device. If the folder is found, the modified gamelist as prepared in PCEMini Game Manager will be loaded instead of the stock gamelist stored on mini console internal storage.
#

### WARNING Part Deux
* By now, the PC Engine mini community has demonstrated that these consoles can be unstable, particularly where the USB controller ports are concerned.  When selecting a USB mass storage device, remember to avoid "fancy" USB devices that might draw additional current.  This can be anything from USBs featuring glowing LEDs or other cosmetic features.  Newer devices such as a higher-capacity portable Solid State Drive may increase the risk of damage.  
> USE THIS MOD AT YOUR OWN RISK!







