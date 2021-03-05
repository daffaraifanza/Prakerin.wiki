FTP adalah kepanjangan dari file transfer protocol adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer sehingga user dapat mengirimkan file ke komputer atau mengirimnya ke server,untuk saat ini FTP banyak digunakan untuk melakukan pertukaran data.

langkah-langkah konfigurasi

1.login terlebih dahulu ke debian kalian

2.Persiapkan terlebih dahulu repository kalian,jika sudah kalian bisa meng update dengan perintah apt-get update

3.install paket ProFTP dengan memasukkan perintah apt-install proftpd

![](https://github.com/daffaraifanza/Prakerin/blob/main/1.png)

4.Buatlah user baru untuk mengakses FTP dengan perintah adduser lalu kalian buat password kemudian setelah bagian password kalian enter sampai bawah kemudian ketik y

![](https://github.com/daffaraifanza/Prakerin/blob/main/2.png)

5.pindah ke direktori proftpd dengan perintah cd /etc/proftpd

![](https://github.com/daffaraifanza/Prakerin/blob/main/3.png)

6.Buat direktori baru dengan perintah mkdir (namafolder yang ingin kalian)

![](https://github.com/daffaraifanza/Prakerin/blob/main/4.png)

7.Lalu kalian ubah permissionnya dengan perintah chmod 655(namafolder tadi)

![](https://github.com/daffaraifanza/Prakerin/blob/main/5.png)

8.Buat group baru dengan perintah addgroup(namagroup kalian yang kalian buat)

![](https://github.com/daffaraifanza/Prakerin/blob/main/6.png)

9.Jika kalian sudah melakukan konfig yang tadi dan ternyata bisa sebelum cek status maka kalian coba untuk merestart terlebih dahulu

![](https://github.com/daffaraifanza/Prakerin/blob/main/7.png) 

10.Lalu jika suda kalian bisa cek status ftp kalian apakah sudah running apa belum

![](https://github.com/daffaraifanza/Prakerin/blob/main/8.png)



### PENGUJIAN

1.buka terlebih dahulu winscp kalian yang sudah kalian isntall terlebih dahulu,jika sudah kalian masukkan ip address pada bagian hostname,setelah itu kalian bisa masukkan hostname dan password yang sudah kalian buat tadi.

![](https://github.com/daffaraifanza/Prakerin/blob/main/9.png)

2.Setelah itu kalian bisa transfer file dari file manager kalian ke FTP server dengan cara mendrag filenya/atau diseret dari file manager kita

![](https://github.com/daffaraifanza/Prakerin/blob/main/10.png)

3.Lalu kalian bisa memencet ok untuk transfer filenya

![](https://github.com/daffaraifanza/Prakerin/blob/main/11.png)

4.Kemudian jika sudah kalian bisa buka ftp server pada browser dan menuliskan ftp://ipaddress lalu kalian bisa login menggunakan username dan password yang telah kita buat

![](https://github.com/daffaraifanza/Prakerin/blob/main/12.png)

5.Jika sudah kalian bisa mendownloadnya dengan cara mengklik file tersebut lalu kalian biarkan untuk mendowloadnya

![](https://github.com/daffaraifanza/Prakerin/blob/main/13.png)

6.Jika sudah selamat kalian bisa membuka file tersebut

![](https://github.com/daffaraifanza/Prakerin/blob/main/14.png)