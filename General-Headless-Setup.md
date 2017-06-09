### Disable the GUI

    sudo systemctl set-default multi-user.target

### Change the default odroid password

    passwd odroid

### Add odroid to sudo nopasswd (optional, makes it feel like the Pi)

    echo "odroid ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/010_odroid-nopasswd

### Installing docker

    sudo apt-get install docker.io -y
    # Log in/out after running this to make the permissions effective
    sudo usermod -aG docker odroid