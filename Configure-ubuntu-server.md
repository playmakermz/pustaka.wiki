#### configure ubuntu server

buat auto generate netplan ``` sudo netplan generate ```, masuk ke /etc/netplan, cek apakah ada file didalam folder tersebut, jika ada isi dengan seperti ini ( enp0s3 harus sesuai hardware anda 'ip link', ip sesuka anda )
dengan isinya seperti ini
```
# This is the network config written by 'subiquity'
network:
  ethernets:
    enp0s3:
      dhcp4: no
      dhcp6: no
      addresses: [192.168.100.137/24,]
      gateway4: 192.168.100.1
      nameservers:
              addresses: [8.8.8.8, 1.1.1.1]
  version: 2

```
ketik ini di terminal ``` sudo netplan apply```
Judul | link | deskripsi
--- | --- | ---
static ip | <https://ubuntu.com/server/docs/network-configuration> | atur static ip
atur ip | <https://serverspace.io/support/help/how-to-configure-static-ip-address-on-ubuntu-18-04/> | atur ip