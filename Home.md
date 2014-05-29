## Required software

Buildroot will check if any required packages are missing. To install them all at once:

### Debian

    apt-get install bison flex gettext texinfo wget cpio python unzip mercurial subversion libncurses5-dev

## Building the toolchain and rootfs

    git clone git://github.com/gcwnow/buildroot.git
    cd buildroot
    make gcw0_defconfig
    make 

When the build is done, you can find the toolchain under `output/host/usr/` and the rootfs as `output/images/rootfs.squashfs`.

Disk space needed for build (December 2012): 400 MB in downloads (`dl/`), 5 GB in build results (`output/`).

It has been reported that building in a directory path containing spaces will fail, so please avoid spaces in directory names.

## Updating the rootfs on your GCW0

Rename the rootfs as "update_r.bin" and copy it to the root of the data partition of GCW0. 
The exact location to place the rootfs:

    /media/data/update_r.bin

Then reboot the GCW0.