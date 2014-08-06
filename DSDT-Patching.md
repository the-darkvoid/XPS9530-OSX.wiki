#### DSDT Patching

In order for OS X to properly communicate with the devices in the laptop, the BIOS/ACPI DSDT information needs to be patched.

Take the following steps:

1. While in the Clover boot selection menu press `F4` to save the original DSDT and SSDTs to disk

2. In OS X, determine the boot drive identifier through `Disk Utility`, e.g. `/dev/disk0`.

3. Mount the EFI volume in Terminal using the following command: `diskutil mount /dev/disk0s1`.

4. Navigate to `/Volumes/EFI/CLOVER/ACPI/original` and copy `DSDT.aml` and `SSDT*.aml` from there to `˜/Documents/DSDT`.

5. Download [iasl](https://dl.dropboxusercontent.com/u/13972199/XPS-9530/DSDT/iasl) and execute `iasl -da ˜/Documents/DSDT`.

6. Download [Maciasl](http://sourceforge.net/projects/maciasl/) and add the following patch sources:
   * `http://raw.github.com/RehabMan/Laptop-DSDT-Patch/master`
   * `https://dl.dropboxusercontent.com/u/13972199/XPS-9530/`

7. Apply the following patches to DSDT.dsl:

   * [1.8] Fix PARSEOP_ZERO Error
   * [1.5] Fix ADBG Error
   * [2.12] Rename GFX0 to IGPU
   * [3.2] 7-series/8-series USB
   * [4.01] Acer Aspire E1-571
   * [7.01] IRQ Fix
   * [7.02] SMBus Fix
   * [7.03] RTC Fix
   * [7.05] Shutdown Fix v2
   * [7.06] HPET Fix
   * [7.07] OS Check Fix
   * [7.08] AC Adapter Fix
   * [7.09] Add MCHC
   * [7.11] Fix _WAK Arg0 v2
   * [7.14] Add IMEI
   * Audio HDEF

8. Apply the following patches to SSDT-9.dsl:

   * _BST package size
   * [2.12] Rename GFX0 to IGPU

9. Apply the following patches to SSDT-11.dsl:

   * [2.12] Rename GFX0 to IGPU
   * Intel HD 4600
   * [2.11] Brightness fix (Haswell)

10. Apply the following patches to SSDT-12.dsl:

   * [2.12] Rename GFX0 to IGPU

11. Apply the following patches to SSDT-14.dsl:

   * Remove invalid operands
   * [2.12] Rename GFX0 to IGPU
   * Disable Nvidia card (Non-operational in OS X)

12. Compile DSDT.dsl and all the SSDT*.dsl files, place the resulting *.aml files in /Volumes/EFI/CLOVER/ACPI/patched

13. Reboot