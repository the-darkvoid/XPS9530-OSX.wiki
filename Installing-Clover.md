#### Installing Clover Bootloader

If you have a OS X compatible USB wifi stick, now is a good time to install the drivers for it.
I am using an RTL8129SU chipset USB stick which works great.
Also the Toshiba Dynadock U3 (DisplayLink) USB3 gigabit ethernet works after installing the DisplayLink drivers.

   1. Start "Disk Utility" and determine your bootup drive identifier, e.g. /dev/disk0

   2. Open a terminal prompt and type "_diskutil mount /dev/disk0s1_", this should mount the EFI folder

   3. Use the downloaded default Clover setup and extract it to "_/Volumes/EFI/EFI/CLOVER_"

   4. Add the following kexts to the Clover kexts/Other folder:

      * ACPIBacklight.kext (https://github.com/RehabMan/OS-X-ACPI-Backlight)
      * ACPIBatteryManager.kext (https://github.com/RehabMan/OS-X-ACPI-Battery-Driver)
      * FakeSMC.kext (https://github.com/RehabMan/OS-X-FakeSMC-kozlek)
      * NullEthernet.kext (https://github.com/RehabMan/OS-X-Null-Ethernet)
      * VoodooPS2Controller.kext (https://github.com/RehabMan/OS-X-Voodoo-PS2-Controller)

   5. Now reboot and load Clover from the installation drive using the F12 boot menu.
