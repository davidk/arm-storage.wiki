This page is a record of attempting to get rkt working on the Odroid XU4. The current status is that it kinda works, but isn't ideal at all to install with an out-of-date systemd.

Note: systemd-sysusers is unavailable until most of sid trickles down (and from there to the various Debian forks). Snapping it up from the build container (as well as the library it needs) is a hacky workaround for now.

    sudo rkt run --interactive docker://arm32v7/debian --insecure-options=image
    stage1: cannot get environment: rkt needs systemd-nspawn >= 220. /usr/bin/systemd-nspawn version not supported: systemd 215

Note 2: On the _Raspberry Pi 3_ this requires additional hacks, which aren't covered yet. IIRC libraries are not linked, so ldd/ldconfig -v your way out

# Getting rkt up and running (Odroid XU4)
    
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