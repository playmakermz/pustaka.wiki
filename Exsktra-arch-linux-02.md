## Add battery icon xfce
<https://forum.xfce.org/viewtopic.php?id=6956>
click kanan, add new item, battery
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
modprobe r8188eu # untuk load module
modprobe -r r8188eu # untuk unload
```
agar bisa dijalankan dengan baik, setiap kali login <https://wiki.archlinux.org/title/Kernel_module> dan <https://unix.stackexchange.com/questions/71064/systemd-automate-modprobe-command-at-boot-time>
```
vim /etc/modules-load.d/r8188eu.conf
r8188eu # hanya ini isinya
```
#### Disable kde wallet
<https://bbs.archlinux.org/viewtopic.php?id=202174>
#### Network untuk arch
```
# untuk wifi
sudo pacman -S wpa_supplicant wireless_tools networkmanager
# mobile network
sudo pacman -S modemmanager mobile-broadband-provider-info usb_modeswitch
# butuh ui
sudo pacman -S nm-connection-editor network-manager-applet
# Hidupkan network manager
sudo systemctl enable NetworkManager.service
# Matikan dhcpd agar tidak konflik
sudo systemctl disable dhcpcd.service
# jika butuh bantuan wireless aktivkan
sudo systemctl enable wpa_supplicant.service
# jalankan networkmanager
sudo systemctl start NetworkManager.service
# optional 
sudo reboot
# cari wifi
nmcli device wifi list
# hubungkan ke jaringan
nmcli device wifi connect <SSID> password <SSID_password>
# list semua koneksi
nmcli connection show
# status device
nmcli --ask device wifi connect <ssid>
# disconect koneksi / jika ada eror seperti password ada tapi eror
nmcli device disconnect <interface>
```
sumber <https://linuxhint.com/arch_linux_network_manager/> <br> <https://www.google.com/amp/s/www.makeuseof.com/connect-to-wifi-with-nmcli/amp/> <br> <https://itectec.com/unixlinux/linux-unable-to-connect-to-any-wifi-with-networkmanager-due-to-error-secrets-were-required-but-not-provided/> <br> <https://forum.salixos.org/viewtopic.php?f=30&t=7284>

### screenshot
``` sudo pacman -S spectacle```
configure shortcut di kde

### otomatis configure kde tiling
```
git clone https://github.com/faho/kwin-tiling.git
cd kwin-tiling
plasmapkg2 --type kwinscript -i .
```
<https://www.addictivetips.com/ubuntu-linux-tips/enable-tiling-window-support-in-kde-plasma-5/>
#### Otomatis configure kde tiling ( kwin-quarter )
```
# open kwin script ( get new script )
# search quarter tiling 
mkdir -p ~/.local/share/kservices5
ln -sf ~/.local/share/kwin/scripts/quarter-tiling/metadata.desktop ~/.local/share/kservices5/kwin-script-quarter-tiling.desktop
# buka setting kwin script, dan lakukan configure sesuka anda
# ctrl + f1 untuk pindah desktop
```
sumber <https://github.com/Jazqa/kwin-quarter-tiling>
#### Ranger and file icon
```
git clone https://github.com/alexanderjeurissen/ranger_devicons ~/.config/ranger/plugins/ranger_devicons
echo "default_linemode devicons" >> $HOME/.config/ranger/rc.conf # sesuaikan dengan tempat rc.conf milik ranger
```
src <https://github.com/alexanderjeurissen/ranger_devicons>
Ranger cheat sheet<https://gist.github.com/heroheman/aba73e47443340c35526755ef79647eb>
#### Ranger Image view
```
sudo pacman -S uberzug
vim ~/.config/ranger/rc.conf
# isi di dalam 
set preview_images true
set preview_images_method ueberzug
```
src: <https://github.com/ranger/ranger/wiki/Image-Previews> <https://askubuntu.com/questions/1222930/image-preview-doesnt-work-in-ranger>

# arch unable lock database
`sudo rm /var/lib/pacman/db.lck`
Src <https://www.google.com/search?q=arch+unable+to+lock+database&oq=arch+unab&aqs=chrome.1.69i57j0i273j0i512l2j69i60.3578j1j7&client=ms-android-samsung-gj-rev1&sourceid=chrome-mobile&ie=UTF-8>
<https://archived.forum.manjaro.org/t/how-to-solve-the-unable-to-lock-database-or-failed-to-synchronize-any-databases-errors/3939>