Note: systemd-sysusers is unavailable until most of sid trickles down (and from there to the various Debian forks). Snapping it up from the build container (as well as the library it needs) is a hacky workaround for now.

# Getting rkt up and running
    
    # Install dependencies

    sudo apt-get install systemd-container git -y
    sudo useradd rkt


# Building rkt using docker
    git clone https://github.com/rkt/rkt
    cd rkt

    docker run -v $PWD:/opt/rkt \
    arm32v7/debian:unstable \
    /bin/bash -c "cd /opt/rkt \
    && ./scripts/install-deps-debian-sid.sh \
    && apt-get install -y systemd && ./autogen.sh \
    && ./configure --disable-tpm --with-stage1-flavors=host \
    && GOARCH=arm GOARM=7 make \
    && cp /bin/systemd-sysusers . \
    && cp /usr/lib/systemd/libsystemd-shared-232.so ."

    sudo cp ./systemd-sysusers /usr/local/bin/
    sudo cp ./libsystemd-shared-232.so /lib
    cd build-rkt-1.26.0+git/target/bin
    sudo cp * /usr/local/bin/

    # Meta
    sudo rkt run --interactive docker://arm32v7/debian --insecure-options=image