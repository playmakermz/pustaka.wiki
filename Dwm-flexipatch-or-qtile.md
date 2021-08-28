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
sudo pacman -Syy qtile nitrogen picom lightdm lightdm-gtk-greeter firefox pcmanfm archlinux-wallpaper lxappearance arc-gtk-theme arc-icon-theme
sudo systemctl enable lightdm
reboot
```
refrensi: <https://wiki.archlinux.org/title/Xinit> ; <https://www.debugpoint.com/2021/03/failed-to-start-lightdm/> ; <https://wiki.archlinux.org/title/Qtile> [if setuptools missing](https://stackoverflow.com/questions/7446187/no-module-named-pkg-resources) <https://www.youtube.com/watch?v=Y5uc-jquV6c>