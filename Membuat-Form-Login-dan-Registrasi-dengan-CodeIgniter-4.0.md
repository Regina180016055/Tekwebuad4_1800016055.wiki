Nama : Regina Fitriani
NIM : 1800016055
Kelas : B


# Bagaimana Cara Membuat Form Login dan Registrasi dengan CodeIgniter 4.0 ? Yuk Simak Langkah-Langkah Pembuatannya!!
CodeIgniter 4 adalah salah satu framework yang dapat digunakan untuk membuat aplikasi salah satunya membuat form login dan register. Selanjutnya menjelaskan mengenai langkah pembuatannya 🥇 

## Langkah Pembuatan
### * Membuat Login Form
1. Pertama download installer CodeIgniter 4 
2. kemudian lanjut ketahapan pemasangan CodeIgniter dengan cara extract file yang sudah di download
![image](https://user-images.githubusercontent.com/62317330/87119936-e4b09880-c2b1-11ea-8c77-9d1be7d5bbf0.png)

3. hasil extract file CodeIgniter 4 di copy kedalam file xampp/htdoct
![Screenshot (84)](https://user-images.githubusercontent.com/62317330/87120121-4bce4d00-c2b2-11ea-8dc4-69f08f3610da.png) 

4. untuk mengetahui apakah CodeIgniter 4 telah berjalan dengan baik dapat mengetesnya dengan cara memasukkan perintah php spark serve pada lokasi tempat file CodeIgniter yang telah di extract  
![Screenshot (86)](https://user-images.githubusercontent.com/62317330/87120216-8801ad80-c2b2-11ea-9cf7-f166a72a5254.png)

![Screenshot (87)](https://user-images.githubusercontent.com/62317330/87120223-8afc9e00-c2b2-11ea-849a-2ef76859aaba.png)

5. file yang telah dicopy dapat di rename agar memudahkan dalam pencarian kali ini namanya adalah Form Login

6. membuat database yang berisi table dengan fields id, firstname, lastname, email, password, date_created, date_upload
![Screenshot (88)](https://user-images.githubusercontent.com/62317330/87120440-fd6d7e00-c2b2-11ea-8e74-69690d2214ca.png)

7. isikan data pada database yang telah dibuat seperti berikut
![Screenshot (89)](https://user-images.githubusercontent.com/62317330/87120447-01010500-c2b3-11ea-875a-10b3be1a5314.png)

8. lalu, buka aplikasi editor untuk memulai membuat code

9. membuka file App.php yang berlokasi pada folder App/Config kemudian ubahlah url yang tertera pada public $baseURL dengan url localhost yaitu http://localhost/FormLogin/public/ dan pada line 36 hapus index.html sehingga nantinya akan kosong
![Screenshot (90)](https://user-images.githubusercontent.com/62317330/87120633-7f5da700-c2b3-11ea-9087-fc8a83100a13.png)

10. masih di folder convig, lalu pilih file database.php. ubahlah kode sehingga menjadi seperti dibawah ini
![Screenshot (91)](https://user-images.githubusercontent.com/62317330/87121325-1e36d300-c2b5-11ea-8c23-f7bd07683cb6.png)

11. kemudian pilih file dengan nama env rename file tersebut hingga menjadi (.env) dan pada line 17 ubahlah kode menjadi  CI_ENVIRONMENT = development . Seperti berikut ini :
![Screenshot (92)](https://user-images.githubusercontent.com/62317330/87121409-43c3dc80-c2b5-11ea-9c91-fd7b3f4685a4.png)

12. kali ini dalam membuat form login dan registrasi menggunakan template dari stisla, download template, lalu ekxtract, kemudian hasil extract copy ke folder template(buat terdahulu) pada folder FormLogin/public/template kemudian paste
![Screenshot (93)](https://user-images.githubusercontent.com/62317330/87121845-4b37b580-c2b6-11ea-9635-25a42170e816.png)

13.  Kemudian pilih folder app/config/Views , kemudian buatlah folder dengan nama  templates  yang dimana disini akan berisi beberapa file. Setelah itu kita buat file didalam folder tersebut  yaitu file content.php, footer.php, header.php, wrapper.php . Jadi didalam folder. Seperti contoh berikut ini :
![Screenshot (94)](https://user-images.githubusercontent.com/62317330/87121847-4bd04c00-c2b6-11ea-9e90-ad6a1f226e80.png)

14. Kemudian masih di dalam folder Views, kita membuat 2 file baru yaitu login.php dan register.php . Dimana code dalam file ini nantinya akan kita panggil menjadi tampilan awal login form dan register.
![Screenshot (95)](https://user-images.githubusercontent.com/62317330/87121850-4d017900-c2b6-11ea-8f90-e0e82714a0df.png)

15. Buka folder public/template/pages, kemudian pilih file auth-login.html, copy semua kode yang ada ke file login.php

16. seluruh kode yang ada di login.php akan terbagi menjadi 3, yaitu bagian header kodenya akan dipindah ke file header.php. bagian footer kodenya akan dipindah ke file footer.php dan bagian isi akan tetap pada login.php
- file login.php
![Screenshot (96)](https://user-images.githubusercontent.com/62317330/87122156-e597f900-c2b6-11ea-925c-3ed907dba415.png)

- file footer
![Screenshot (97)](https://user-images.githubusercontent.com/62317330/87122157-e6308f80-c2b6-11ea-8d73-903f2d4706c3.png)

-file header.php
![Screenshot (98)](https://user-images.githubusercontent.com/62317330/87122160-e892e980-c2b6-11ea-8f39-24fdabad835a.png)

17. Selanjutnya buka folder Controllers pada folder App, kemudian buat file User.php yang berfungsi sebagai controllers.
![Screenshot (99)](https://user-images.githubusercontent.com/62317330/87122402-635c0480-c2b7-11ea-9f7a-0a6667694707.png)

18. Lalu pindah ke folder Views/templates/content.php . Isi code seperti berikut ini di dalam file content.php :
![Screenshot (100)](https://user-images.githubusercontent.com/62317330/87122506-9dc5a180-c2b7-11ea-8ddf-788c2326fa3e.png)

19. Kemudian pada file  wrapper.php, tambahkanlah code seperti berikut ini :
![Screenshot (101)](https://user-images.githubusercontent.com/62317330/87122661-ef6e2c00-c2b7-11ea-9dd1-c02e60ac9afb.png)

20. Sekarang kembali lagi kedalam folder Controllers/User.php, tambahkanlah code seperti berikut ini : [fungsi code disini merupakan untuk mengatur data yang akan tampil pada saat menjalankan localhost atau link url yang telah diatur pada file App.php]
![Screenshot (102)](https://user-images.githubusercontent.com/62317330/87148638-59e79200-c2e1-11ea-8154-22eb9d7d2ed5.png)

21. Kemudian buka folder Config dan pilih file Router.php. Ubah file pada line ke 19 dan 33 ( dari Home menjadi User ) untuk penggantian Controllers dilakukan karena fungsi tampil sudah dibuat didalam file User.php .
![Screenshot (103)](https://user-images.githubusercontent.com/62317330/87149055-20fbed00-c2e2-11ea-9b4a-482cc46263fa.png)

22. Kemudian buka file header.php, buat link_url untuk menyesuaikan file yang berada di folder lain. Masukkan kode pada line 14 dan 15 ( <?= base_url('template') ?> ) maksudnya link url buat menyamakan data yang berada di folder template agar sesuai dengan css ataupun js nya.
![Screenshot (104)](https://user-images.githubusercontent.com/62317330/87149060-222d1a00-c2e2-11ea-886d-6f977feb662b.png)

23. Setelah selesai, kita mencoba mengakses http://localhost/FormLogin/public/ untuk melihat hasil dari codingan FormLogin. Seperti berikut ini tampilannya :
![Screenshot (105)](https://user-images.githubusercontent.com/62317330/87152656-b00c0380-c2e8-11ea-9602-d81fa6ce36f5.png)

### Membuat Form Registrasi
1. pilih file auth-register.html  yang berada di folder FormLogin/Public/template/pages. Kemudian salin seluruh code dan paste ke dalam file register.php yang telah dibuat sebelumnya dalam folder app/Views.
![Screenshot (106)](https://user-images.githubusercontent.com/62317330/87152971-43453900-c2e9-11ea-8d65-e705b2d09281.png)

![Screenshot (107)](https://user-images.githubusercontent.com/62317330/87153079-74be0480-c2e9-11ea-8d2e-3098ca0d77ed.png)

2. Setelah data di copy, kita akan menghapus bagian header dan footer. Karena bagian header dan footer tadi sudah dibuat pada file header.php dan footer.php
- hapus header
![Screenshot (108)](https://user-images.githubusercontent.com/62317330/87153874-c0bd7900-c2ea-11ea-9cca-0066c528d94e.png)

-hapus footer
![Screenshot (110)](https://user-images.githubusercontent.com/62317330/87153914-d3d04900-c2ea-11ea-82dc-abd96bf42275.png)

3. Buka folder Controllers kemudian tambahkan code berikut pada file User.php. Penambahan method ini berfungsi agar dapat menampilkan menu register.
![Screenshot (111)](https://user-images.githubusercontent.com/62317330/87154015-0e39e600-c2eb-11ea-91e9-17af81b793a2.png)

4. Setelah selesai kita coba mengaksenya dengan localhost/FormLogin/public/user/register .php , nanti akan muncul tampilan seperti berikut ini. (Jika tampilannya tidak sesuai bisa diatur sesuai dengan keinginan kita di folder app/config/Views/register.php)
![Screenshot (112)](https://user-images.githubusercontent.com/62317330/87154175-535e1800-c2eb-11ea-89dc-8d7e01e27b75.png)

5. Kemudian kita membuat link url untuk pindah dari login form ke menu register, jadi ketika berada di dalam form login kita cukup menekan "create account" untuk secara otomatis pindah ke halaman form registrasi.
- klik create account
![Screenshot (113)](https://user-images.githubusercontent.com/62317330/87154387-b6e84580-c2eb-11ea-8ea0-467315e5b772.png)

-langsung menuju ke halaman form registrasi
![Screenshot (112)](https://user-images.githubusercontent.com/62317330/87154489-e72fe400-c2eb-11ea-9e32-c7ef3b167ab6.png)

### Membuat Login Form Terhubung dengan Database
1. Pada template tidak terdapat (name) pada tombol button, maka memberikan (name) terlebih dahulu. Untuk code nya cukup dengan ( name=”login”) , seperti berikut ini :


2. Kemudian, membuat file koneksi.php di dalam folder Form Login.  Pada file Koneksi.php perintah mysqli_connect itu menghubungkan ke sql atau database. Kemudian (“localhost”,”root”,””,”sistem-login”) maksudnya localhost karena kita berada di dalam folder htdoc xampp, root itu user dari database, yang kosong itu merupakan katasandi database ( jika ada diisi, dan jika tidak ada bisa dikosongkan ) , dan sistem-loginitu adalah nama database yang kita buat tadi. Contohnya kurang lebih seperti berikut ini :
![Screenshot (115)](https://user-images.githubusercontent.com/62317330/87155340-5f4ad980-c2ed-11ea-96da-f07d8f72da35.png)

![Screenshot (116)](https://user-images.githubusercontent.com/62317330/87155383-7093e600-c2ed-11ea-8a88-84bfd47e6810.png)

3. Kemudian, membuat button login apabila diklik maka akan mengakses koneksi yang telah dibuat tadi, yaitu dengan code ( include"../koneksi.php";) maksudnya letak file koneksi.php berada di luar folder Views.
![Screenshot (117)](https://user-images.githubusercontent.com/62317330/87155714-0465b200-c2ee-11ea-81cb-94bf1fc9d266.png)

4. Kemudian, membuat variabel input data, dengan code ($email = $_POST['email'];$password = $_POST['password']; ) , $email dan $password merupakan variabel. Kemudian [‘email] dan [‘password’] itu merupakan data yang nantinya akan di input pada form login. Jadi pada proses ini juga dilakukan penyimpanan data yang di POST melalui kolom email dan password. 
![Screenshot (118)](https://user-images.githubusercontent.com/62317330/87155964-7938ec00-c2ee-11ea-89cb-c6e2050032df.png)

5. Lanjut ke dalam proses pengecekan data yang diinput dengan yang ada di database. Codenya {$cek_email = mysqli_query( $conn," Select * FROM user WHERE email ='$email'");} ,pada proses ini terdapat query ( select * FROM user Where email =’$email’” ) untuk mengecek apakah email yang dimasukkan sama dengan email yang berada pada database.
![Screenshot (119)](https://user-images.githubusercontent.com/62317330/87156541-68d54100-c2ef-11ea-9e4d-d8bc5127dfde.png)

6. Lalu proses menghitung row, dimana dalam proses ini jika email yang diinput sama dengan yang di database akan diberi nilai = 1, jika email yang diinputkan tidak ada maka akan diberi nilai = 0. Codenya ( $row = mysqli_num_rows($cek_email); ).
![Screenshot (120)](https://user-images.githubusercontent.com/62317330/87156673-a1751a80-c2ef-11ea-857a-c989d22a8b30.png)

7. kemudian lanjut kedalam proses logika pengecekan data didalam row. Jika data dalam row == 1 atau ditemukan maka akan lanjut ke dalam proses seleksi password, dan jika data dalam row != 1 atau data tidak ditemukan maka akan ada alert/pemberitahuan bahwa email yang diinputkan salah atau tidak terdaftar. Codenya ( if ( $row === 1 ) {} else {  echo"<script> alert('incorrect email')</script>"; } )
(![Screenshot (121)](https://user-images.githubusercontent.com/62317330/87156928-0892cf00-c2f0-11ea-964d-25330733130f.png)

8. Kemudian buat code untuk prosedur seleksi password, dengan fungsi ( $fetch_password = mysqli_fetch_assoc($cek_email); ) ,fungsi fetch ini untuk mengambil password dari database. Untuk contohnya kurang lebih seperti berikut ini :
![Screenshot (121)](https://user-images.githubusercontent.com/62317330/87156928-0892cf00-c2f0-11ea-964d-25330733130f.png)

9. Kemudian, lanjut ke perintah untuk mengecek password yang diinput itu sama atau tidak dengan password yang ada di dalam database. Dengan code ( $cek_password = $fetch_password['password']; ).
![Screenshot (122)](https://user-images.githubusercontent.com/62317330/87157750-4b08db80-c2f1-11ea-978c-87b882db2a22.png)

10. password yang diinput dengan yang ada didatabase,dengan code { if ( $cek_password <> $password ) {echo"<script>alert('incorrect password')</script>";} else {echo <script>document,location.href='tampilanlogin.php'</script>";} } disini jika $cek_password <> $password maka akan otomatis menampilkan alert/pemberitahuan bahwa Kata Sandi Salah. Sedangakan jika password benar maka akan secara otomatis berpindah ke laman tampilanlogin.php . 
![Screenshot (122)](https://user-images.githubusercontent.com/62317330/87157750-4b08db80-c2f1-11ea-978c-87b882db2a22.png)

11. Jika sudah menyelesaikan logika koneksi kedalam database. Kemudian, isikan dalam tabel user yang ada di database. Dengan query ( SELECT * FROM USER; ) ,jika query tersebut dieksekusi maka akan tampil seluruh data yang ada di tabel user.
![Screenshot (123)](https://user-images.githubusercontent.com/62317330/87159117-6674e600-c2f3-11ea-9441-55b25a776c73.png)

12. Kemudian kita akses lagi http://localhost/FormLogin/public/, setelah itu akan muncul tampilan Form Login. Jika langsung klik tombol login tanpa mengisi data email dan kata sandi. Maka akan muncul peringatan untuk wajib mengisi email dan kata sandi, seperti berikut:
![Screenshot (124)](https://user-images.githubusercontent.com/62317330/87159532-19454400-c2f4-11ea-859a-9f03471264f3.png)

13. Sekarang  mencoba mengisi data dengan kata sandi yang salah.
![Screenshot (125)](https://user-images.githubusercontent.com/62317330/87160266-4b0ada80-c2f5-11ea-8fc8-78f99306a171.png)

14. Kemudian, mencoba login dengan email yang salah.
![Screenshot (127)](https://user-images.githubusercontent.com/62317330/87160273-4e9e6180-c2f5-11ea-8433-4b61bed7e37e.png)

15. Lalu, melakukan login dengan email dan password yang benar. maka hasilnya akan diarahkan menuju halaman tampilanlogin.php (maaf tampilanlogin.php nya belum ditambahkan cssnya 👍 )
![Screenshot (128)](https://user-images.githubusercontent.com/62317330/87160276-4fcf8e80-c2f5-11ea-8b0e-269b413d3c52.png)

### Membuat Data Registrasi Tersimpan ke dalam Database yang Telah Dibuat
1. Pertama buka app/Models, kemudian bikin new file dengan nama M_user.php, dan masukkan code seperti berikut ini :
![Screenshot (129)](https://user-images.githubusercontent.com/62317330/87161204-c0c37600-c2f6-11ea-8752-57c65f497cc1.png)

2. Kemudian tambahkan code ( use CodeIgniter\Controller; use App\Models\M_user; ) pada file user.php 
![Screenshot (130)](https://user-images.githubusercontent.com/62317330/87161437-1dbf2c00-c2f7-11ea-95a5-0d3d895dc1d6.png)

3. Kemudian buat method regis pada file user.php yang berfungsi untuk menyimpan data inputan kedalam database. 
![Screenshot (131)](https://user-images.githubusercontent.com/62317330/87161426-1730b480-c2f7-11ea-81c5-d65068e39db5.png)

4. Kemudian tambahkan code ( action="= base_url('User/regis')?>") pada file registrasi.php ,tujuannya agar method regis di Controllers berfungsi pada menu register.
![Screenshot (132)](https://user-images.githubusercontent.com/62317330/87161796-96be8380-c2f7-11ea-97b8-45987dad3b13.png)

### Membuat Flash Data Pada Saat Berhasil Registrasi
1. Pertama buka file user.php difolder app/Controllers. Setelah itu tambahkan code ( session()-> setFlashdata('message','Registrasi'); )
![Screenshot (133)](https://user-images.githubusercontent.com/62317330/87162092-0b91bd80-c2f8-11ea-8d2a-5e16bd4d6143.png)

2. Kemudian panggil bagian message yang dibuat pada file User.php di file login.php. Code berikut ini akan menampilkan pemberitahuan jika registrasi berhasil. 
![Screenshot (134)](https://user-images.githubusercontent.com/62317330/87162409-7642f900-c2f8-11ea-991e-66c862df7e3c.png)

3. Lalu kita buka menu register di http://localhost/FormLogin/public/user/register. Akan muncul tampilan Form Registrasi, kemudian isi data seperti berikut ini :
![Screenshot (135)](https://user-images.githubusercontent.com/62317330/87162641-c9b54700-c2f8-11ea-9a36-0dfae5798b26.png)

4. Klik Register, kemudian akan tampil Flash Data yang mengarahkan kepada form login, yang artinya registrasi berhasil.
![Screenshot (136)](https://user-images.githubusercontent.com/62317330/87162920-2f093800-c2f9-11ea-85ea-3ecead91184a.png)

5. Secara otomatis data inputan registrasi tersimpan langsung ke dalam database sistem-login
![Screenshot (137)](https://user-images.githubusercontent.com/62317330/87162927-303a6500-c2f9-11ea-876f-eee9435ff9a2.png)

## Penutup
Alhamdulillah, puja beserta puji syukur kehadirat Allah yang telah mencurahkan segala nikmat hingga detik ini. Alhamdulillah tugas membuat login form dan form registrasi telah tuntas dengan tepat waktu. Semoga dapat memberikan manfaat serta keberkahan aamiin yaa robbal alamin... Terimakasih juga kepada dosen pengampu teknologi web lanjut, teman-teman seperjuangan, dan pihak-pihak yang telah memberikan support.

**Bersyukur adalah kunci kebahagiaan 🥇 **