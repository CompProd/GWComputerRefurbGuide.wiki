So here we have a laptop from just before Windows XP. It has a Intel Pentium III which I usually pair with Windows 98 SE even though this particular one is meant to be a Windows 2000 business laptop. Also, technically, Windows 98 SE (Second Edition) is a different version to the original Windows 98 (sometimes called FE or First Edition).

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_182024111.jpg" alt="Thumbnail" width="33%" /> </p>
Sold on shopgoodwill for $77 April 29, 2026. [https://shopgoodwill.com/item/262303838](https://shopgoodwill.com/item/262303838)

The 2.5" IDE/ATA/PATA hard drive had failed. I replaced it with a larger 40GB one we already had tested and wiped. Alot of these have weird connectors that go on the actual pins. This one was keyed so it only went on correctly one way. Note that Windows 98 by default only supports drives up to 127GB.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_182837956.jpg" alt="2.5" IDE hard drive" width="33%" /> </p>
Sometimes you can find original restore CDs on archive.org but most of the time we just use Windows 98 QuickInstall. It's actually a stripped down live Linux CD who's only job is to format the drive and stream data from the disc to the disk as fast as possible.

[https://github.com/oerg866/win98-quickinstall/releases](https://github.com/oerg866/win98-quickinstall/releases)
I used the latest "stock" image of Windows 98 se "win98qi_v1.0.1a_stock.iso" burned to a high quality Sony CD-R on the slowest speed my modern computer could manage for the highest signal to noise ratio (10X speed). Burned discs are always weaker than commercially pressed discs. Sometimes the older optical drives have weakening lasers even if they aren't broken. Luckily, this one worked to boot. You may need to mess with the BIOS settings to boot the CD before the hard drive or sometimes they have a key to press for the boot menu.



# Partitioning the HDD

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153525034.jpg" alt="Press ENTER to start QuickInstall" width="33%" /> </p>
Press ENTER to start QuickInstall

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153555810.jpg" alt="Welcome to Windows 9x/ME QuickInstall!" width="33%" /> </p>
It booted. Now press enter to get to the menu.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153604023.jpg" alt="Main Menu" width="33%" /> </p>
Use the arrow keys and enter to selek disk.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153610080.jpg" alt="Select the hard disk" width="33%" /> </p>
Select the hard drive.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153625000.jpg" alt="Partition menu" width="33%" /> </p>
You may need to wait a couple minutes before this menu responds. If it doesn't already have an MBR partition table, it'll ask you if you want to make one first (yes). This menu only uses left/right, even for the second row of options. Select 'Delete' to remove all existing partitions.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153630317.jpg" alt="Free space" width="33%" /> </p>
Now select 'New'.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153632734.jpg" alt="Partition size: 37.3G" width="33%" /> </p>
Hit enter to use the whole disk. Then it gives an option of 'primary' or 'extended'. Just hit enter to select 'primary'.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153644628.jpg" alt="Our new partition" width="33%" /> </p>
Use the left/right arrow keys to select 'Write' to commit the changes. "The partition table has been altered." shows up near the bottom. Now select 'Quit' then 'Back' to return to the main menu. It will have a pop up first reminding you to format the partition in the install step.



# Installation

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153659994.jpg" alt="Main Menu again" width="33%" /> </p>
Now select 'Install'. Then select the drive we just partitioned from the list.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153723524.jpg" alt="Configuration" width="33%" /> </p>
Now we select all the options we want. Up/down to select an option, left/right to change YES/NO, Enter to start the install. From the defaults, I change 'Skip legacy non-PnP' to 'NO'. I also change 'Copy extended driver library' & 'Copy extras folder' to 'YES' unless the hard drive is small, like less than a couple gigs.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153924251.jpg" alt="Progress bars" width="33%" /> </p>

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_154205199.jpg" alt="Reboot " width="33%" /> </p>
Now select 'Reboot'. Windows 98 will need to have several rounds of rebooting and detecting drivers before you get to the desktop.

'Windows 98 is now initializing its driver database...'

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_154247439.jpg" alt="PC Card (PCMCIA) wizard" width="33%" /> </p>
For a laptop, you'll probably see the PC Card (PCMCIA) wizard. That's the old old laptop expansion card slot thing. Select 'No' and 'Next' a couple times to close it.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_154258405.jpg" alt="Finish PC Card Wizard" width="33%" /> </p>
Click 'Finish'

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_154402857.jpg" alt="Non Plug and Play hardware" width="33%" /> </p>
If you selected not to skip non PnP hardware detection, this'll pop up. Just wait until it finishes and reboots.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_154509368.jpg" alt="New Hardware Found" width="33%" /> </p>
Now it's at the main hardware detection stage.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_154513898.jpg" alt="Version Conflict" width="33%" /> </p>
Usually there's a couple drivers that pop up this 'Version Conflict' menu. I always just hit enter to continue.



# Boot to Desktop. Install drivers.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_155051980.jpg" alt="Desktop. My Computer>Properties" width="33%" /> </p>
Right click 'My Computer', then click on the 'Device Manager' tab.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_155110543.jpg" alt="Device Manager" width="33%" /> </p>
We're missing audio drivers. It may seem like we have graphics drivers, but it's using the old equivalent to the generic 'Microsoft Basic Display Adapter'. It's stuck in 640x480 16-color mode like an original IBM VGA card from the late 80's. Right click on 'Standard PCI Graphics Adapter (VGA)' and click 'Properties'. Click the 'Driver' tab.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_155130262.jpg" alt="Standard PCI Graphics Adapter (VGA) Properties" width="33%" /> </p>
Click 'Update Driver...' to get the 'Update Device Driver Wizard'. Click 'Next'. Leave 'Search for a better driver...' selected and click 'Next'.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_155158803.jpg" alt="Update Device Driver Wizard" width="33%" /> </p>
Check 'Specify a location' and click 'Browse'. It'll take awhile, especially if you don't change it from 'A:\' to 'C:\'. If you left is as 'A:\' (floppy drive) it'll usually throw an error. Just click 'Cancel' to bring up the 'Browse for Folder' dialog.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_155342825.jpg" alt="Browse for Folder" width="33%" /> </p>
All of the standard drivers that QuickInstall always copies are in 'C:\Driver\'. Any connected/installed devices that use these drivers should already be set up, but if you add a new device (commonly USB) the drivers may be in there.
If you told QuickInstall to copy the extra drivers, they're in 'C:\driver.ex\' which is what I tried. If QuickInstall didn't copy them over, they're on the QuickInstall CD 'D:\driver.ex'.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_155351285.jpg" alt="VBE Miniport - Standard PCI Graphics Adapter (VGA)" width="33%" /> </p>
It found a driver 'VBE Miniport - Standard PCI Graphics Adapter (VGA)'. This is actually the wrong driver but it did let the laptop use higher resolutions and colors. (Stay tuned, I found it manually later.)

VBE stands for VESA BIOS Extensions and it's a 90s standard that allowed a generic way for software to use higher resolutions and colors on different video cards. This was instead of every piece of DOS software needing a million different versions of the video handling code to work on all the popular video cards.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_155404602.jpg" alt="Do you want to restart your computer now?" width="33%" /> </p>
I selected 'No' to restarting the computer to try for the sound driver.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_155418083.jpg" alt="Missing driver" width="33%" /> </p>
This time, since there's no driver, there's a 'Reinstall Driver' button in the 'General' tab of device properties.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_155437948.jpg" alt="unable to locate a driver" width="33%" /> </p>
Just like before, I had it search for a driver in 'C:\driver.ex\'. Unfortunately it didn't find one.



# Restarting & HWiNFO

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_155617269.jpg" alt="256 Colors" width="33%" /> </p>
I restarted Windows. After it booted to the desktop, I right clicked the desktop and clicked 'Properties', then the 'Settings' tab to change the resolution. This time it booted into 256-color mode instead of 16-color, but it's still at 640x480. I selected 'True Color (24 bit)' and the highest resolution.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_155630863.jpg" alt="Changing color settings" width="33%" /> </p>
I wasn't running any programs so I selected 'Apply the new color settings without restarting?' and clicked 'OK'. A dialog box popped up warning me it would resize the desktop and that if it wasn't working, to just wait 15 seconds. I clicked 'OK'.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_155643189.jpg" alt="Not quite enough pixels" width="33%" /> </p>
It resized the desktop to 1280x1024, but it still didn't fill the screen since we're not using the correct drivers. By the way, we see here that alot of these older laptops don't scale lower resolutions to fill the whole screen. I clicked 'Yes' to keep the new screen mode.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_155742420.jpg" alt="extras\Tools" width="33%" /> </p>
I opened up 'My Computer' and navigated to 'c:\extras\Tools\' where HWiNFO32.exe is. If you didn't copy over the extras during installation, it's on the QuickInstall CD. However, this program will crash if you try to run it directly from the CD, so copy it to the hard drive. Watch out, because if you drag and drop a single exe file to the desktop in Windows 9x, it'll just make a shortcut to it. So if you need to, you'll need to copy and paste with CTRL+C then CTRL+V.

So I double clicked on HWiNFO32.exe. Then a dialog box popped up and I clicked 'Start', leaving the drop down menu below set to 'Full mode'.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_160036330.jpg" alt="HWiNFO 32" width="33%" /> </p>
This tool usually has information about graphics and sound hardware, even if Device Manager only says 'Unknown Device'. Here we see that we have ATI Rage M3 Mobility with 8MB of VRAM. I like to double check the specs of the graphics chip/card when running Windows 98 because HWiNFO isn't quite as solid as when it's run on NT-based versions like 2000/XP and later. Techpowerup.com confirms the VRAM. [https://www.techpowerup.com/gpu-specs/rage-mobility-m3.c2178](https://www.techpowerup.com/gpu-specs/rage-mobility-m3.c2178)

Quick history lesson, AMD bought ATI in the mid-to-late 2000s.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_160115952.jpg" alt="Checking the sound card" width="33%" /> </p>
HWiNFO lists the sound card/chip as 'ESS Technology ES1983S Maestro-3i PCI Audio Accelerator'. I checked [vogonsdrivers.com](https://vogonsdrivers.com/) for graphics and sound drivers. They didn't have the exact ones. I did try one of the ATI Rage drivers but it didn't work. These early mobile graphics chips sometimes have hyper specific drivers. 

If HWiNFO doesn't recognize certain devices or they don't even show up in Device Manager, you may need to install chipset drivers. Most of the chipset drivers you'll need are available in the extras folder from QuickInstall or if you copied the extras folder 'C:\extras\Drivers'. Additionally, the general NVIDIA GeForce graphics driver is available there as 'C:\extras\Drivers\NVIDIA\45.23_forceware_win9x_english.exe'. It usually works for all desktop NVIDIA GPUs, but not always the mobile chips. The later 81.98 is also there, but the 45.23 version is generally preferred for Windows 9x.

If you can't find certain drivers, you can still sell it as-is, noting which drivers are missing. Graphics and sound are the important ones because these retro versions of Windows are usually used for games. I often don't bother with the modem driver, especially for Windows 98. Most people buying these really old one probably have more knowledge about retro PCs than we do.

# Manually finding drivers

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_160459437.jpg" alt="duckduckgo.com ati rage m3 mobility driver" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_160532783.jpg" alt="duckduckgo.com ess es1983s maestro-3i pci driver" width="33%" /> </p>
Searching online often turns up results from dell (might work on other brands, too). You may need to specify 'Windows 98' in the search sometimes. Just clicking the top links in this case would probably have worked. However, there was another option in this case.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_160624057.jpg" alt="Dell Latitude C600 support page" width="33%" /> </p>
Unlike HP, which took basically all of their "unsupported" help pages down, Dell still has most of them. I clicked 'Drivers & Downloads' on the left.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_160637299.jpg" alt="Choose your Operating System" width="33%" /> </p>
The default OS selected was Windows XP which would've given the wrong drivers. Windows 2000 and XP are both based on variants of the NT 5 kernel whereas Windows Me/9x aren't based on NT at all. Some old drivers package both kinds together but these ones didn't.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_160700663.jpg" alt="We found the drivers!" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_160706143.jpg" alt="Download Selected" width="33%" /> </p>
I selected just the two missing drivers. Many of these drivers are for different variants of the same model and won't even apply. If the drivers QuickInstall include work fine, there's no need to mess with it. Clicking 'Download Selected' triggered 2 separate downloads, so that's another reason not to select more than you need.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_160839976.jpg" alt="USB drive in Windows 9x" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_160857006.jpg" alt="Copy to desktop." width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_160929694.jpg" alt="Eject" width="33%" /> </p>
I put them on a flash drive (Formatted as FAT32 with MBR partition table. Windows 9x needs patches to read NTFS or GPT). I copied them to the desktop. Again, watch out, because if you drag and drop a single exe file to the desktop in Windows 9x, it'll just make a shortcut to it. So if you need to, you'll need to copy and paste with CTRL+C then CTRL+V. If it's old enough to be putting Windows 98, it probably only has USB 1.1 (or even sometimes 1.0) if it has USB at all.

# Installing the drivers

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_161009320.jpg" alt="WinZip Self-Extractor" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_161028610.jpg" alt="96 files(s) unzipped successfully" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_161042399.jpg" alt="SETUP.HTML" width="33%" /> </p>
I double clicked the first one, which turned out to be the audio drivers. Dell usually uses these WinZip Self-Extractor packages. Note that this one calls out Windows 98 as supported. I click 'OK' then 'Unzip'. After clicking 'OK' after it unzipped the files, it automatically opened an HTML page in Internet Explorer. Depending on the driver, you may need to open something manually. I clicked the 'Install Now' button on the page and like it instructed, selected 'Run this program from its current location' before clicking 'OK'. 

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_161050181.jpg" alt="Unsigned driver" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_161113370.jpg" alt="Upgrade Drivers" width="33%" /> </p>
Then it complained about it being unsigned. This will never be a production machine so it doesn't matter. I clicked 'Yes'. I clicked 'Next'. After running through the installer, I selected 'No' to not reboot Windows.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_161216518.jpg" alt="SETUP.HTML" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_161240677.jpg" alt="ATI Driver" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_161255039.jpg" alt="The driver being installed is older..." width="33%" /> </p>
Much the same for Dell's ATI graphics driver, except that this one complained about being older than the generic VBE driver. I clicked 'Yes' to install the ATI driver.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_161315854.jpg" alt="Setup Complete" width="33%" /> </p>
This time, I let it restart.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_161357210.jpg" alt="New Hardware Found" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_161407222.jpg" alt="Insert Disk" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_165102046.jpg" alt="Copying Files..." width="33%" /> </p>
It complained about some file it couldn't find for the sound driver, but it was already giving me sound. I clicked 'Skip File' however many times and it completed.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_165404290.jpg" alt="1400 by 1050 pixels" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_165432420.jpg" alt="Device Manager" width="33%" /> </p>
Once Windows got back to the desktop, I found that we're running at the incredibly strange but high resolution 1400x1050. I guess that's the 4:3 version of 1680x1050.

# Checking Direct3D

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_165506900.jpg" alt="Start>Run..." width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_165515996.jpg" alt="dxdiag" width="33%" /> </p>
Click on Start>Run. Run 'dxdiag'

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_165534784.jpg" alt="DirectX Diagnostic Tool" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_165547621.jpg" alt="Display 1" width="33%" /> </p>
We see that the drivers didn't install Direct3D support. Not that some of the lat 90s laptop have graphics chips without any 3D acceleration. This one does, though. 

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_165620115.jpg" alt="Trying DirectX 9" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_170242907.jpg" alt="It doesn't like it." width="33%" /> </p>
I tried installing DirectX 9 which was included in the extras. I'm skipping over all the steps because in the end it caused programs to crash. The preferred version of DirectX for Windows 98 is 8.1, which is what the QuickInstall have preinstalled on their '98SE Micro' iso image. I ended up downloading DirectX 8.1 from [https://www.majorgeeks.com/files/details/directx_legacy.html](https://www.majorgeeks.com/files/details/directx_legacy.html)

Anyways, I got to reinstall Windows 98 and do all of that again. Truly, the Windows 9x experience.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_173714995.jpg" alt="directx81.exe WinZip Self-Extractor" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_173749442.jpg" alt="DXSetup.exe" width="33%" /> </p>
This time it didn't automatically open anything. I could've just made a folder on the desktop and deleted it later since it extracted to temp by default.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_173756925.jpg" alt="License agreement" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_173801686.jpg" alt="Click Install" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_173839962.jpg" alt="setup needs to restart your machine" width="33%" /> </p>
Did the install. Clicked 'OK' to restart.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_174014288.jpg" alt="dxdiag" width="33%" /> </p>
<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_174026027.jpg" alt="Spinning cube" width="33%" /> </p>
This time dxdiag shows DirectX 8.1 and the cube test uses the Direct3D 8 logo instead.

<p float="left"> <img src="https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_174349431.jpg" alt="HWiNFO and everything's finished." width="33%" /> </p>
And now HWiNFO opens without crashing. I like to arrange a screen like this on these retro PCs to show off the specs. Note that unlike today, (anything running Windows 9x and earlier) the sound card/chip matters, mostly for DOS software compatibility.