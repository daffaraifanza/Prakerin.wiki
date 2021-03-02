* Instalasi web server apache 2
pada kali ini kita akan membahas tengtang instalasi web server apache yang dilakukan di virtualbox,lalu kita akan mempersiapkan bahan yang perlu disiapkan seperti berikut:

1.Aplikasi virtualbox

2.File ISO debian 9.7 DVD-1

3.Sistem operasi linux yang telah terinstall

4.Putty

5.Google chrome

Tahap penginstalan:
1.buka sistem operasi debian 9.7 kemudian kalian login dengan username dan password kalian dan masuk dengan perintah su kemudian kalian isikan password kalian.

![](https://github.com/daffaraifanza/Prakerin/blob/main/1.png)

2.selanjutnya kalian bisa ketik perintah apt-get install apache2 untuk mengkonfirmasinya kalian ketik y

![](https://github.com/daffaraifanza/Prakerin/blob/main/5.png)

3.kemudian kalian masukkan perintah apt-get install net-tools

![](https://github.com/daffaraifanza/Prakerin/blob/main/6.png)

4.Lalu kalian ketikkan perintah ifconfig untuk melihat ip address pada debian ini

![](https://github.com/daffaraifanza/Prakerin/blob/main/7.png)

5.Lalu jika kalian sudah ketik kembali perintah cd /var/www/jika kalian ingin pindah kedalam direktori tersebut maka kalian ketik ls-lah

![](https://github.com/daffaraifanza/Prakerin/blob/main/one.png)

6.Kemudian kalian buatlah direktori baru disini saya membuatnya dengan nama mkdir-p download

![](https://github.com/daffaraifanza/Prakerin/blob/main/9.png)

7.Selanjutnya masukin perintah chmod -R 755(nama file kalian)

![](https://github.com/daffaraifanza/Prakerin/blob/main/10.png)

8.kemudian kalian bisa ke direktori yang kita buat tadi dengan perintah cd download dan buat file baru,disini saya akan membuat filenya dengan nama filetest.txt dengan perintah touch filetest.txt

![](https://github.com/daffaraifanza/Prakerin/blob/main/four.png)

9.Selanjutnya masuk file yang telah dibuat tadi dengan perintah nano filetest.txt

10.Jika kalian sudah masuk kedalam file tersebut misalnya saya menulis index file server daffa,jika sudah kalian bisa menyimpan nya didalam file tersebut

![](https://github.com/daffaraifanza/Prakerin/blob/main/five.png)

11.Selanjutnya pindah direktori dengan perintah cd /etc/apache2,kemudian cd sites-available.Jika sudah ketik perintah ls-lah untuk menampilkan file yang terdapat di direktori tersebut

![](https://github.com/daffaraifanza/Prakerin/blob/main/six.png)

12.Lalu kalian  copy file 000-default.conf dengan nama yang berbeda disini saya memberi namanya dengan nama download.conf ketikkan perintah cp 000-default.conf download.conf untuk meng copynya lalu jika sudah buka file yang telah dicopy dengan perintah nano download.conf

![](https://github.com/daffaraifanza/Prakerin/blob/main/seven.png)

13.Selanjutnya pada bagian ini tambahkan nama direktori yang telah kita buat,karena tadi saya membuat dengan nama html,jadi tambahkan saja langsung

![](https://github.com/daffaraifanza/Prakerin/blob/main/eight.png)

14.Selanjutnya masukan perintah a2ensite download.conf untuk mengaktifkan vhost yang telah dibuat apache  

![](https://github.com/daffaraifanza/Prakerin/blob/main/nine.png) 

15.Ketikkan perintah cd /var/www,selanjutnya jika kalian sudah masuk kedalamfile tersebut kalian bida mengetik ls-lah

![](https://github.com/daffaraifanza/Prakerin/blob/main/one.png)

16.Lalu kalian bisa masuk ke direktori html dengan perintah cd htmldan ketikkan perintah ls-lahuntuk melihat direktori yang sudah kita pindahkan tadi

![](https://github.com/daffaraifanza/Prakerin/blob/main/twelfe.png)

17.Kemudian kita bisa masukkan perintah systemctl restart apache2 untuk merestart apachenya

![](https://github.com/daffaraifanza/Prakerin/blob/main/ten.png)

18.Selanjutnya kalian bisa mengakses webserver apache2 pada browser dengan menuliskan ip address,misalnya untuk mengaksesnya kalian ketik 192.168.43.50 lalu kalian bisa mengetik file.txt

![](https://github.com/daffaraifanza/Prakerin/blob/main/fivetheen.png)

19.Selamat webserverapache kalian telah berhasil dibuat

![](https://github.com/daffaraifanza/Prakerin/blob/main/sixteen.png)