How to integrate RetroArch to the original PCE mini beautiful UI:  
  
Principle:  
Use `inotifyd` deamon availble from busybox.  
  
Steps:  
* add a game to the m2engage system, use a valid PC Engine / TG16 rom, in this example `Tonma_J.PCE(.m)`. Use the name and cover of the targeted game you want to launch with RetroArch, in this example Sonic 2 on Megadrive.
* configure `inotifyd` to execute a script that will launch Sonic2 with RA if a program attempts to read the rom file in a `setup_inotifyd` script:  
`busybox-hack inotifyd /usr/game/ra_sonic2 /usr/game/system/roms/Tonma_J.PCE.m`  
(`busybox-hack` is the custom version of busybox that comes with the hack on the new partition 7, it includes a few applets that are not in the original busybox binary and that are used to open the tftp connection)  
* the ra_sonic2 script will stop m2engage, launch RA with proper configuration, and relaunch m2engage when the user quits RA:  
````
/etc/init.d/gameapp stop  
./retroarch/retroarch -c ./retroarch/config/retroarch/retroarch_DEFAULT.cfg -L ./retroarch/config/retroarch/cores/genesis_plus_gx_libretro.so ./retroarch/roms/genesis/sonic2.md  
/etc/init.d/gameapp start  
````
In this example, the `ra_sonic2` and `setup_inotifyd` scripts are in `/usr/game` next to `m2engage`