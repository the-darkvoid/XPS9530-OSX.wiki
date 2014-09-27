### OS X Mavericks on Dell XPS 15 (9530)

The Dell XPS 15 (9530) is a MacBook Pro look-a-like laptop with a QHD+ touchscreen.
As such it is a very suitable laptop to be used as a Hackbook (Hackintosh).

##### Changes

  * Now running on OS X Mavericks 10.9.5
  * BIOS updated to A06

##### Specifications

The Dell XPS 15 (9530) comes with the following specifications:

  * Intel i7-4712HQ processor (i7-4702HQ in older revisions)
  * Intel Lynxpoint HM87 Chipset
  * Intel HD 4600 integrated graphics
  * Nvidia Geforce GT750M, 2GB DDR RAM dedicated graphics  
  * Realtek ALC668 audio codec
  * Intel AC-7260 wifi (PCI-express) and bluetooth (USB) M2 (NGFF)

##### Current Status

Currently the following is working properly on the Dell XPS 15 (9530) BIOS A06 with OS X Mavericks (10.9.5).

  * Intel HD 4600 graphics with full QE/CI on 3200x1800 QHD+ display
  * Full speed USB 3 ports through [GenericUSBXHCI](https://github.com/RehabMan/OS-X-Generic-USB3)
  * Internal SATA AHCI (6 gbit, SSD TRIM enabled)
  * Keyboard and trackpad through [VoodooPS2Controller](https://github.com/RehabMan/OS-X-Voodoo-PS2-Controller) by RehabMan
  * Battery status and charging indicator through [ACPIBatteryManager](https://github.com/RehabMan/OS-X-ACPI-Battery-Driver) + DSDT by RehabMan
  * Full XPCM power management through [SSDT generator](https://github.com/Piker-Alpha/ssdtPRGen.sh) by Pike R. Alpha
  * Screen brightness control in OS X and through keyboard function keys (with OS X on-screen feedback) through DSDT and [ACPIBacklight](https://github.com/RehabMan/OS-X-ACPI-Backlight) by RehabMan
  * Audio (Realtek ALC668) through AppleHDA patch and DSDT (Still some work in progress)
  * Volume control through keyboard function keys (with OS X on-screen feedback)
  * Keyboard backlight switching through keyboard function key
  * Built-in Webcam
  * Full Sleep / Wake through [CodecCommander](https://github.com/Dolnor/EAPD-Codec-Commander), [GenericUSBXHCI](https://github.com/RehabMan/OS-X-Generic-USB3) and -gux_defer_usb2 kernel flag
  * Touchscreen through driver from [touch-base.com](http://download.touch-base.com/http/27072014084432/updd.dmg)

The following things are not working yet:

  * Realtek SD Card reader, the reader uses a PCI-express interface which is not supported on OS X.
    Some open-source drivers are around which might resolve this, unknown at this moment.
  * Intel AC-7260 wifi, this card has no existing drivers on OS X and cannot be supported.
    The card can be swapped for a Broadcom BCM94352Z which works on OS X for both Wifi and Bluetooth

##### Guide

The guide is separated in several chapters which cover different areas of functionality:

  1. [Installation Initial](installation)
  2. [Unlocking the Dell BIOS](Unlocking the BIOS)
  3. [Intel HD 4600 graphics with QE/CI](Intel HD 4600 graphics (QHD ))
  4. [DSDT patching](DSDT Patching)
  5. Realtek ALC668 audio codec
  6. BCM94352Z Wifi and Bluetooth
