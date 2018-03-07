# Restic

With Restic, we can push backups up to Minio on the Odroid. There isn't any server-side component (Minio just has to be listening), so this can all be done locally on your own computer.

* [Download the latest restic release here](https://github.com/restic/restic/releases)

### On the Odroid, with the [Minio container running](Minio-Object-Storage):

`docker logs minio 2>/dev/null | grep -E '(Access|Secret)Key:' | tail -n2`

#### This will give you the `AccessKey` and the `SecretKey`.

`export AWS_ACCESS_KEY_ID="myAccessKey"`

`export AWS_SECRET_ACCESS_KEY="mySecretKey"`

----

Shortcuts:

`export AWS_ACCESS_KEY_ID="$(docker logs minio 2>/dev/null | grep -E 'AccessKey:' | tail -n1 | cut -d' ' -f2)"`

`export AWS_SECRET_ACCESS_KEY="$(docker logs minio 2>/dev/null | grep -E 'SecretKey:' | tail -n1 | cut -d' ' -f2)"`

### Change the following to match your own Minio instance

`./restic -r s3:https://example.com:9000/restic-backup init`

Restic will ask for a password and confirmation. Keep it safe (required to recover backups / interact with the repository).

### To run a backup:

`./restic -r s3:https://example.com:9000/restic-backup backup ~`

Restic will ask for your password and backup the home directory, placing it into Minio on the Odroid.

### Wrapping everything up in a script:

[Placeholder]