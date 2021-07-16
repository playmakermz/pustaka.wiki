### Masuk ke internet dengan ( iwctl )
### buat password baru ( passwd )
### Buat partisi
( 50M BIOS boot ) ( 512M filesystem / boot ) ( 2G swap ) ( sisa untuk root )
cfdisk atau cgdisk /dev/sda
mount disk
```
mkfs.ext2 /dev/sda2
mkswap /dev/sda3
mkfs.ext4 /dev/sda4
## lalu
mount /dev/sda2 /mnt/boot
mount /dev/sda4 /mnt
swapon /dev/sda3
```
