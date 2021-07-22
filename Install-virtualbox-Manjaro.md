## Install virtualbox Manjaro
<https://wiki.manjaro.org/index.php/virtualbox>
```
mhwd-kernel -li
pacman -Syu virtualbox linux510-virtualbox-host-modules
sudo vboxreload
```
linux510 sesuaikan dengan kernel yang terpasang cek *```mhwd-kernel -li```