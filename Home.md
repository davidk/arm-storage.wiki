# Turning an Odroid XU4 into a quiet storage box

### How to use this guide

Follow the sidebar (not the pages dropdown) in order till "Lets Encrypt via Lego"; the
services afterwards are entirely independent, but use the SSL certificate provided by Lets
Encrypt if possible.

Where possible, Docker containers are used to keep the base system somewhat tidy.

### The Odroid

The Odroid XU4/Q is a relatively speedy single-board computer with good amounts of I/O (USB 3.0, Gigabit Ethernet). This is perfect for a quiet, low power storage machine in a corner somewhere.

### Acquiring an Odroid XU4

XU4 w/fan (USA): https://ameridroid.com/products/odroid-xu4

Fanless XU4Q version (USA): https://ameridroid.com/products/odroid-xu4q

Power Supply: The 5V PSU required for the XU4/Q is a 5V / 4A wall plug, so it may also need to be purchased at the same time. 

Storage: And be sure to get a microSD card as well (the faster emmc is nice, but not necessary for this project).

### Hard Drives

This storage system uses four USB attached drives (through a powered hub) to run Minio, in an [erasure-coded setup](https://docs.minio.io/docs/distributed-minio-quickstart-guide). You don't need to do this, but be sure to change things in the documentation as you go, if you decide to use more or less drives than specified.

The drives in my setup are a mixture of 1 SSD (to run Prometheus) along with three other various kinds of consumer grade USB storage bits.

### Odroid case

If you have a 3D printer, there are cases for the Odroid. For 3D printing a case to hold the Odroid XU4(Q), try these designs:

A case for the Odroid XU4 by CBiker on Thingiverse: [https://www.thingiverse.com/thing:1249589](https://www.thingiverse.com/thing:1249589)

For an Odroid XU4Q (with the large, fanless blue heatsink), try this modified cover: [https://www.thingiverse.com/thing:2321721](https://www.thingiverse.com/thing:2321721) [N.B. This is a modification of the original author's that i've done for the fanless version]

### Installing the base distribution

This project expects Ubuntu as the base image. It can be downloaded from the Odroid mirrors: https://wiki.odroid.com/odroid-xu4/os_images/linux/start

Once its downloaded, [Etcher.io](https://etcher.io/) is a great option for imaging safely to the microSD card.