### Installing OS X Mavericks

In order to prepare a bootable installation USB you will need to use a Macintosh computer.

###### Execute the following steps on the Mac:

  1. Download "_Install OS X Mavericks.app_" from the application store

  2. Open the context menu of "_Install OS X Mavericks.app_" and select "_Show Package Contents_"

  3. Navigate to "_Contents_" -> "_SharedSupport_" and mount "_InstallESD.dmg_"

  4. Open a terminal window and type "_cd /Volumes/OS\ X\ Install\ ESD_"

  5. Once in the "OS X Install ESD" directory, type "_open BaseSystem.dmg_" in order to mount the base system image.

  6. Using "_Disk Utility_" format a 8GB or larger USB drive with GUID partition (Select this in options)

  7. Restore the mounted "_BaseSystem.dmg_" onto the formatted USB drive

  8. Delete the "_Packages_" symbolic link in "_/Volumes/OS X Base System/System/Library/Installation_"

  9. Copy "_Packages_" folder from "_OS X Install ESD_" to "_/Volumes/OS X Base System/System/Library/Installation_"

  10. Copy "_BaseSystem.chunklist_" and "_BaseSystem.dmg_" (both hidden files so use Terminal) into "_/Volumes/OS X Base System_"

  11. Retrieve the disk identifier of the USB stick by clicking the Info button in disk utility.
      The result will show something like "_/dev/disk2_".

  12. In Terminal type "_diskutil mount /dev/disk2s1_" (replace the disk identifier with your own).
      This will mount the EFI volume in Finder

  13. Extract the default Clover setup into the EFI folder. You should now have a "_/Volumes/EFI/CLOVER_" folder.

  14. Unmount the USB

###### Execute the following steps on the Dell XPS 15:

  1. Boot the laptop and enter the BIOS to change the SATA setting to AHCI instead of RAID
     (Without this step OS X will not be able to install to the internal drives)

  2. Restart the laptop and use F12 to boot from the newly created boot stick

  2. Clover will display, select to boot from "OS X Mavericks Installation"

  3. OS X Mavericks installation will now start, be aware that it takes quite some time for the GUI to show up.

  4. Press spacebar to close the Bluetooth assistant wizard if it pops up.

  5. Open "Disk Utility" from the "Utilities" menu and prepare your destination drive (either internal or USB) for installation.

  6. Format the drive using GUID partioning as we will be using Clover EFI

     _Note that if you have the mid-tier model and replaced the 32GB mSATA SSD with something larger you can create a raid 0 (Striped RAID) with 128KB block size._

  7. Continue the OS X installation as normal. 
     Once it prompts to restart, press F12 again to boot from the USB installer stick, your newly installed OS X should now show up in the selection menu.

     Boot into the new OS X installation, note that it can take quite some time after the bluetooth controller message for the desktop to show. 

     This is because there is no acceleration activated yet and it will enter non-accelerated VESA graphics mode.