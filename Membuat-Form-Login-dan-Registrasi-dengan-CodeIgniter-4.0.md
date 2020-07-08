Nama : Regina Fitriani
NIM : 1800016055
Kelas : B


# Bagaimana Cara Membuat Form Login dan Registrasi dengan CodeIgniter 4.0 ? Yuk Simak Langkah-Langkah Pembuatannya!!
CodeIgniter 4 adalah salah satu framework yang dapat digunakan untuk membuat aplikasi salah satunya membuat form login dan register. Selanjutnya menjelaskan mengenai langkah pembuatannya 🥇 

## Langkah Pembuatan
### * Membuat Login Form
1. Pertama download installer CodeIgniter 4 
2. kemudian lanjut ketahapan pemasangan CodeIgniter dengan cara extract file yang sudah di download
3. hasil extract file CodeIgniter 4 di copy kedalam file xampp/htdoct 
4. untuk mengetahui apakah CodeIgniter 4 telah berjalan dengan baik dapat mengetesnya dengan cara memasukkan perintah php spark serve pada lokasi tempat file CodeIgniter yang telah di extract  
5. file yang telah dicopy dapat di rename agar memudahkan dalam pencarian kali ini namanya adalah sistem-login
6. membuat database yang berisi table dengan fields id, firstname, lastname, email, password, date_created, date_upload
7. isikan data pada database yang telah dibuat seperti berikut
8. lalu, buka aplikasi editor untuk memulai membuat code
9. membuka file App.php yang berlokasi pada folder App/Config kemudian ubahlah url yang tertera pada public $baseURL dengan url localhost yaitu http://localhost/sistem-login/public/ dan pada line 36 hapus index.html sehingga nantinya akan kosong
10. masih di folder convig, lalu pilih file database.php. ubahlah kode sehingga menjadi seperti dibawah ini
11. kemudian pilih file dengan nama env rename file tersebut hingga menjadi (.env) dan pada line 17 ubahlah kode menjadi  CI_ENVIRONMENT = development . Seperti berikut ini :
12. kali ini dalam membuat form login dan registrasi menggunakan template dari stisla, download template, lalu ekxtract, kemudian hasil extract copy ke folder template(buat terdahulu) pada folder sistem-login/public/template kemudian paste
13.  Kemudian pilih folder app/config/Views , setelah di dalam folder Views buatlah folder dengan nama  templates  yang dimana disini akan berisi beberapa file. Setelah itu kita buat file didalam folder tersebut { content.php, footer.php, header.php, wrapper.php }. Jadi didalam folder { templates } terdapat 4 file php yaitu { header, content, footer, dan wrapper }. Seperti contoh berikut ini :
14. Kemudian masih di dalam folder Views, kita membuat 2 file baru yaitu login.php dan register.php . Dimana code dalam file ini nantinya akan kita panggil menjadi tampilan awal login form dan register.
15. Buka folder public/template/pages kemudian pilih { auth-login.html }, copy semua kode yang ada ke file login.php
16. seluruh kode yang ada di login.php akan terbagi menjadi 3, yaitu bagian header kodenya akan dipindah ke file header.php. bagian footer kodenya akan dipindah ke file footer.php dan bagian isi akan tetap pada login.php
17. Selanjutnya buka folder Controllers kemudian buat file { User.php } fungus file ini yaitu sebagai controllers .
18. Lalu pindah ke folder Views/templates/content.php . Isi code seperti berikut ini di dalam file content.php :
19. Kemudian pindah ke file { wrapper.php } , tambahkanlah code seperti berikut ini :
20. Sekarang kembali lagi kedalam folder Controllers/User.php, tambahkanlah code seperti berikut ini : [fungsi code disini merupakan untuk mengatur data yang akan tampil ]
21. Kemudian buka folder Config dan pilih file Router.php. Ubah file pada line ke 19 dan 33 { dari Home menjadi User } disini penggantian Controllers dilakukan karena fungsi tampil sudah dibuat didalam file User.php
22. Kemudian buka file header.php, buat link_url untuk menyesuaikan file yang berada di folder lain seperti pada line 14 dan 15 yang diblok biru. { = base_url('template') ?> } maksudnya link url buat menyamakan data yang berada di folder template agar sesuai dengan css ataupun js nya.
23. Setelah selesai, kita mencoba mengakses localhost:8080 untuk melihat hasil dari codingan login form. Seperti berikut ini tampilannya :

### Membuat Form Registrasi
1. pilih file { auth-register.html } yang berada di folder Public/pages. Kemudian salin seluruh code dan paste ke dalam file { register } dalam folder app/Views
2. Setelah data di copy, kita akan menghapus bagian header dan footer. Karena bagian header dan footer tadi sudah dibuat pada file header.php dan footer.php
3. Buka folder Controllers kemudian tambahkan code berikut pada file User.php. Penambahan method ini berfungsi agar dapat menampilkan menu register.
4. Setelah selesai kita coba mengaksenya dengan localhost/praktik/public/user/register .php , nanti akan muncul tampilan seperti berikut ini. Jika tampilannya tidak sesuai bisa diatur sesuai dengan keinginan kita di folder app/config/Views/register.php .
5. Kemudian kita membuat link url untuk pindah dari login form ke menu register { jadi ketika kita di dalam menu login kita cukup menekan buat akun untuk secara otomatis pindah ke laman register } seperti contoh gambar yang diberi tanda hijau : 
Caranya dengan menambahkan sedikit code { } pada bagian buat akun. Tujuan dari menambahkan code tersebut agar ketika kita mengklik { Buat Akun } maka akan secara otomatis berpindah ke laman register.

