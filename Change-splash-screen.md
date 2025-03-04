# How it works  
Two images are used for the splash screen during the boot process.  
The first image is displayed for 10 seconds, while USB devices are mounted by the system. This image is stored in `/usr/local/wait.gz`, which is on partition 7. This partition had very limited free space, which is why it is compressed.  
The second image is on the USB key, in `/game/tools/splash`. This one is not compressed.  
To be displayed on the screen, it is directly written to the framebuffer device with the command: `gzip -dc /usr/local/wait.gz > /dev/fb0`

# Image format  
To be displayed correctly on the screen by the console, the image needs to be in BGRA8 format, meaning 8 bits per color channel per pixel, with Blue, Green, Red and Alpha channels in that order. It must be raw format, uncompressed.  
Imagemagick can be used to convert your own picture with `convert yourimage.ext -depth bgra:wait`

# Updating the files  
