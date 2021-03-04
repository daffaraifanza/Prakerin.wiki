Domain name server atau DNS adalah sebuah sistem yang menghubungkan URL atau uniform resource locator dengan ip address.Biasanya digunakan untuk mengakses internet,kita perlu mengetikkan IP address sebuah website,namu dengan DNS kita hanya perlu mengingat nama domain dan memasukkannya dalam address bar.

DNS adalah sistem yang meringkas kegiatan tersebut.DNS akan menerjemahkan domain tersebut ke dalam ip address yang komputer pahami.Semisal kalian jika ingin mengakses google,daripada kita harus memasukkan ip nya kedalam address bar kita hanya tinggal memasukkan alamat google.com.Tanpa DNS kita haru menggetikan ip nya secara lengkap.

Langkah-Lngkah konfigurasi:

### 1.Pertama tama kalian login terlebih dahulu,lalu kalian persiapkan terlebih dahulu repository dan kalian lakukan perintah apt-get update

### 2.Lalu kalian bisa install paket bind9 dengan perintah apt-get install bind9

![](https://github.com/daffaraifanza/Prakerin/blob/main/1.png)

### 3.Kemudian ketikm perintah nano/etc/hostname edit file kalian dengan hostnameyang ingin kalian pakai di DNS lalu kalian save perubahan tersebut

![](https://github.com/daffaraifanza/Prakerin/blob/main/2.png)

![](https://github.com/daffaraifanza/Prakerin/blob/main/3.png) 

### 4.masuk ke file hosts dengan perintah nano /etc/hosts kemudian edit menjadi ip address dns dan juga hostname dns

![](https://github.com/daffaraifanza/Prakerin/blob/main/4.png)

### 5.Ketikan perintah nano /etc/network/interfaces kemudian kalian isikan interface enp0s8dengan ip address yang sesuai

![](https://github.com/daffaraifanza/Prakerin/blob/main/5.png)

### 6.Lalu kita pindah ke direktori bind dengan perintah cd/etc/bind kemudian kita ketik ls untuk melihat file yang ada

![](https://github.com/daffaraifanza/Prakerin/blob/main/6.png)

### 7.Kemudian kalian copy file db.127 db.local tuliskan perintah cp db.127(namafile) dan cp db.local(namafile) kemudian kita bisa melihat hasilnya

![](https://github.com/daffaraifanza/Prakerin/blob/main/7.png)

### 8.Kalau sudah kita ketikkan nanonamed.conf.default.zones lalu kita ubah 3 oktet ip nya menjadi 3 oktet pertama dari ip dns yang kita tulis dari belakang ke depan serta ubah nama menjadi hostname DNS kita dan ubah file yang telah dicopy

![](https://github.com/daffaraifanza/Prakerin/blob/main/8.png)

### 9.Kita tuliskan perintah nano db.192 lalu kalian ubah localhost menjadi hostname domain dan angka 50 merupakan oktet terakhir dari ip address DNS saya

![](https://github.com/daffaraifanza/Prakerin/blob/main/9.png)

### 10.lalu kalian ketik nano db.daffa.com kemudian kalian ubah localhostnya juga menjadi nama domain dan ip nya menjadi ip address DNS

![](https://github.com/daffaraifanza/Prakerin/blob/main/10.png)

### 11.Kemudian kalian ketikkan  nano /etc/resolv.conf dan ubah nameserver menjadi ip address dan search menjadi domain

![](https://github.com/daffaraifanza/Prakerin/blob/main/11.png)

### 12.Jika sudah kalian bisa restart network dengan  perintah /etc/init.d/networking restart hingga status nya ok

### 13.Jika sudah kita cek dns nya apakah telah listen dengan perintah netstat -tulpen

![](https://github.com/daffaraifanza/Prakerin/blob/main/14.png)

### 14.lalu kita install paket dnsutils dengan perintah apt-get install dns-utils

![](https://github.com/daffaraifanza/Prakerin/blob/main/15.png)

### 15.kemudian kita cek apakah dns sudah berhasil atau belum dengan perintah nslookup(domain name)

![](https://github.com/daffaraifanza/Prakerin/blob/main/16.png)

### 16.lalu jika usdah kita juga cek juga nslookup(ip address)

![](https://github.com/daffaraifanza/Prakerin/blob/main/16.png)