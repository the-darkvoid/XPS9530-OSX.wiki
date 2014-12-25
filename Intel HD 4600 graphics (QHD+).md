#### Enabling QHD+ in OS X Mavericks

The Sharp QHD+ panel in my Dell XPS 9530 reports in its EDID that it only supports 1 resolution, 3200x1800 which is driven at a pixel clock of 373.25 Mhz.

Any other resolution, refresh rate or pixel clock will give a blank screen.

Problem is that OS X (up to 10.9.4 at least) locks the maximum pixel clock somewhere around 250 Mhz (used to be 165 Mhz).

So we need to unlock the maximum pixel clock.

Unlocking the maximum pixel clock requires patching the IOKit Framework kext.

_I could not find a way to binary patch framework kexts through Clover, so we will have to do it on disk._

Download macPixelClockPatcher.command (Credit https://code.google.com/p/mac-pixel-clock-patch/)

Through terminal execute `sudo macPixelClockPatcher.command`, a backup of IOKit named IOKit.bak should automatically be created.

If no output is generated that means your version of IOKit was not recognized for some reason, currently 10.9.0 until 10.9.4 should be supported.

Once IOKit is patched it needs to be codesigned in order to be loaded correctly:

`sudo codesign -f -s - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit`

Now prepare Clover to patch an existing framebuffer, mount the EFI volume of your boot disk and open Clover config.plist, add the following kext patch:

    <dict>
        <key>Comment</key>
        <string>Enable 128MB for Azul framebuffer 0x0a2e0008</string>
        <key>Find</key>
        <data>
        CAAuCgEDAwMAAAAE
        </data>
        <key>Name</key>
        <string>AppleIntelFramebufferAzul</string>
        <key>Replace</key>
        <data>
        CAAuCgEDAwMAAAAI
        </data>
    </dict>

Next enable injection of ig-platform-id in Clover

    <key>Graphics</key>
    <dict>
        <key>Inject</key>
        <dict>
        <key>ATI</key>
        <false/>
        <key>Intel</key>
        <true/>
        <key>NVidia</key>
        <false/>
    </dict>
    <key>InjectEDID</key>
    <false/>
    <key>ig-platform-id</key>
    <string>0x0a2e0008</string>
 
Additionally rebuild your kernel cache using "_Kext Utility_".
Now reboot and cross your fingers, if all goes well you should be greeted with a QHD+ QE/CI accelerated OS X at 3200x1800 .