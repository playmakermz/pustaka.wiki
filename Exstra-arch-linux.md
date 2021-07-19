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
pacman -S pcmanfm gutenprint usbview python-markdown gummi foliate, yay -S hakuneko-desktop
```
#### Install yay
sumber <https://www.tecmint.com/install-yay-aur-helper-in-arch-linux-and-manjaro/>
```
pacman -S git
cd /opt
sudo git clone https://aur.archlinux.org/yay-git.git
sudo chown -R tecmint:tecmint ./yay-git
cd yay-git
makepkg -si
sudo yay -Syu 
yay -Syu --devel --timeupdate
```
#### Add display manager
```
pacman -S GDM # GDM adalah contoh
sudo systemctl enable gdm.service -f
```
#### Add other language firefox
sumber <https://unix.stackexchange.com/questions/356084/how-can-i-get-japanese-characters-to-show-properly-in-firefox-on-arch>
dan atur /etc/locale.gen locale-gen
```
sudo pacman -S noto-fonts-cjk noto-fonts-emoji noto-fonts
```
#### start openssh
```
sudo systemctl start sshd
systemctl status sshd
```
#### install tp-link di arch
Sumber <https://www.google.com/amp/s/blog.desdelinux.net/en/install-mini-wifi-adapter-tp-link-tl-wn725n-v2-on-arch-linux-and-ubuntu-12-04/amp/>
```
yaourt -S dkms-8188eu # untuk tl-wn725
```
#### install yay
Sumber<https://itsfoss.com/best-aur-helpers/>
```
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```