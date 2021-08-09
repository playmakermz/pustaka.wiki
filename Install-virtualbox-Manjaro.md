## Install virtualbox Manjaro
<https://wiki.manjaro.org/index.php/virtualbox>
```
mhwd-kernel -li atau uname -r
pacman -Syu virtualbox linux510-virtualbox-host-modules
sudo vboxreload
```
linux510 sesuaikan dengan kernel yang terpasang cek *```mhwd-kernel -li```

## Install virtualbox Arch linux
src <https://wiki.archlinux.org/title/VirtualBox>
```
sudo pacman -S virtualbox
# akan ada 2 pilihan, untuk linux versi terbaru pilih nomor 2, untuk linux versi lain pilih nomor 1
sudo modprobe vboxdrv
```