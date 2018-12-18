Perkeep is optional. Instructions are provided for the curious!

Perkeep is useful for backing up social media content and other bits and pieces (like photos) that are easy to pile into a corner and forget about. Right now Perkeep is in the early stages of usability, but giving it a whirl is pretty easy.

For a more through overview of Perkeep, [look here](https://perkeep.org/doc/overview).

### Installing Perkeep

Note: Perkeep can sometimes fail to build inside this container (some of the asm bits are fickle). This is intermittent, and I haven't been able to reproduce reliably to form a usable upstream bug report.

    # Building the container -- skip this if you want to download a pre-built version
    mkdir perkeep && cd perkeep
    curl https://raw.githubusercontent.com/davidk/arm-storage/master/Dockerfiles/perkeep/Dockerfile > Dockerfile
    docker build -t perkeep .

Running Perkeep:   

    # Running perkeep, on port 3179
    docker run -d -p 0.0.0.0:3179:3179 \
        --name perkeep \
        -v $HOME/.config/lego/certificates/$HOSTNAME.key:/root/.config/perkeep/certs/private.key \
        -v $HOME/.config/lego/certificates/$HOSTNAME.crt:/root/.config/perkeep/certs/public.crt \
        -v $HOME/.config/perkeep:/root/.config/perkeep/ \
        -v /media/disk/perkeep_files:/root/var/perkeep \
        --restart unless-stopped \
        keyglitch/arm-storage:perkeep

### Storing Perkeep's data in Minio

#### Subdomains

Setting up a subdomain that points to minio called `mybucket.your-minio-instance-no-port.example.com` will cause Perkeep to use `mybucket` on Minio instance `your-minio-instance-no-port.example.com` to store blobs.

The `docker run` command stays the same, including the volume mounts (the indexes are built on disk).

#### Perkeep configuration

It's possible to make Perkeep use Minio's storage for blobs, instead of putting Perkeep on a single drive. The configuration looks something like this:

`~/.config/perkeep/server-config.json` (be sure to change `auth`, `baseURL`, `identity`, and `s3` to your own values)

        {
            "https": true,
            "httpsCert": "/home/perkeep/.config/perkeep/certs/public.crt",
            "httpsKey": "/home/perkeep/.config/perkeep/certs/private.key",
            "identitySecretRing": "/home/perkeep/.config/perkeep/identity-secring.gpg",
            "packRelated": true,
            "levelDB": "/home/perkeep/var/perkeep/index.leveldb",
            "auth": "userpass:perkeep:your_perkeep_password:+localhost",
            "listen": "0.0.0.0:3179",
            "baseURL": "https://perkeep.example.com:3179",
            "identity": "DECAFBAD",
            "s3": "MINIO_ACCESS_KEY_HERE:MINIO_SECRET_KEY_HERE:MINIO_BUCKET_NAME:your-minio-instance-no-port.example.com"
        }

There doesn't seem to be anything other than [virtual-hosted-style URLs](https://docs.aws.amazon.com/AmazonS3/latest/dev/UsingBucket.html#access-bucket-intro) for access, so Minio will have to be configured appropriately. 

#### Minio configuration

Here's a sample **minio** configuration ([find more information on all the knobs here](https://docs.minio.io/docs/minio-server-configuration-guide.html)):

Put this in `~/.config/minio/config.json` (in this configuration `domain` and `region` were the only variables changed):

	{
		"version": "28",
		"credential": {
			"accessKey": "MINIO_ACCESS_KEY_HERE",
			"secretKey": "MINIO_SECRET_KEY_HERE"
		},
		"region": "us-east-1",
		"browser": "on",
		"worm": "off",
		"domain": "your-minio-instance-no-port.example.com",
		"storageclass": {
			"standard": "",
			"rrs": ""
		},
		"cache": {
			"drives": [],
			"expiry": 90,
			"maxuse": 80,
			"exclude": []
		},
		"logger": {
			"console": {
				"enabled": true
			},
			"http": {
				"1": {
					"enabled": false,
					"endpoint": ""
				}
			}
		}
	}