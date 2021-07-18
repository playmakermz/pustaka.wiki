### Mount Bootable media
```
pacman -S ntfs-3g # agar bisa baca ntfs file
mkdir /media
lsblk
mount /dev/sdb2
umount /dev/sdb
```
### Set Timezone
```
set timezone Asia/Jakarta
set timezone
```
#### Recommended package
```
pacman -S pcmanfm gutenprint usbview python-markdown gummi foliate hakuneko-desktop
```