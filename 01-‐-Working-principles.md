Two partitions are modified :  
## Partition 6 
with the Linux Kernel : we change the original kernel by a new one, which is built from the same original sources but with all USB devices and OTG unlocked. The original kernel prevents non original hardware (HORI joypads) to be connected on any USB port, and thus prevents USB sticks to be plugged in and used as external storage.  
So the only modification we bring is this, enabling USB devices to be plugged in and OTG mode for the back micro-USB port. And all is built from the original sources provided on Konami's website.  

## Partition 7 
with a little addon to the original Linux configuration.  
  
First we need to mount all USB "mass storage" devices plugged in at system startup : we use udev.  
In `/etc/udev/rules.d` we add the file `99-automount.rules` with the following line:  
`ACTION=="add", SUBSYSTEM=="block", KERNEL=="sd*[0-9]", ENV{ID_BUS}=="usb", RUN+="/bin/sh /bin/mount-usb-drives"`  
and in `/bin` we add the `mount-usb-drives` script. This script will look at every USB storage connected to the console and look for a "game" directory, which is part of the hack. If it finds it, it mounts the USB stick to `/media/hack` on the console.  
  
Second, another script executed at system startup, `/etc/init.d/S99first_startup`, looks for the `/media/hack/game/m2engage` file (it also take care of the custom splash screen). If it finds it, it unmounts the original game partition originally mounted by the system on `/usr/game` and mounts the `game` folder from the USB stick instead. This way, the console executes what is on the USB stick instead of the original files, and there is no need to modify the original game and saves partitions and files to enjoy a modified version with more games.



