Perkeep is useful for backing up social media content and other bits and pieces (like photos) that are easy to pile into a corner and forget about. Right now Perkeep is in the early stages of usability, but giving it a whirl is pretty easy.

For a more through overview of Perkeep, [look here](https://camlistore.org/doc/overview).

### Installing Perkeep

Note: Perkeep can sometimes fail to build inside this container (some of the asm bits are fickle). This is intermittent, and I haven't been able to reproduce reliably to form a usable upstream bug report.

    # Building the container -- skip this if you want to download a pre-built version
    mkdir perkeep && cd perkeep
    curl https://raw.githubusercontent.com/davidk/arm-storage/master/Dockerfiles/perkeep/Dockerfile > Dockerfile
    docker build -t perkeep .
   
    # Running perkeep, on port 3179
    docker run -d -p 0.0.0.0:3179:3179 \
        --name perkeep \
        -v $HOME/.config/lego/certificates/$HOSTNAME.key:/root/.config/perkeep/certs/private.key \
        -v $HOME/.config/lego/certificates/$HOSTNAME.crt:/root/.config/perkeep/certs/public.crt \
        -v $HOME/.config/perkeep:/root/.config/perkeep/ \
        -v /media/disk/perkeep_files:/root/var/perkeep \
        --restart unless-stopped \
        perkeep

### Storing Perkeep's data in Minio

It's possible to make Perkeep use Minio's storage for blobs, instead of putting Perkeep on a single drive. The configuration looks something like this:

        {
            "https": true,
            "httpsCert": "/home/perkeep/.config/perkeep/certs/public.crt",
            "httpsKey": "/home/perkeep/.config/perkeep/certs/private.key",
            "identitySecretRing": "/home/perkeep/.config/perkeep/identity-secring.gpg",
            "packRelated": true,
            "levelDB": "/home/perkeep/var/perkeep/index.leveldb",
            "auth": "userpass:perkeep:your_perkeep_password:+localhost",
            "listen": "0.0.0.0:3180",
            "baseURL": "https://perkeep.example.com:3180",
            "identity": "DECAFBAD",
            "s3": "MINIO_ACCESS_KEY_HERE:MINIO_SECRET_KEY_HERE:MINIO_BUCKET_NAME:your-minio-instance-no-port.example.com"
        }


