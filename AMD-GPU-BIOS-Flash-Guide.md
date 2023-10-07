# Warning
First, DO NOT FLASH YOUR GPU BIOS, IF YOU'VE NO KNOWLEDGE ABOUT IT. 

So there might be some reasons why some want to flash their GPU BIOS, mostly to get one or more of the following:

1. To get higher Power Limit, Clock Speeds and Voltages
2. Unlock some GPU Shader Cores.
3. Currented BIOS or can't recognize its hardware
4. Failed to install/update driver 

# DO IT ON YOUR OWN RISK! MIGHT KILL YOUR GPU.

### GUI BIOS Flash Method 

1. Extract `amdvbflash_win_3.15.zip`
2. Open `AMDVBFlashDriverInstaller.exe` and enter command `i` as "Install the AMDVBFlash Driver". After that don not close that window, keep it open. 
3. Then run as admin `amdvbflashWin.exe`. 
4. Save your current bios before doing anything. If anything bad happens, it might help. 
5. Load your proffered bios image. Take a look at the screenshot below. Make sure VBIOS P/N is matched! otherwise it wont work. 

![](https://github.com/farhansadik/windows-machine-backup/blob/master/RX%20580/BIOS_ROMS/amdvbflash2.PNG)

4. Then click on program. 
5. You're done.


### Force Unlock using command line

This is the tutorial that had the CLI forcing the ROM to unlock. You can read the resource links for better understanding.

1. Run windows terminal/console/command prompt as admin privilege
2. Redirect to amdflash directory using CD command. Example: `CD C:\AMDVBFLASH\AMDVBFLASH3.31`
3. Then type `C:\AMDVBFLASH\AMDVBFLASH3.31\amdvbflash -i` that will identify the GPU with the number `0 (ZERO), 1` etc should be the only one gpu.
4. Then type in `amdvbflash -unlockrom 0`
5. Then type in `amdvbflash -p -fa -fp 0 biosnamefile.rom`
6. And we are done.

### Resources 

1. https://www.techpowerup.com/forums/threads/sapphire-rx-580-8-gb-special-edition-bios.297527/
2. https://www.techpowerup.com/forums/threads/amd-ati-flash-command-line-cmd-syntax-mini-guide-windows.291671/
3. https://www.techpowerup.com/forums/threads/rx-580-8g-2048sp-wont-install-drivers.308316/
4. https://www.techpowerup.com/forums/threads/why-we-should-flash-gpu-bios.297151/
5. https://www.youtube.com/watch?v=eBuc_Nk05K8&t=460s
6. https://www.youtube.com/watch?v=qQWl9lgYaJM&t=1s
7. https://www.youtube.com/shorts/uUBavBB_7kc