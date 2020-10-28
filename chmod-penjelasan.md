# Chmod

chmod adalah perintah untuk menganti permission dari sebuah file/directory

owner-group-others / pemilik-grup-lainnya

```
ls -l
# ini di gunakan untuk mencari tahu permission
# drwxrwxrwx
```
* d = direktori
* r = read
* w = write
* x = execute
* -R = rekursif / ini untuk mengubah folder dan file di dalamnya

dan 
```
sudo chmod -R 000 <nama-file>
# 0 yang pertama = pemilik atau kita sendiri
# 0 yang kedua = goup
# 0 yang ketiga = lainnya

```
* 1 = Execute
* 2 = Write
* 4 = Read
* 7 = everything / semua

* contoh: 1 + 2 = 3 (hasilnya d-wx)
* contoh: 2 + 4 = 6 (hasilnya drw )

***
### Mengubah kepemilikan file
```
sudo chown -R <user> code
```

***
kemungkinan yang terjadi

1. jika folder hanya memiliki "execute" permission maka akan "Permission denied"
2. permission minimal untuk mengakses folder adalah "execute dan read"
3. jika folder memiliki semua permission tanpa "execute" maka akan "permission denied"

***
<https://chmod-calculator.com/>

<https://www.hostinger.co.id/tutorial/pengertian-chmod-dan-chown-untuk-ganti-permission-di-linux/>
