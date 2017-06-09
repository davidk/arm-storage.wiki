Want to compile things, but don't want to install the entire golang toolchain? Do everything inside docker instead.

    # For a number of reasons this is not quite 'sane', but YMMV & YOLO
    # This also generates static binaries; remove CGO_ENABLED=0 to generate dynamically linked binaries

    docker pull arm32v7/golang
    echo -e '#!/bin/bash\ndocker run -e CGO_ENABLED=0 --rm -v ${PWD}:/go/:z -it arm32v7/golang go $@' | sudo tee /usr/local/bin/go
    sudo chmod +x /usr/local/bin/go
