Nama : Regina Fitriani
NIM : 1800016055
Kelas : B


# Membuat Form Login dan Registrasi dengan CodeIgniter 4.0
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
1. 

 
