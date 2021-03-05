Domain name server atau DNS adalah sebuah sistem yang menghubungkan URL atau uniform resource locator dengan ip address.Biasanya digunakan untuk mengakses internet,kita perlu mengetikkan IP address sebuah website,namu dengan DNS kita hanya perlu mengingat nama domain dan memasukkannya dalam address bar.

DNS adalah sistem yang meringkas kegiatan tersebut.DNS akan menerjemahkan domain tersebut ke dalam ip address yang komputer pahami.Semisal kalian jika ingin mengakses google,daripada kita harus memasukkan ip nya kedalam address bar kita hanya tinggal memasukkan alamat google.com.Tanpa DNS kita haru menggetikan ip nya secara lengkap.

Langkah-Lngkah konfigurasi:

### 1.Pertama tama kalian login terlebih dahulu,lalu kalian persiapkan terlebih dahulu repository dan kalian lakukan perintah apt-get update

### 2.Lalu kalian bisa install paket bind9 dengan perintah apt-get install bind9

![1](https://user-images.githubusercontent.com/78832451/110089810-235b0c00-7dc9-11eb-9c70-ad674f065761.png)

### 3.Kemudian ketikm perintah nano/etc/hostname edit file kalian dengan hostnameyang ingin kalian pakai di DNS lalu kalian save perubahan tersebut

![2](https://user-images.githubusercontent.com/78832451/110089813-248c3900-7dc9-11eb-825b-c96d16030f66.png)

![3](https://user-images.githubusercontent.com/78832451/110089817-2524cf80-7dc9-11eb-8681-3cbd6684f1e4.png)

### 4.masuk ke file hosts dengan perintah nano /etc/hosts kemudian edit menjadi ip address dns dan juga hostname dns

![4](https://user-images.githubusercontent.com/78832451/110089820-25bd6600-7dc9-11eb-80e3-3ef1dd109722.png)

### 5.Ketikan perintah nano /etc/network/interfaces kemudian kalian isikan interface enp0s8dengan ip address yang sesuai

![5](https://user-images.githubusercontent.com/78832451/110089821-2655fc80-7dc9-11eb-9643-0e32b85a216a.png)

### 6.Lalu kita pindah ke direktori bind dengan perintah cd/etc/bind kemudian kita ketik ls untuk melihat file yang ada

![6](https://user-images.githubusercontent.com/78832451/110089824-26ee9300-7dc9-11eb-9906-96cbfa366a0f.png)

### 7.Kemudian kalian copy file db.127 db.local tuliskan perintah cp db.127(namafile) dan cp db.local(namafile) kemudian kita bisa melihat hasilnya

![7](https://user-images.githubusercontent.com/78832451/110089827-27872980-7dc9-11eb-9920-ef32fbe01164.png)

### 8.Kalau sudah kita ketikkan nanonamed.conf.default.zones lalu kita ubah 3 oktet ip nya menjadi 3 oktet pertama dari ip dns yang kita tulis dari belakang ke depan serta ubah nama menjadi hostname DNS kita dan ubah file yang telah dicopy

![8](https://user-images.githubusercontent.com/78832451/110089830-281fc000-7dc9-11eb-98cf-253c5878bc35.png)

### 9.Kita tuliskan perintah nano db.192 lalu kalian ubah localhost menjadi hostname domain dan angka 50 merupakan oktet terakhir dari ip address DNS saya

![9](https://user-images.githubusercontent.com/78832451/110090812-4afea400-7dca-11eb-8be9-c50cff6246cb.png)

### 10.lalu kalian ketik nano db.daffa.com kemudian kalian ubah localhostnya juga menjadi nama domain dan ip nya menjadi ip address DNS

![10](https://user-images.githubusercontent.com/78832451/110090818-4cc86780-7dca-11eb-9bc8-d3bbb1ce31d6.png)

### 11.Kemudian kalian ketikkan  nano /etc/resolv.conf dan ubah nameserver menjadi ip address dan search menjadi domain

![11](https://user-images.githubusercontent.com/78832451/110090822-4d60fe00-7dca-11eb-8ec3-f896d4bdaaff.png)

### 12.Jika sudah kalian bisa restart network dengan  perintah /etc/init.d/networking restart hingga status nya ok

### 13.Jika sudah kita cek dns nya apakah telah listen dengan perintah netstat -tulpen

![14](https://user-images.githubusercontent.com/78832451/110090828-4e922b00-7dca-11eb-9ca2-52106c740a35.png)

### 14.lalu kita install paket dnsutils dengan perintah apt-get install dns-utils

![15](https://user-images.githubusercontent.com/78832451/110090830-4f2ac180-7dca-11eb-84ca-08add723c8aa.png)

### 15.kemudian kita cek apakah dns sudah berhasil atau belum dengan perintah nslookup(domain name)

![16](https://user-images.githubusercontent.com/78832451/110090832-4fc35800-7dca-11eb-987a-3107727204ee.png)

### 16.lalu jika usdah kita juga cek juga nslookup(ip address)

![16](https://user-images.githubusercontent.com/78832451/110090832-4fc35800-7dca-11eb-987a-3107727204ee.png)
