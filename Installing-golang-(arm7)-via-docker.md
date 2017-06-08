    docker pull arm32v7/golang
    echo -e '#!/bin/bash\ndocker run -e CGO_ENABLED=0 --rm -v ${PWD}:/go/:z -it arm32v7/golang go $@' | sudo tee /usr/local/bin/go