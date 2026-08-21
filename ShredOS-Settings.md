The latest (as of writing) ShredOS v2025.11_30_x86-64_0.41 added system level pdf reports which is handy for us.
https://github.com/PartialVolume/shredos.x86_64/releases

I'm using "shredos-2025.11_30_i686_v0.41_20260521_lite.img" that I flashed to a USB drive with the dd command on linux. Our FOG project server already had a FTP server running with vsftpd so I created a new user called "ftpshred" for it since configuring ShredOS to use ftp requires putting the password in a plain text file. Make sure the FTP server is configured for writing.

To grub.cfg on the usb drive "/boot/grub/grub.cfg" & "/EFI/BOOT/grub.cfg" I added a new menuentry

`menuentry "ShredOS Auto" {
    linux /boot/bzImage console=tty3 loglevel=3 nomodeset shredos_exclude_boot_disc="yes" nwipe_options="-m prng -r 1 --autonuke --noblank --autopoweroff" shredos_config="ftp:192.168.1.123::ftpshred:MyPassword1!" shredos_output="ftp:192.168.1.123::ftpshred:MyPassword1!"
}`

nomodeset (fixes it on graphics cards/chips linux doesn't especially like)
shredos_exclude_boot_disc="yes" (pls no wipe my shredos usb stick)
nwipe_options="-m prng -r 1 --autonuke --noblank --autopoweroff"
* -m prng (method, random data)
* -r 1 (one round of random data)
* --autonuke (automatically start)
* --noblank (don't do an entire round of writing zeros to the drive)
* --autopoweroff (automatically save pdf reports and shut down)
* shredos_config="ftp:192.168.1.123::ftpshred:MyPassword1!" (gets nwipe.conf from ftp server. this has company name, address, etc. that gets put into the pdf reports)
* shredos_output="ftp:192.168.1.123::ftpshred:MyPassword1!" (writes log files and pdf reports to ftp server)


if you add "/dev/loop0" inside the nwipe_options field (inside the existing quote marks, without its own) it'll instead create and wipe a tiny ramdisk that it'll wipe instead for testing purposes.