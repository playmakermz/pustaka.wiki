#### configure ubuntu server

buat file baru di ``` sudo vim /etc/netplan/99_config.yaml```
dengan isinya seperti ini
```
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      addresses: [192.168.100.2/24]
      gateway4: 192.168.100.1
```
ketik ini di terminal ``` sudo netplan apply```
Judul | link | deskripsi
--- | --- | ---
static ip | <https://ubuntu.com/server/docs/network-configuration> | atur static ip