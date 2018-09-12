These are generally things that are nice to do for a storage device. All except the Docker installation are optional.

### Disable the GUI

    sudo systemctl set-default multi-user.target

### Change the default odroid password

    passwd odroid

### Add odroid to sudo nopasswd (no password for sudo operations)

    echo "odroid ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/010_odroid-nopasswd

### Installing docker

    sudo apt-get install docker.io -y
    # Log in/out after running this to make the permissions effective
    sudo usermod -aG docker odroid