* Instalasi web server apache 2
pada kali ini kita akan membahas tengtang instalasi web server apache yang dilakukan di virtualbox,lalu kita akan mempersiapkan bahan yang perlu disiapkan seperti berikut:

1.Aplikasi virtualbox

2.File ISO debian 9.7 DVD-1

3.Sistem operasi linux yang telah terinstall

4.Putty

5.Google chrome

Tahap penginstalan:
1.buka sistem operasi debian 9.7 kemudian kalian login dengan username dan password kalian dan masuk dengan perintah su kemudian kalian isikan password kalian.

![1](https://user-images.githubusercontent.com/78832451/110095881-f100dd00-7dcf-11eb-89e8-0b350d7533ee.png)

2.selanjutnya kalian bisa ketik perintah apt-get install apache2 untuk mengkonfirmasinya kalian ketik y

![5](https://user-images.githubusercontent.com/78832451/110095899-f4946400-7dcf-11eb-81e7-43b006da53ec.png)


3.kemudian kalian masukkan perintah apt-get install net-tools

![6](https://user-images.githubusercontent.com/78832451/110095903-f52cfa80-7dcf-11eb-8e11-30010169e587.png)

4.Lalu kalian ketikkan perintah ifconfig untuk melihat ip address pada debian ini

![7](https://user-images.githubusercontent.com/78832451/110095904-f52cfa80-7dcf-11eb-8bec-8cba6b9814d2.png)

5.Lalu jika kalian sudah ketik kembali perintah cd /var/www/jika kalian ingin pindah kedalam direktori tersebut maka kalian ketik ls-lah

![8](https://user-images.githubusercontent.com/78832451/110095908-f5c59100-7dcf-11eb-8503-519a4f58449e.png)

6.Kemudian kalian buatlah direktori baru disini saya membuatnya dengan nama mkdir-p download

![9](https://user-images.githubusercontent.com/78832451/110095909-f65e2780-7dcf-11eb-818d-a18951562191.png)

7.Selanjutnya masukin perintah chmod -R 755(nama file kalian)

![10](https://user-images.githubusercontent.com/78832451/110095910-f6f6be00-7dcf-11eb-8329-f83ae7375b12.png)

8.kemudian kalian bisa ke direktori yang kita buat tadi dengan perintah cd download dan buat file baru,disini saya akan membuat filenya dengan nama filetest.txt dengan perintah touch filetest.txt

![four](https://user-images.githubusercontent.com/78832451/110095922-fb22db80-7dcf-11eb-95c7-18eaa5944b8e.png)

9.Selanjutnya masuk file yang telah dibuat tadi dengan perintah nano filetest.txt

![five](https://user-images.githubusercontent.com/78832451/110095918-f9f1ae80-7dcf-11eb-9ec5-01e17f55fa25.png)

10.Jika kalian sudah masuk kedalam file tersebut misalnya saya menulis index file server daffa,jika sudah kalian bisa menyimpan nya didalam file tersebut

11.Selanjutnya pindah direktori dengan perintah cd /etc/apache2,kemudian cd sites-available.Jika sudah ketik perintah ls-lah untuk menampilkan file yang terdapat di direktori tersebut

![six](https://user-images.githubusercontent.com/78832451/110095935-fd853580-7dcf-11eb-9b20-8d85eb90b8a5.png)

12.Lalu kalian  copy file 000-default.conf dengan nama yang berbeda disini saya memberi namanya dengan nama download.conf ketikkan perintah cp 000-default.conf download.conf untuk meng copynya lalu jika sudah buka file yang telah dicopy dengan perintah nano download.conf

![seven](https://user-images.githubusercontent.com/78832451/110095932-fcec9f00-7dcf-11eb-8bc6-977d75e0d158.png)

13.Selanjutnya pada bagian ini tambahkan nama direktori yang telah kita buat,karena tadi saya membuat dengan nama html,jadi tambahkan saja langsung

![eight](https://user-images.githubusercontent.com/78832451/110095915-f8c08180-7dcf-11eb-8a77-5e78c1c67baf.png)

14.Selanjutnya masukan perintah a2ensite download.conf untuk mengaktifkan vhost yang telah dibuat apache  

![nine](https://user-images.githubusercontent.com/78832451/110095927-fbbb7200-7dcf-11eb-952f-c63fdb371c7d.png)

15.Ketikkan perintah cd /var/www,selanjutnya jika kalian sudah masuk kedalamfile tersebut kalian bida mengetik ls-lah

![one](https://user-images.githubusercontent.com/78832451/110095929-fcec9f00-7dcf-11eb-94ee-942168fc783f.png)

16.Lalu kalian bisa masuk ke direktori html dengan perintah cd htmldan ketikkan perintah ls-lahuntuk melihat direktori yang sudah kita pindahkan tadi

![twelve](https://user-images.githubusercontent.com/78832451/110095945-00802600-7dd0-11eb-8d0c-e2afffa78c37.png)

17.Kemudian kita bisa masukkan perintah systemctl restart apache2 untuk merestart apachenya

![ten](https://user-images.githubusercontent.com/78832451/110095940-feb66280-7dcf-11eb-9fae-cd7584685b98.png)

18.Selanjutnya kalian bisa mengakses webserver apache2 pada browser dengan menuliskan ip address,misalnya untuk mengaksesnya kalian ketik 192.168.43.50 lalu kalian bisa mengetik file.txt

![fivetheen](https://user-images.githubusercontent.com/78832451/110095920-fa8a4500-7dcf-11eb-8b0e-e9735ad464d3.png)

19.Selamat webserverapache kalian telah berhasil dibuat

![sixteen](https://user-images.githubusercontent.com/78832451/110095937-fe1dcc00-7dcf-11eb-9054-bf3881fa29f2.png)

