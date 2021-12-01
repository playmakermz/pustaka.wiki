Mengunakan xampp (sql) dengan vscode 


1. persyaratan install vscode dan xampp pada komputer
2. Pada web browser, pergi ke 'localhost/phpmyadmin'
3. Disarankan untuk membuat pasword untuk root akun 
  yang telah ada. (optional)
  - pada phpmyadmin, click 'User accounts' pada bagian atas. 
  - Cari baris yang berisi User 'root' '127.0.0.1' dan 'localhost'
  - edit privilage 
  - pada area atas, click 'Change password'
  - masukan password yang anda buat dua kali 
  - tekan 'Go' button 
  - ulangi proses ini , hingga 'root' '127.0.0.1' dan 'localhost'
      sudah terisi 

4. Pada step ini computer tidak bisa terhubung dengan server 
  phpmyadmin 

5. pergi ke ' C:\xampp\phpMyAdmin' atau pada linux ke '/opt/lampp/phpmyadmin'
  pada file yang bernama 'config.inc.php' ( jika tidak ada bisa ke 
  'config.default.php' ) pada folder tersebut. 
  set katakunci pada file `$cfg['Servers'][$i]['password'] = 'yourrootpassword';`
  - ubah 'yourrootpassword' menjadi passord yang sudah anda buat tadi 

6. restart xampp jika bisa(optional), dengan begini server seharusnya 
  sudah terhubung. 

7. buka vscode dan gunakan step-step menghubungkan vscode dengan 
  mysql
  
Source: 
- https://www.rose-hulman.edu/class/csse/csse290-WebProgramming/201520/SupportCode/SQL-setup.html 
- https://www.digitalocean.com/community/questions/phpmyadmin-ignores-config-inc-php 
- https://servernesia.com/524/lokasi-sekarang-linux/ 
