### Configurasi Network 
sumber <https://ricostacruz.com/til/arch-linux-wifi-using-netctl>
```
iw dev # cari tau station anda apa dan ssid
netctl enable 'wlan0-TOKO INDOWES'
```

### Configurasi pulseaudio 
```
vim ~/.profiler # didalam profiler file akan dijalankan otomatis
pulseaudio --start
```
#### Cek
```
rfkill list
rfkill unblock wifi
systemctl start systemd-networkd
systemctl start systemd-resolved
## cek
networkctl list
```
#### Panduan lebih lanjut
buka ini <https://wiki.archlinux.org/title/systemd-networkd> untuk panduan penulisan wired dan wireless

enp0s3 ini di dapatkan di networkctl ether
```
vim /etc/systemd/network/20-wired.network
[Match]
Name=enp0s3

[Network]
DHCP=yes

systemctl restart systemd-networkd
systemctl restart systemd-resolved

systemctl enable systemd-networkd
systemctl enable systemd-resolved
```
#### Untuk Wireless 
```

vim /etc/systemd/network/25-wireless.network
[Match]
Name=wlan0

[Network]
DHCP=yes
```

# Install wifi-menu
```
sudo pacman -S dialog netctl
sudo wifi-menu -o # ini untuk membuat note wlan di netctl
# hubungkan wifinya berhasil atau tidak tidak masalah
sudo netctl enable wlan0 #'isi sesuai nama config di netctl'
lalu hubungkan wifi dengan nmcli atau kde wifi
```
jika ada masalah network address eror atau semacamnya `sudo systemctl restart dhcpcd.service ; sudo systemctl start dhcpcd` <br>
<https://unix.stackexchange.com/questions/80493/arch-linux-connect-network-is-unreachable> <br> <https://unix.stackexchange.com/questions/104996/cant-connect-to-wlan-with-netctl>

# nonaktifkan otomatis cek koneksi
``` 
/etc/NetworkManager/conf.d/20-connectivity.conf
[connectivity] 
.set.enabled=false
```
## Automatically setting up password for KDE
open system settings > you WIFI ssid > wi-fi security > input wifi password and store password for all user

Src <https://wiki.archlinux.org/title/NetworkManager#Checking_connectivity>
<https://forum.manjaro.org/t/kde-network-manager-and-limited-connectivity/34898/3>
<https://github.com/jlucidar/FabMo-Platform/tree/master/Arch_linux_config/rtl8188CUS-driver-beaglebone>
Gui wifi manager <https://bandithijo.github.io/blog/pilihan-network-manager-pada-arch-linux>