install debian 13
I prefer text based installer but both are basically the same
change hostname to debfog
blank root password
user debfog (not "fogproject")
central time
software selection
	deselect "debian desktop environment", GNOME
	select SSH server

restart debfog
log in
"ip a" to get ip address
"ssh debfog@192.168.122.40" (so you can copy/paste)

sudo apt update
sudo apt upgrade
sudo apt install curl

https://docs.fogproject.org/en/latest/installation/ (for up to date instructions)

(we were previously using fog project 1.5.x, it seems 1.6 is the default instructions)

curl -fsSL https://raw.githubusercontent.com/FOGProject/fogproject/working-1.6/bin/bootstrap.sh | sudo bash -s -- --channel beta

pick default options
"How should this server handle HTTPS, netboot and Secure Boot?"
our old server was using http-only, not sure about these options. I guess just standard

https://192.168.122.40/fog/management/
default username and password "fog" "password"


##systemd dns
sudo apt install systemd-resolved
sudo nano /etc/systemd/resolved.conf

uncomment DNS= (optionally FallbackDNS and other fields)


##static ip
sudo nano /etc/network/interfaces

#comment out (replace enp1s0 with whatever your network interface name is
iface enp1s0 inet dhcp

#then add
`
iface enp1s0 inet static
        address 192.168.122.40
        netmask 255.255.255.0
        gateway 192.168.122.1
`

#sudo reboot to make sure it's working
#if you changed the ip address since installing fog project, also update the ip address in /tftpboot/default.ipxe and /opt/fog/.fogsettings then run /root/fogproject/bin/updatefog.sh
#as of writing, it doesn't properly update the ip for the background

##dnsmasq (proxy dhcp)
sudo apt install dnsmasq


#copy the basic configuration from https://wiki.fogproject.org/wiki/index.php?title=ProxyDHCP_with_dnsmasq
#replace <fog_server_IP> with your static IP
#the options for .kpxe/.kkpxe/.efi files in /tftpboot
#we've had issues where the menu doesn't have keyboard input when using ipxe.efi, I always replace it with snponly.efi which is the uefi equivalent of undionly.kpxe where it just uses built in drivers

sudo nano /etc/dnsmasq.d/ltsp.conf

---------------
`
# Don't function as a DNS server:
port=0

# Log lots of extra information about DHCP transactions.
log-dhcp

# Set the root directory for files available via FTP.
tftp-root=/tftpboot

# The boot filename, Server name, Server Ip Address
dhcp-boot=undionly.kpxe,,192.168.122.40

# Disable re-use of the DHCP servername and filename fields as extra
# option space. That's to avoid confusing some old or broken DHCP clients.
dhcp-no-override

# inspect the vendor class string and match the text to set the tag
dhcp-vendorclass=BIOS,PXEClient:Arch:00000
dhcp-vendorclass=UEFI32,PXEClient:Arch:00006
dhcp-vendorclass=UEFI,PXEClient:Arch:00007
dhcp-vendorclass=UEFI64,PXEClient:Arch:00009

# Set the boot file name based on the matching tag from the vendor class (above)
dhcp-boot=net:UEFI32,i386-efi/snponly.efi,,192.168.122.40
dhcp-boot=net:UEFI,snponly.efi,,192.168.122.40
dhcp-boot=net:UEFI64,snponly.efi,,192.168.122.40

# PXE menu.  The first part is the text displayed to the user.  The second is the timeout, in seconds.
pxe-prompt="Booting FOG Client", 1

# The known types are x86PC, PC98, IA64_EFI, Alpha, Arc_x86,
# Intel_Lean_Client, IA32_EFI, BC_EFI, Xscale_EFI and X86-64_EFI
# This option is first and will be the default if there is no input from the user.
pxe-service=X86PC, "Boot to FOG", undionly.kpxe
pxe-service=X86-64_EFI, "Boot to FOG UEFI", secureboot/snponly-shimx64.efi
pxe-service=BC_EFI, "Boot to FOG UEFI PXE-BC", snponly.efi

dhcp-range=192.168.122.40,proxy
`
---------------

#restart to make sure dnsmasq has the updated settings

##adjust menu settings
192.168.122.40/fog/management
FOG Configuration>iPXE Menu Configuration
	FOG_PXE_MENU_TIMEOUT increase from 3 to 20 or 30 seconds
	FOG_BOOT_EXIT_TYPE (defaults to SANBOOT)
	FOG_EFI_BOOT_EXIT_TYPE (now defaults to SANBOOT, formerly GRUB or REFIND_EFI which caused problems for us)

iPXE Menu>fog.deployimage>Menu Parameters
delete login
add
set username fog
set password password

create images
register hosts
	Perform Full Host Registration and Inventory
	make up a hostname
	? to list images
	enter number
	just press enter to skip everything else
	after getting to the ipxe menu, shut down
	
go to fog dashboard, list all hosts
click on rows to select hosts
click capture button above the rows
boot or reboot (virtual) machines to network, it should automatically start imaging


