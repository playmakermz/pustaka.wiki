## cara menghapus semua data di usb ( linux )

alternatif ( cgdisk /dev/sda atau cfdisk /dev/sda )

src = <https://dottheslash.wordpress.com/2011/11/29/deleting-all-partitions-on-a-usb-drive/>

<https://command-not-found.com/mkfs.fat>

## langkah menghapus partisi
```
1. buka terminal tekan 'sudo su'
2. ketik "fdisk -l" untuk mengetahui semua partisi
3. ketik 'fdisk /dev/sdx' (ganti 'x' dengan partisi usb anda)
4. ketik 'd' untuk menghapus
5. ketik '1' untuk memilih partisi satu
6. ketik 'd' untuk menghapus patisi         --- lakukan ini terus sampai semua partisi di dalam flashdisk habis-----
```

***
## langkah membuat partisi baru
```
1. tekan 'n' untuk membuat partisi baru
2. tekan 'p' untuk membuat ini primary
3. tekan '1' untuk membuat ini partisi pertama
4. tekan enter untuk melanjutkan first cylinder
5. tekan enter untuk melanjutkan default cylinder
6. tekan 'w' untuk write
7. $ sudo umount /dev/sdx1 
```

***
## membuat ini menjadi fat32
```
$ mkfs.fat -32 dev/sdx1
# atau
$ mkfs.fat -n <volume name> /dev/sdx1
```