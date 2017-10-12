Camlistore is useful for backing up social media content and other bits and pieces (like photos) that are easy to pile into a corner and forget about. Right now Camlistore is in the early stages of usability, but giving it a whirl is pretty easy.

For a more through overview of Camlistore, [look here](https://camlistore.org/doc/overview).

### Installing Camlistore

Note: Camlistore can fail to build inside this container (some of the asm bits are fickle)

    # Building the container -- skip this if you want to download a pre-built version
    mkdir camlistore && cd camlistore
    curl https://raw.githubusercontent.com/davidk/arm-storage/master/Dockerfiles/camlistore/Dockerfile > Dockerfile
    docker build -t camlistore .
   
    # Running camlistore, on port 3179 (this pulls a pre-built version from Docker hub) 
    docker run -d -p 0.0.0.0:3179:3179 \
        --name camlistore \
        -v $HOME/.config/lego/certificates/$HOSTNAME.key:/root/.config/camlistore/certs/private.key \
        -v $HOME/.config/lego/certificates/$HOSTNAME.crt:/root/.config/camlistore/certs/public.crt \
        -v $HOME/.config/camlistore:/root/.config/camlistore/ \
        -v /media/disk/camlistore_files:/root/var/camlistore \
        --restart unless-stopped \
        keyglitch/camlistore-arm

Permanently spinny disks are annoying. Make all /dev/sd stuff spin down through udev (h/t: https://wiki.archlinux.org/index.php/hdparm#Persistent_configuration_using_udev_rule)

    echo 'ACTION=="add|change", KERNEL=="sd[a-z]", ATTR{queue/rotational}=="1", RUN+="/usr/bin/hdparm -B 127 -S 12 /dev/%k"' | sudo tee -a /etc/udev/rules.d/50-hdparm.rules

Jumbo frames (for networks which support GigE) -- this works around stock dhcp cfg overriding MTU too:

    echo -e '\nauto eth0\niface eth0 inet dhcp\n\tpost-up /sbin/ifconfig eth0 mtu 9000' | sudo tee -a /etc/network/interfaces
