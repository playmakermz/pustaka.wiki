## Cara mudah install arch linux

masuk kedalam arch linux dan tekan 
```
python -m archinstall guided
or
python -m archinstall 
```
#### MP3 player
``` sudo pacman -S rhythmbox```
#### Install bluetooth
src <https://www.jeremymorgan.com/tutorials/linux/how-to-bluetooth-arch-linux/> |||
``` sudo pacman -S bluez bluez-utils blueman ``` |||
``` lsmod | grep btusb ; sudo vim /etc/bluetooth/main.conf ; sudo systemctl enable bluetooth.service ```AutoEnable=true
#### hubungkan dengan tp link r8188eu
```
lsmod | grep r8188eu
yay -S 8188eu-dkms # cek dulu apakah module ini sudah ada atau belum !!
yay -S 8188eu-dkms-git # cek dulu apakah module ini sudah ada atau belum !!
sudo reboot
modprobe 8188eu # untuk load module
modprobe -r 8188eu # untuk unload
```
agar bisa dijalankan dengan baik, setiap kali login <https://wiki.archlinux.org/title/Kernel_module> dan <https://unix.stackexchange.com/questions/71064/systemd-automate-modprobe-command-at-boot-time>
```
vim /etc/modules-load.d/r8188eu.conf
r8188eu # hanya ini isinya
```
#### Disable kde wallet
<https://bbs.archlinux.org/viewtopic.php?id=202174>