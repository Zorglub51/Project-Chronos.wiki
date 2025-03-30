## Summary of steps

1. Connect your mini directly to a PC via a USB micro data cable
2. Use Setup.bat Option 2 to enter Recovery Mode
3. Use Setup.bat Option 3 to backup the console before making changes
4. Use Setup.bat Option 4 to Extract the internal file system into a single "game" folder, stored in the same location where Setup.bat is being run
5. Use Setup.bat Option 9 to inject the USB hack.  _**This will allow the mini to read the game folder present on a USB mass storage device, instead of internal storage.**_
6. Use Project Chronos Editor (PCEd) to modify the contents of this "game" folder to create new lineup entries, boxarts, or delete lineup entries
7. Once completed with edits on Step 6, copy the entire modified game folder to the root of a non-exFAT formatted USB mass storage device
8. Plug the USB mass storage device into the mini console via OTG cable or front USB ports
9. Power on the mini and enjoy!

## F.A.Q.  (Note: click [here](https://github.com/Zorglub51/Project-Chronos/issues) for more detail on known issues)
**Q: Where do I place all these files?**
>A: There are two primary paths.  Choose one below: <br> &nbsp;&nbsp;&nbsp;&nbsp;1. Copy the entire contents of the release to a blank USB drive and follow the steps above.  This requires more space on the drive itself and Project Chronos Editor may be slower depending on the specs of the USB drive. <br> <br>&nbsp;&nbsp;&nbsp;&nbsp;2. Extract the release into some folder on the desktop PC.  After completing steps 1-6, perform step 7 by copying only the game folder to the USB drive.  This allows quicker operations in Project Chronos Editor , essentially deferring the delay until absolutely necessary.
<br>

**Q: Why am I not seeing any new games on the mini frontend?**
>A: Ensure your USB contains the game folder at the root of the drive.  (`D:\game`  and NOT `D:\tg16\games` or `D:\projectchronos\hack\game`, etc.)
<br>

**Q: Why is my mini not detected during the "Enter Recovery Mode" step?**
>A: Make sure the micro USB cable is one that can carry data!  Plenty of micro USB cables lack data lines and are only designed to supply power.  **Most micro USB data cables should cause the PC operating system to react with a "device connected" sound effect and/or notification.**  To avoid detection issues caused by "sleeping" or idle USB port behavior, connection to a desktop PC USB port is recommended.
<br>

**Q: Why am I getting a warning about video card drivers when I run Project Chronos Editor?**
>A: Your video card may not be able to use Vulkan or Direct3D 12.  This can be worked around by starting PCEd from the command line with the following parameter: `ProjectChronosEditor.exe --rendering-driver opengl3`  Please note this may require a screen resolution change.  
[Youtube help video](https://youtu.be/U-65eIhBqLc?si=9SMvwmRm2lxeXkIY)
<br>

**Q: Why does certain boxart look incorrect in Project Chronos Editor?**
>A: Boxart for stock games were initially stored using a different technique than the technique used by PCEd.  As a consequence, some boxart such as Galaga '88 or Spriggan Mark II may display incorrectly in PCEd.  This should only be cosmetic and affected games should continue to play normally on the mini.
<br>

**Q: Will deleting a game in Project Chronos Editor remove the game from my mini internal storage?**
>A: No.  In its intended form, this hack allows for edit and usage of a COPY of the mini internal storage.  Use of PCEd and a USB drive should allow all types of library configurations without interfering with the stock games stored on the mini itself.  This is best demonstrated by powering on the mini without a prepared USB drive.  The mini will default to its stock lineup of games if a prepared USB is not detected.
<br>

**Q: Why is Project Chronos Editor freezing when I am attempting to import a CD game?**
>A: Depending on the layout of the CD image, PCEd may take a longer period of time to form the necessary files.  Please wait until the little mascots resume their movement before attempting to click the Add button to add the CD game.