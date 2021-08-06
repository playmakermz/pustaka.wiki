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
``` lsmod | grep btusb ; sudo vim /etc/bluetooth/main.conf ; sudo systemctl enable bluetooth.service ```