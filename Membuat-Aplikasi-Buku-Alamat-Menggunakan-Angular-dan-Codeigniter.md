Persyaratan utama sebelum melakukan instalasi Angular adalah NodeJS.
Kemudian Instalasi Angular ini tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan Mac. Panduan teknis untuk instalasi Angular dapat disimak melalui website resmi https://angular.io
***
# **Memulai Angular**
Membuat project baru Angular dilakukan menggunakan command line (cmd), lalu Tulislah perintah sebagai berikut :
`ng new buku-alamat`
lalu perintah tersebut akan menghasilkan `output Would you like to add Angular routing? (y/N).` Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.
Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS. Seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79411472-17a60180-7fcd-11ea-866b-a630eaebe0b2.png)

Jika menggunakan Windows dapat di lakukan perintah `cd buku-alamat` , Lalu setelah itu masuk ke folder Aplikasi Angular dengan tuliskan perintah `ng serve` seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79411989-85066200-7fce-11ea-8303-4d23afb5692b.png)

Setelah itu Buka browser Anda dan arahkan ke alamat `localhost:4200` , maka sudah dapat diakses melalui alamat domain
`localhost` dengan port 4200
![image](https://user-images.githubusercontent.com/62320821/79412342-6eacd600-7fcf-11ea-8075-e297e9cad002.png)

***
# **Memasang Template**
Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini :
`ng add @angular/material`

![image](https://user-images.githubusercontent.com/62320821/79412694-4d98b500-7fd0-11ea-95ae-06b4c80d3612.png)

Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:
**app.module.ts** untuk menuliskan perintah-perintah program termasuk algoritma, buka file app.module.ts dan import modul material desain.
Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

![image](https://user-images.githubusercontent.com/62320821/79413547-6d30dd00-7fd2-11ea-8f9a-0b50f601403b.png)

Gambar di atas adalah hasil setelah melakukan dua langkah penerapan komponen desain.Dua langkah tersebut merupakan posedur umum untuk memasukkan komponen kedalam desain aplikasi yang akan dibuat. Selebihnya Anda dapat memasukkan komponen sesuai dengan kebutuhan dengan melihat referensi di situs resmi Material Desain untuk Angular (http://material.angular.io).
***
# **Membuat Desain UI**
Desain User Interface (UI) yang akan kita buat adalah seperti pada gambar berikut :





