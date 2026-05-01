UNDER CONSTRUCTION


So here we have a laptop from just before Windows XP. It has a Intel Pentium III which I usually pair with Windows 98 even though this particular one is meant to be a Windows 2000 business laptop.

[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_182024111.jpg|Thumbnail]]
Sold on shopgoodwill for $77 April 29, 2026. [https://shopgoodwill.com/item/262303838](https://shopgoodwill.com/item/262303838)

The 2.5" IDE/ATA/PATA hard drive had failed. I replaced it with a larger 40GB one we already had tested and wiped. Alot of these have weird connectors that go on the actual pins. This one was keyed so it only went on correctly one way. Note that Windows 98 by default only supports drives up to 127GB.
[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_182837956.jpg|2.5" IDE hard drive]]

Sometimes you can find original restore CDs on archive.org but most of the time we just use Windows 98 QuickInstall. It's actually a stripped down live Linux CD who's only job is to format the drive and stream data from the disc to the disk as fast as possible.
[https://github.com/oerg866/win98-quickinstall/releases](https://github.com/oerg866/win98-quickinstall/releases)
I used the latest "stock" image of Windows 98 se "win98qi_v1.0.1a_stock.iso" burned to a high quality Sony CD-R on the slowest speed my modern computer could manage for the highest signal to noise ratio (10X speed). Burned discs are always weaker than commercially pressed discs. Sometimes the older optical drives have weakening lasers even if they aren't broken. Luckily, this one worked to boot. You may need to mess with the BIOS settings to boot the CD before the hard drive or sometimes they have a key to press for the boot menu.

## Partitioning the HDD

[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153525034.jpg|Press ENTER to start QuickInstall]]
Press ENTER to start QuickInstall

[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153555810.jpg|Welcome to Windows 9x/ME QuickInstall!]]
It booted. Now press enter to get to the menu.

[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153604023.jpg|Main Menu]]
Use the arrow keys and enter to selek disk.

[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153610080.jpg|Select the hard disk]]
Select the hard drive.

[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153625000.jpg|Partition menu]]
You may need to wait a couple minutes before this menu responds. If it doesn't already have an MBR partition table, it'll ask you if you want to make one first (yes). This menu only uses left/right, even for the second row of options. Select 'Delete' to remove all existing partitions.

[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153630317.jpg|Free space]]
Now select 'New'.

[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153632734.jpg|Partition size: 37.3G]]
Hit enter to use the whole disk. Then it gives an option of 'primary' or 'extended'. Just hit enter to select 'primary'.

[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153644628.jpg|Our new partition]]
Use the left/right arrow keys to select 'Write' to commit the changes. "The partition table has been altered." shows up near the bottom. Now select 'Quit' then 'Back' to return to the main menu. It will have a pop up first reminding you to format the partition in the install step.

## Installation

[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153659994.jpg|Main Menu again]]
Now select 'Install'. Then select the drive we just partitioned from the list.

[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153723524.jpg|Configuration]]
Now we select all the options we want. Up/down to select an option, left/right to change YES/NO, Enter to start the install. From the defaults, I change 'Skip legacy non-PnP' to 'NO'. I also change 'Copy extended driver library' & 'Copy extras folder' to 'YES' unless the hard drive is small, like less than a couple gigs.

[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_153924251.jpg|Progress bars]]

[[https://github.com/CompProd/GWComputerRefurbGuide/blob/main/pics/Win98DellLatC600/PXL_20260424_154205199.jpg|Reboot ]]
Now select 'Reboot'. Windows 98 will need to have several rounds of rebooting and detecting drivers before you get to the desktop.


UNDER CONSTRUCTION