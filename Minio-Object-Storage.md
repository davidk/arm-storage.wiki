### Minio Object Storage

Minio no longer provides a Dockerfile/pre-built image for armhf architectures. However, we can still build one ourselves.

Check out the [Minio armhf Dockerfile](https://raw.githubusercontent.com/davidk/arm-storage/master/Dockerfiles/minio/Dockerfile) to build your own Minio container with the latest changes.

The one on the Hub is re-built occasionally, at random, and can be pulled by doing:

`docker pull keyglitch/arm-storage:minio-latest`

# Adding mount points for an external disk

Use 4+ disks for [erasure code minio](https://docs.minio.io/docs/minio-erasure-code-quickstart-guide) (bitrot/drive loss protection).
    
    # UUID will be unique to your drive/disk. To getyour drives' UUIDs, run the following:     
    sudo blkid
  
    # Adding disk to mount on boot
    echo 'UUID="UUID_GOES_HERE" /media/disk ext4 rw,noatime,nofail 0 0' | sudo tee -a /etc/fstab
    echo 'UUID="UUID_GOES_HERE" /media/disk2 ext4 rw,noatime,nofail 0 0' | sudo tee -a /etc/fstab
    echo 'UUID="UUID_GOES_HERE" /media/disk3 ext4 rw,noatime,nofail 0 0' | sudo tee -a /etc/fstab
    echo 'UUID="UUID_GOES_HERE" /media/disk4 ext4 rw,noatime,nofail 0 0' | sudo tee -a /etc/fstab
    sudo mount -a
    sudo mkdir -p /media/disk/minio-storage
    sudo mkdir -p /media/disk2/minio-storage
    sudo mkdir -p /media/disk3/minio-storage    
    sudo mkdir -p /media/disk4/minio-storage

# Starting Minio

    # Minio will be started every time the Docker daemon is (so this container 
    # will come up on boot). Make sure $HOME is populated with certificate 
    # information before proceeding if SSL is desired.
    
    ls $HOME/.config/lego/certificates/$HOSTNAME.*

Running minio:

    docker run -d -p 0.0.0.0:443:9000 \
    --name minio-instance \
    -v /media/disk/minio-storage:/export \
    -v /media/disk2/minio-storage:/export2 \
    -v /media/disk3/minio-storage:/export3 \
    -v /media/disk4/minio-storage:/export4 \
    -v $HOME/.config/minio/:/root/.minio/ \
    -v $HOME/.config/lego/certificates/$HOSTNAME.key:/root/.minio/certs/private.key \
    -v $HOME/.config/lego/certificates/$HOSTNAME.crt:/root/.minio/certs/public.crt \
    --restart unless-stopped \
    keyglitch/arm-storage:minio-latest server /export

Minio will now be accessible on port 443. To login, run `docker logs minio-instance` to grab the necessary credentials. Or run `cat ~/.config/minio/config.json | jq -r '.credential|select(".accessKey|.secretKey")'` (sudo may be needed).

More information on configuring Minio can be found [here](https://docs.minio.io/docs/minio-server-configuration-guide.html).