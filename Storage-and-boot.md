
### Internal SD layout ###

start | size | description
----|------|----
0 | 512  | Master boot record.
512 | 7.5k  | UBIboot
8K | 512 | Master boot record (reserve copy)
8.5k | 7.5k  | UBIboot (reserve copy)
16k | 16M - 16k | Partition 1 (Kernel, FAT)
16M | the rest | Partition 2 (Data, ext4)

Partition 1 contains FAT, with the vmlinuz.bin file on it.

Partition 2 contains the root filesystem image (rootfs.bin), and is also used as a non-volatile storage.

### Boot process ###

The MBR contains the partition table and instructions to jump to the UBIboot code.

UBIboot loads vmlinuz.bin form partition 1.

The kernel is build with initrd, containing [mininit](https://github.com/gcwnow/mininit).

Mininit:
- Mounts Partiton 2 on /boot
- Checks for an updated rootfs in /boot/update_r.bin, moves it to rootfs.bin if present.
- Sets up loop0 with rootfs.bin
- Mounts rootfs on /root
- Remounts /boot to /root/boot
- chroots into /root, starts init.

This way, we end up with a read-only root and read-write /boot/.

Init:
- Mounts a tmpfs on /var, creating the cache lib lock log run spool tmp directories.
- Runs init scripts in /etc/init.d and /boot/local/etc/init.d.

Prominent init scripts:
- /etc/init.d/S10swap.sh - Set up swap, by default compressed ram swap is used.
- /etc/init.d/S15localfsinit.sh
   - Creates directories in /boot/local: bin etc home/apps lib sbin share
   - Copies passwd and group from /etc/ to /boot/local/etc if not present.
- /boot/local/etc/init.d/S00resize - Resize the data partition to span the SD card. Self-removes after the first run.

### /boot Filesystem layout ###
