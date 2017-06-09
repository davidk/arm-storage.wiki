# This generates static binaries; remove CGO_ENABLED=0 to generate dynamically linked binaries

    docker pull arm32v7/golang
    echo -e '#!/bin/bash\ndocker run -e CGO_ENABLED=0 --rm -v ${PWD}:/go/:z -it arm32v7/golang go $@' | sudo tee /usr/local/bin/go

# Trying to build rkt using docker

    docker run -v $PWD:/opt/rkt arm32v7/debian:sid /bin/bash -c "cd /opt/rkt && ./scripts/install-deps-debian-sid.sh && ./autogen.sh && ./configure && make"

Setting the ARM feature triplet (h/t: https://github.com/japaric/rust-cross )