#### Cek
```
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