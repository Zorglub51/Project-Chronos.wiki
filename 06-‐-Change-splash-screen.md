# How it works  
Two images are used for the splash screen during the boot process.  
The first image is displayed for 10 seconds, while USB devices are mounted by the system. This image is stored in `/usr/local/wait.gz`, which is on partition 7. This partition had very limited free space, which is why it is compressed.  
The second image is on the USB key, in `/game/tools/splash`. This one is not compressed.  
To be displayed on the screen, it is directly written to the framebuffer device with the command: `gzip -dc /usr/local/wait.gz > /dev/fb0`

# Image format  
To be displayed correctly on the screen by the console, the image needs to be in BGRA8 format, meaning 8 bits per color channel per pixel, with Blue, Green, Red and Alpha channels in that order. It must be raw format, uncompressed.  
Imagemagick can be used to convert your own picture with `convert yourimage.ext -depth bgra:wait`  
The converted file should be exactly 3,686,400 bytes (= 4 x 1280 x 720)  

# Updating the files  
FTP and SSH connections are available after the hack is injected on the console (root, no password).  
IP : 169.254.13.37  
user : root  
password :  
Use FTP to copy your file to `/usr/game` (**not** `/usr/local` ! there is not enough room there)  
Use SSH to gzip the file, make a backup of the original wait.gz and place yours at its place (assuming your converted image filename is "wait"):  
`gzip /usr/game/wait`  
`mv /usr/local/wait.gz /usr/local/wait.gz.old`  
`mv /usr/game/wait.gz /usr/local/wait.gz`  

