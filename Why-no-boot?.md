In order to POST / see the firmware (BIOS/CMOS/UEFI) screen, you need these things to be working:
- Power
- CPU
- RAM
- Motherboard
- Video

You don't need a boot drive or an OS just to see the BIOS screen.

If nothing is obviously wrong, many times reseating the RAM (pulling it out, putting it back in) can get it working.

If you have an unknown or suspect system, you can try swapping in known good parts to see if it'll work. You can also swap unknown/suspect parts into a known good system to see if it'll still work or not.

## Power Supply
- Is the PSU connected to the wall? Is the power strip on? Is the PSU switch on?
- Is the PSU connected properly to the 20/24-pin motherboard connector? The 4/8-pin CPU connector? The GPU? (if needed).
- Is the power switch working and connected to the motherboard?
- Does the PSU have good 5V and 12V rails?
- Does the PSU have sufficient wattage? Check the power requirements for the CPU and GPU.

## CPU
- Does the CPU work?
- Does the motherboard support this particular one? For instance, 7th and 8th gen Intel Core i are the same physical socket but some board only support 8th gen while some support both.
- Is the BIOS out of date? Particularly for long lived sockets like AMD's AM4, you may need to swap in an older CPU and update the BIOS to support the CPU you want.
- Bent/missing pins? (AM4 and older, old Intel) Usually you can bend CPU pins back and they'll work. If they're missing, it's scrap. You can chuck it in the scrap CPU gold lot bucket.
- Damaged by overheating/overclocking. Sometimes CPUs have had a hard life and are marginal.
- Adequate cooling. For a few seconds you can run it without a cooler. If you want to run it temporarily for a few minutes for testing, you can rest a cooler on top and plug in the fan.
- Is it installed correctly? If it's not installed with the correct orientation, that could lead to the CPU and/or the socket being damaged.

## RAM
- Often manifets as beeping or flashing error codes.
- Does they work? Try one at a time. Certain mismatched sticks may just not like each other.
- Try reseating them.
- Some chipsets (like Intel X99) do some sort of "memory training" calibration when it detects a change in RAM. You may need to wait a few minutes.
- Correct speed? Check both the CPU and the motherboard chipset.
- Server vs desktop RAM. Some generations of server RAM (ECC) won't work in desktops and vice versa.
- Correct type? In particular, DDR3 comes in regular and low voltage DDR3L in both desktop and laptop sizes. Some boards will work with both, and others won't. Some office PCs or All-in-Ones will have "DDR3L Only" printed on the motherboard.
- Damaged, dusty, corroded slots? You can try cleaning them, or maybe the CPU/motherboard isn't working.

## Motherboard
- Does it work?
- Is the CPU installed correctly?
- Is the socket damaged? (LGA sockets where the motherboard has those tiny pins are quite fragile.)
- Corrosion, short circuits, bent pins, cracks?

## Video
- Is the monitor on and on the correct input?
- Yep, does it work? We keep some of the single slot "display adapter" graphics cards that don't take external power for testing.
- Try reseating it.
- Integrated vs dedicated graphics? Usually you plug the video cable into the GPU if there is one.
- Does the CPU/motherboard support integrated graphics? Even if a motherboard has video ports, not all of the compatible CPUs have integrated graphics.
- Bad port/cable? Try the others.
- Is the card slot good?
- Is integrated/dedicated graphics enabled/disabled in the BIOS?
- Some newer PCIe cards don't work in older motherboards and some older PCIe cards aren't supported by newer motherboards.
