Jumbo frames (for networks which support GigE) -- this works around stock dhcp cfg overriding MTU too:

    echo -e '\nauto eth0\niface eth0 inet dhcp\n\tpost-up /sbin/ifconfig eth0 mtu 9000' | sudo tee -a /etc/network/interfaces

Permanently spinny disks are annoying. Make all /dev/sd stuff spin down through udev (h/t: [Arch Linux Wiki](https://wiki.archlinux.org/index.php/hdparm#Persistent_configuration_using_udev_rule))

    echo 'ACTION=="add|change", KERNEL=="sd[a-z]", ATTR{queue/rotational}=="1", RUN+="/usr/bin/hdparm -B 127 -S 12 /dev/%k"' | sudo tee -a /etc/udev/rules.d/50-hdparm.rules