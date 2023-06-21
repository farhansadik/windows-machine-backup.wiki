# Issue 1
### The Version of AMD Radeon Software You Have Launched Is Not Compatible with Your Currently Installed AMD Graphics Driver

![](https://filestore.community.support.microsoft.com/api/images/018c353d-0db9-4b25-b51e-953bd7fa5544?upload=true&fud_access=wJJIheezUklbAN2ppeDns8cDNpYs3nCYjgitr%2bfFBh2dqlqMuW7np3F6Utp%2fKMltnRRYFtVjOMO5tpbpW9UyRAwvLeec5emAPixgq9ta07Dgnp2aq5eJbnfd%2fU3qhn5498QChOTHl3NpYS7xR7zASsaF20jo4ICSz2XTm%2b3GDR4XitSm7nHRR843ku7uXQ4oF6innoBxMaSe9UfrAdMi7owFKjdP9m1UP2W5KAtfQLOnaSZOjpzT4I5oryrSeGoorGgwMLX3i0tTGrDc6jjEKcuHLVoZHDXSp3rm6FUz9T4DS%2blByh7M7fopPjhnLZdIQUOFbFPKAlDftg0s0GKI0Lhf9GL9JxB7qPwZagwu7aep0xZS9Ay7G1njdqaJcra2dgr1W%2fm2BOePgR7yIrE6nYKlIAcgble8YhK7M9qTS1w%3d)

This error occurs when Windows updates install the UWP (Universal Windows Platform) driver for your AMD Radeon GPU. Since two versions of the same driver are installed, when you try to open the AMD Software Adrenaline Edition app it will trigger an error.

## Possible Solution 1
### Roll Back the AMD Graphics Driver

In **Device Manager**, look for and expand the **Display Adapters** section. Here, select the **AMD Radeon (TM) graphics** device and perform a driver rollback. Once done, restart your computer and check for any improvements. If the **Roll Back Driver** option is greyed out, you can't perform a rollback for the selected device.

![](https://static1.makeuseofimages.com/wordpress/wp-content/uploads/2023/03/amd-radeon-display-adapter-driver-roll-back.jpg?q=50&fit=crop&w=1500&dpr=1.5)


## Possible Solution 2
### Reinstall Driver [recommended]

Follow those steps: 
1. Download [DDU](https://www.guru3d.com/files-details/display-driver-uninstaller-download.html) and unzip it. 
2. Disconnect Internet Connection.
3. Go to Safe Mode and Uninstall driver using DDU. 
4. Install driver, latest or older ones. 
5. Pause Windows Update
5. Activate Internet Connection... 

You're good to go.. 

**Source** <br>
Thread 1 - https://answers.microsoft.com/en-us/windows/forum/all/the-version-of-amd-radeon-software-you-have/ac716650-617b-434a-abb7-21573cd4f3c1 <br>
Thread 2 - https://www.makeuseof.com/windows-update-replaced-amd-graphics-drivers/

# Issue 2 
### No signal on HDMI after installing GPU driver

This happens to me accidentally, even I've no idea why this was happened. After 2 days of research I've found some of tips, that would help to solve this issue. 

**Issue**  <br>
HDMI detected, but after installing driver monitor turn into black. But DVI works fine. 

**Possible Solution**
 * Reinstall Windows or you can change windows versions like **Win 10 21H2** to **Win 10 20H2** 
 * Remove your current GPU driver using **DDU** from **safe mode**, then reinstall GPU drivers
 * Try to change different GPU drivers, old driver's or newer(latest **WHQL Stable**) drivers
 * Try to update bios 
 * Try lower regulation from active output and then connect it to hdmi. 
 * Install older driver and then connect to hdmi, if it works then update to newer or stable GPU driver. 
 * If **DVI** or **Display Port** works then reinstall windows windows using that port, and then install older driver. After that 
connect to **HDMI** check it, if it work or not. (_this one works for me_) 

Source ~ https://github.com/farhansadik/windows-machine-backup/wiki/No-signal-on-HDMI-after-installing-GPU-driver