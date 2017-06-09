# Go using Docker    

    # For a number of reasons this is not quite 'sane', but YMMV & YOLO
    # This also generates static binaries; remove CGO_ENABLED=0 to generate dynamically linked binaries

    docker pull arm32v7/golang
    echo -e '#!/bin/bash\ndocker run -e CGO_ENABLED=0 --rm -v ${PWD}:/go/:z -it arm32v7/golang go $@' | sudo tee /usr/local/bin/go
    sudo chmod +x /usr/local/bin/go

... Bonus round / detour ...

# Getting rkt up and running
    
    # Install dependencies

    sudo apt-get install systemd-container -y
    sudo useradd rkt

# Building rkt using docker

    docker run -v $PWD:/opt/rkt arm32v7/debian:sid /bin/bash -c "cd /opt/rkt && ./scripts/install-deps-debian-sid.sh && ./autogen.sh && ./configure --disable-tpm --with-stage1-flavors=host && GOARCH=arm GOARM=7 make"