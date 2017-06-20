### Minio Object Storage

Minio offers an ARM docker container on Docker Hub [here](https://hub.docker.com/r/minio/minio/tags/). Check out the [Minio armhf Dockerfile](https://raw.githubusercontent.com/minio/minio/master/Dockerfile.armhf) to build your own with the latest changes.
    
# Adding mount points for an external disk (1TB 2.5")

Use 4+ disks for [erasure code minio](https://docs.minio.io/docs/minio-erasure-code-quickstart-guide) (bit rot protection).
    
    # UUID will be unique to your drive/disk. To get /dev/sda1's UUID, run the following:     
    sudo blkid /dev/sda1
  
    # Adding disk to mount on boot
    echo 'UUID="5073-518C" /media/disk vfat rw,relatime,errors=remount-ro,uid=1000,gid=1000 0 0' | sudo tee -a /etc/fstab
    sudo mount -a
    sudo mkdir -p /media/disk/minio-storage
    
# Starting Minio

    # Minio will be started every time the Docker daemon is (so this container 
    # will come up on boot). Make sure $HOME is populated with certificate 
    # information before proceeding if SSL is desired.
    
    ls $HOME/.config/lego/certificates/$HOSTNAME.*
    
    docker run -d -p 0.0.0.0:9000:9000 \
    --name minio-instance \
    -v /media/disk/minio-storage:/export \
    -v $HOME/.config/minio/:/root/.minio/ \
    -v $HOME/.config/lego/certificates/$HOSTNAME.key:/root/.minio/certs/private.key \
    -v $HOME/.config/lego/certificates/$HOSTNAME.crt:/root/.minio/certs/public.crt \
    --restart unless-stopped \
    minio/minio:RELEASE-2017-06-13T19-01-01Z-armhf server /export