### Membuat Login Form Terhubung dengan Database
1. Pertama karena pada template tidak ada { name } pada tombol button, maka kita beri name terlebih dahulu. Untuk code nya cukup { name=”login” } , seperti berikut ini :
2. Kemudian kita mengecek apakah tombol button berfungsi jika kita klik tombol Login . Yaitu dengan memberi code logika { if (isset($_POST[‘login’])) { echo”Tombol berhasil”; ?> } seperti berikut ini :
3. Kemudian kita mengakses login form, dan isi email dan kata sandinya. Dikarenakan disini belum masuk pada koneksi dengan data yang berada di database. Jadi datanya bisa sembarang seperti dicontoh berikut ini :
4. Setelah itu kita membuat file koneksi terlebih dahulu. Untuk codenya { } , disini perintah mysqli_connect itu menghubung kan ke sql atau database. Kemudian (“localhost”,”root”,””,”prak”) itu maksudnya localhost karena kita berada di dalam folder htdoc xampp, root itu user dari database, yang kosong itu merupakan katasandi database { jika ada diisi, dan jika tidak ada bisa dikosongkan } , dan prak itu adalah nama database yang kita buat tadi. Contohnya kurang lebih seperti berikut ini :
5. Kemudian kita buat button login jika diklik maka akan mengakses koneksi yang telah kita bua tadi. Yaitu dengan code { include"../koneksi.php";} , ../ itu maksudnya letak file koneksi.php berada di luar folder Views. Contohnya seperti berikut ini :
6. Kemudian kita membuat variabel inputan data, dengan code {$email = $_POST['email'];$password = $_POST['password'];} , $email dan $password merupakan variabel. Kemudian [‘email] dan [‘password’] itu merupakan data yang nantinya kita input di login form. Jadi pada proses ini juga dilakukan penyimpanan data yang diPOST melalui kolom email dan password. Untuk contoh kodingannya kurang lebih seperti berikut ini :
7. Lanjut ke dalam proses pengecekan data yang diinput dengan yang ada didatabase. Codenya {$cek_email = mysqli_query( $conn," Select * FROM user WHERE email ='$email'");} ,pada proses ini terdapat query { select * FROM user Where email =’$email’” } maksudnya query ini mengecek dalam tabel user dimana email yang ada didatabase apakah sama dengan email yang diinputkan pada variabel email.
8. Lalu proses menghitung row, dimana dalam proses ini jika email yang diinput sama dengan yang didatabase akan diberi nilai = 1, jika email yang diinputkan tidak ada maka akan diberi nilai = 0. Codenya { $row = mysqli_num_rows($cek_email);} ,contohnya seperti berikut ini : 
9. kemudian lanjut kedalam proses logika pengecekan data didalam row. Jika data dalam row == 1 atau ditemukan maka akan lanjut ke dalam proses seleksi password, dan jika data dalam row != 1 atau data tidak ditemukan maka akan ada alert/pemberitahuan bahwa email yang diinputkan salah atau tidak terdaftar. Codenya { if ( $row === 1 ) {} else { //alert username salah echo"<script> alert('Email salah atau Email tidak terdaftar')</script>"; }} ,seperti contoh berikut ini :
10. Kemudian buat code untuk prosedur seleksi password, dengan fungsi { $fetch_password = mysqli_fetch_assoc($cek_email); } ,fungsi fetch ini untuk mengambil password dari database. Untuk contohnya kurang lebih seperti berikut ini :
11. Kemudian lanjut ke perintah untuk mengecek password yang diinput itu sama atau tidak dengan password yang ada didalam database. Dengan code { $cek_password = $fetch_password['password']; } ,seperti contoh berikut ini :
12. password yang diinput dengan yang ada didatabase,dengan

code { if ( $cek_password <> $password ) {echo"<script>alert('Kata Sandi Salah')</script>";}

else {echo"<script>document,location.href='maxim.php'</script>";} }

disini jika $cek_password <> $password maka akan otomatis menampilkan alert/pemberitahuan bahwa Kata Sandi Salah. Sedangakan jika katasandi benar maka akan secara otomatis berpindah ke laman Maxim.com. Contohnya seperti berikut ini :


13. Jika sudah menyelesaikan logika koneksi kedalam database. Sekarang kita lihat dahulu isi dalam tabel user yang ada di database kita. Dengan query { SELECT * FROM USER; } ,jika query tersebut dieksekusi maka akan tampil seluruh data yang ada di tabel user. Contohnya seperti berikut ini :
14. 

 
