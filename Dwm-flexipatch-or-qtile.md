## Dwm Flexipatch 
```
git clone https://github.com/bakkeby/dwm-flexipatch.git
# edit config.def.h atau patches.h, saran saya edit ini patches.h
sudo make install
```
## Install awesome
```
sudo pacman -S awesome xorg-server xterm ttf-dejavu
mkdir -p ~/.config/awesome
cp /etc/xdg/awesome/rc.lua ~/.config/awesome
```
#### Refensi
make uninstall <https://askubuntu.com/questions/87111/if-i-build-a-package-from-source-how-can-i-uninstall-or-remove-completely> <br>
Dwm flexipatch <https://github.com/bakkeby/dwm-flexipatch/blob/master/config.def.h> <br>
dwm example <https://gitlab.com/dwt1/dwm-distrotube/-/tree/master> <br>
dwm status <https://dwm.suckless.org/status_monitor/> <br>
awesome install <https://medium.com/@lhennessy/psychedelic-awesome-wm-on-arch-linux-6f8dc053a133> <br>

## Qtile
```
sudo pacman -Syy qtile termite nitrogen picom lightdm lightdm-gtk-greeter firefox pcmanfm archlinux-wallpaper lxappearance arc-gtk-theme arc-icon-them 
sudo systemctl enable lightdm
reboot
```
```