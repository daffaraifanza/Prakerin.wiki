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




