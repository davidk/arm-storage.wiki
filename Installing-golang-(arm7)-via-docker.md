    docker pull arm32v7/golang
    echo -e '#!/bin/bash\ndocker run --rm -v ${PWD}:/go/:z -it arm32v7/golang go $@' | sudo tee /usr/local/sbin/go