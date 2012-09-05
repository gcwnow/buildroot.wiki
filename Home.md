## Building the toolchain and rootfs

    git clone git@github.com:gcwnow/buildroot.git
    cd buildroot
    make gcw0_defconfig
    export BR2_JLEVEL=4
    make 

The best choice for the `BR2_JLEVEL` depends on how many CPU cores your build machine has. When using buildroot, always use this environment variable and don't do `make -j <N>`.

When the build is done, you can find the toolchain under `output/host/usr/` and the rootfs as `output/images/rootfs.squashfs`.
