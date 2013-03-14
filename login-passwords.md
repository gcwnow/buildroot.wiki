
Since /etc/ is not writeable, we use /boot/local/etc/passwd to store paswords. passwd(1) from busybox and the getpw* family of functions from uClibc have been modified to use local/etc, with a fallback to /etc/ in case the file is missing.

Login services:
- getty on the serial port - rootlogin, no password asked.
- telnet, limited to usb0/eth0 - rootlogin, no password asked. (Check)
- ftp, limited to usb0/eth0 - anonymous, limited to /media. (Check)
- ssh - password/publickey, blank password not allowed.

Default root password is blank, so ssh won't accept password login until it is changed.
