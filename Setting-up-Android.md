Now that you have all the required parts (if you do not, follow the download instructions in "Required Parts"), let' get Android installed on the AT&T Tilt!

But first, we need to unlock the bootloader! The stock bootloader only accepts binaries signed by HTC, AT&T, and Microsoft, which describes the Windows Mobile operating system currently installed on it.

Here is how to unlock the bootloader.

**1.** Remove the SD card from the phone, or if it is already removed, insert it into something with a microSD card slot, if that is only the AT&T Tilt, then put it (back) in there. Then, grab a Windows PC with ActiveSync on it, or try attaching it into your modern WIndows PC, WMDC may download itself if you are lucky like me, or you will need to look on websites like Softonic, Softpedia, Soft112, Uptodown (most reputable), etc. Once WMDC or ActiveSync loads follow the instructions below.

**I have WMDC**

Nice job getting WMDC running on your modern Windows PC, attach the USB cable and complete the straightforward setup process and follow the instructions below.

**I have ActiveSync**
Nice job figuring out how to use ActiveSync! Attach the USB cable to your phone and go to the drive in the File Explorer named Mobile Phone? (I have not used Windows in a while because I have made this Linux PC my daily driver.) Then figure out how to access the SD Card and follow the instructions below.

=======================================================================================================

Now that you have access to the SD card, extract JumpSPLv1.zip and copy the resulting exe file to your SD Card (Do not try running the EXE file on your pc because it is for the wrong architecture, x86/x86_64 on PC, armv6 on the Tilt.) After that, unplug the USB cable.

Next, open File Explorer on the Tilt and then navigate to the Storage Card. Highlight JumpSPL with the scroll wheel or the DPAD (Do not select it because it my cause issues when launched from the SD card) then hit Menu, then Edit, then Copy. Then, navigate to a safe place on the Internal Storage like My Documents and then Menu, then Edit, then Paste. Now, I forgot to mention this but we need to connect the Tilt to our PC again. Here is why.  We need to drop HardSPL on the SD card.