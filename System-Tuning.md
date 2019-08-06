This system tuning balances for safety and performance (jumbo frames / disabling UAS). 

### Speedup: Jumbo frames (for networks which support GigE) -- this works around stock dhcp cfg overriding MTU too:

    echo -e '\nauto eth0\niface eth0 inet dhcp\n\tpost-up /sbin/ifconfig eth0 mtu 9000' | sudo tee -a /etc/network/interfaces

### Quiet: Permanently spinny disks are annoying. 

Make all /dev/sd stuff spin down through udev (h/t: [Arch Linux Wiki](https://wiki.archlinux.org/index.php/hdparm#Persistent_configuration_using_udev_rule))

    echo 'ACTION=="add|change", KERNEL=="sd[a-z]", ATTR{queue/rotational}=="1", RUN+="/sbin/hdparm -B 127 -S 12 /dev/%k"' | sudo tee -a /etc/udev/rules.d/50-hdparm.rules
    sudo udevadm control --reload-rules && sudo udevadm trigger
    
    # To check that the changes above applied, query your disks (the value 127 should now be set on supported drives):
    sudo hdparm -I /dev/sd{a,b,c} | grep level
	Advanced power management level: 127
	Advanced power management level: 127
	Advanced power management level: 127

### [IMPORTANT] Disk dropouts: USB disk drive quirks, disable UAS

UAS can cause instability (disks might disappear under load). An unsightly bandaid is to disable it, at the expense of some performance (the file is located in `/media/boot/boot.ini`): https://wiki.odroid.com/odroid-xu4/os_images/linux/ubuntu_4.14/20171213#known_issues_and_tips

To easily find the USB VID/PID of your disks, run the following:

`lsusb -tv`

Then add `usb-storage.quirks=YOUR:OWN:u,VALUES:HERE:u,FROM:LSUSB:u` to `setenv bootargs`, separating each unique USB VID/PID with a `,` and substituting your own values.

You should end up with something in `/media/boot/boot.ini` that looks like this:

    setenv bootargs "${bootrootfs} ${videoconfig} ${hdmi_phy_control} ${hid_quirks} smsc95xx.macaddr=${macaddr} ${external_watchdog} usb-storage.quirks=999A:888B:u,111d:0222:u,0333:a441:u"
