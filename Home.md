## Building the toolchain and rootfs

    git clone git://github.com/gcwnow/buildroot.git
    cd buildroot
    make gcw0_defconfig
    make 

When the build is done, you can find the toolchain under `output/host/usr/` and the rootfs as `output/images/rootfs.squashfs`.

Disk space needed for build (December 2012): 400 MB in downloads (`dl/`), 5 GB in build results (`output/`).