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
