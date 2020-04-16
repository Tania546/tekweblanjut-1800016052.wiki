Persyaratan utama sebelum melakukan instalasi Angular adalah NodeJS.
Kemudian Instalasi Angular ini tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan Mac. Panduan teknis untuk instalasi Angular dapat disimak melalui website resmi https://angular.io
***
# **Memulai Angular**
Membuat project baru Angular dilakukan menggunakan command line (cmd), lalu Tulislah perintah sebagai berikut :
`ng new buku-alamat`

lalu perintah tersebut akan menghasilkan `output Would you like to add Angular routing? (y/N).` Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.
Selanjutnya akan muncul pertanyaan `Which stylesheet format would you like to use?.` Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS. Seperti gambar di bawah ini :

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
**app.module.ts** untuk menuliskan perintah-perintah program termasuk algoritma, buka file **app.module.ts** dan import modul material desain.
Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

![image](https://user-images.githubusercontent.com/62320821/79414585-39a38200-7fd5-11ea-90ef-90162880306e.png)

Gambar di atas adalah hasil setelah melakukan dua langkah penerapan komponen desain.Dua langkah tersebut merupakan posedur umum untuk memasukkan komponen kedalam desain aplikasi yang akan dibuat. Selebihnya Anda dapat memasukkan komponen sesuai dengan kebutuhan dengan melihat referensi di situs resmi Material Desain untuk Angular (http://material.angular.io).

***
# **Membuat Desain UI**
Desain User Interface (UI) yang akan kita buat adalah seperti pada gambar berikut :

![image](https://user-images.githubusercontent.com/62320821/79413698-d9134580-7fd2-11ea-8883-1ee6c5c835a8.png)

Alur aktivitas yang akan kita buat adalah sebagai berikut :
Pengguna menekan tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat.
1. Setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat. 
2. Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.

***
# **Membuat Toolbar**
Sekarang kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar. Untuk membuatnya ikuti langkah berikut :
Tambahkan CSS pada file `app.component.css` dengan kode berikut ini

![image](https://user-images.githubusercontent.com/62320821/79413942-9140ee00-7fd3-11ea-888c-f572f305c2bb.png)

Tambahkan modul komponen Button pada **app.module.ts** yaitu MatToolbarModule, MattButtonModule 

Lalu Tambahkan button pada `app.component.html` didalam Toolbar, seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79414394-b41fd200-7fd4-11ea-88ac-98a4689407a8.png)

***
# **Membuat Card Daftar Alamat**
Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.

Membuat desain card pada `app.component.html.` Gambar pada `matListAvatar` mengarah pada folder `src/assets`. Oleh sebab itu Anda perlu menambahkan gambar dengan nama `avatar.png` agar gambar tersebut muncul sebagai avatar pada list yang dibuat.


Menambahkan CSS pada `app.component.css.` CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

![image](https://user-images.githubusercontent.com/62320821/79415943-b97f1b80-7fd8-11ea-93c4-59bfb979e8e7.png)

Membuat list menu, yaiut daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79416187-5a6dd680-7fd9-11ea-8d22-90e6f4d28cfa.png)

Tambahkan kode pada `app.module.ts` yaitu MatMenuModule

***
# **Dialog Penambahan Alamat**
Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut :

![image](https://user-images.githubusercontent.com/62320821/79416698-77ef7000-7fda-11ea-81e7-21c7e2270429.png)

Tambahkan modul MatDialog, MatFormField, dan MatInput pada `app.module.ts`

Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut : 

 `ng generate component tambah-alamat`

![image](https://user-images.githubusercontent.com/62320821/79416885-f6e4a880-7fda-11ea-816e-a3412c8599fe.png)

Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada `app.module.ts.` Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut `EntryComponents` yang ada pada `app.module.ts.`

![image](https://user-images.githubusercontent.com/62320821/79418042-ceaa7900-7fdd-11ea-8725-fb9fed057f11.png)

Membuat desain HTML untuk menambahkan alamat baru. Pada file `tambah-alamat/tambah-alamat.component.html`
Lalu Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file `app.component.ts`

![image](https://user-images.githubusercontent.com/62320821/79418428-d3236180-7fde-11ea-9732-663c7af5698a.png)

Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.

Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah `(click)="tambahAlamat()"` pada file `app.component.html.`


![image](https://user-images.githubusercontent.com/62320821/79418652-5cd32f00-7fdf-11ea-9a25-c4cb026267eb.png)

***
# **Dialog Detail Alamat**

![image](https://user-images.githubusercontent.com/62320821/79428015-c3604900-7fef-11ea-87c0-33d27f6c3516.png)

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail.
Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.

 `ng generate component detail-alamat`

![image](https://user-images.githubusercontent.com/62320821/79417333-f993cd80-7fdb-11ea-831d-5763dd9b8dbf.png)

Tambahkan kode HTML berikut ini pada `detail-alamat.component.html` :

![image](https://user-images.githubusercontent.com/62320821/79428942-138bdb00-7ff1-11ea-87d2-e98d8bca3997.png)

Setelah itu tambahkan komponen `DetailAlamatComponent` pada `EntryComponents` dalam file `app.module.ts.` Tambahkan juga komponen `DetailAlamatComponent` pada `app.component.ts` dan buat juga fungsi untuk membuka dialog.
Kemudian panggil fungsi `detailAlamat()` melalui tombol DETAIL pada list menu.

![image](https://user-images.githubusercontent.com/62320821/79444515-75564000-8005-11ea-896e-fb988f13df69.png)

Lalu kita akan membuat dialog konfirmasi hapus data. Konfirmasi ini dilakukan untuk menghapus data dan memastikan bahwa pengguna benar-benar akan menghapus data.
 `ng generate component dialog-konfirmasi`

![image](https://user-images.githubusercontent.com/62320821/79429795-38348280-7ff2-11ea-8b03-6c327e9b38e1.png)

Kemudian tambahkan kode HTML pada file `dialog-konfirmasi/dialog-konfirmasi.html.`

![image](https://user-images.githubusercontent.com/62320821/79430347-0243ce00-7ff3-11ea-9a85-075437a7b5df.png)

Selanjutnya menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol **Ya, Hapus!**.


***
# **Membuat Dialog Edit Data**
Dialog edit data ini sama saja dengan dialog membuat data baru. Oleh karna itu, menu EDIT pada list alamat akan kita buat pada tahap selanjutnya

***
# **Komunikasi Angular dengan Server**
Angular ini sebagai salah satu framework MVC dalam membangun aplikasi web berbasis Javascript merupakan teknologi yang sangat populer dan memiliki keunggulan dalam dokumentasi yang terstruktur dan lengkap. Dokumentasinya sendiri merupakan sumber belajar utama yang dapat diakses oleh pengguna Angular, belum lagi dukungan relawan dan komunitas yang banyak sekali merilis e-book gratis tentang belajar Angular. Banyak juga website dan channel Youtube yang memberikan pelajaran gratis tentang Angular.

***
# **Membuat API menggunakan Codeigniter**
Pada tahap ini kalian akan menggunakan aplikasi xampp yang dapat membantu kalian membuat web service dengan mudah. sebelum melanjutkan ke tahap selanjutnya kalian **jangan lupa mengaktifkan xampp terlebih dulu.** seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79459585-b0fd0400-801d-11ea-8e63-5fb3e1f1f55d.png)

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.

Kemudian kalian Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder` htdocs` pada XAMPP. Ubah nama folder menjadi rest-api. Seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79433059-dc202d00-7ff6-11ea-980f-bb8da8d5bced.png)

Pastikan folder kalian `rest-api`, sebagai gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79433343-2ef9e480-7ff7-11ea-8c2d-941741545271.png)

Kemudian kita membuat `api.service.ts` dengan menjalankan perintah berikut ini melalui terminal.
`ng g service api`

![image](https://user-images.githubusercontent.com/62320821/79434108-19d18580-7ff8-11ea-939a-b2efba295c89.png)

Perintah `ng g service api` akan menciptakan dua file yaitu `api.service.spec.ts` dan `api.service.ts.` 
Tuliskan kode berikut ini pada file `api.service.ts.`

![image](https://user-images.githubusercontent.com/62320821/79434462-9ebc9f00-7ff8-11ea-86ae-5fcaeee5b9b2.png)

Selanjutnya membuat fungsi di `api.service.ts`. Seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79435178-88fba980-7ff9-11ea-8d84-a9ee8eb72e7b.png)

Service yang di panggil pada fungsi tersebut adalah fungsi `status()` yang memanggil data dari server `http://localhost/rest-api/index.php/api/status.` pada browser
Lalu jalankan Angular dan periksa Console pada browser. Klik bagian **Network** dan perhatikan gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79436114-aa10ca00-7ffa-11ea-8afc-417e6b271017.png)

***
# **Menampilkan Data Server**
Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data pada Mysql database. Buka aplikasi `Phpmyadmin` melalui browser dengan alamat `localhost/phpmyadmin.` Buatlah database baru dengan nama `buku_alamat.`

![image](https://user-images.githubusercontent.com/62320821/79436754-7bdfba00-7ffb-11ea-860d-e76a29d45004.png)

Kemudian coba buat data sample dengan mengeksekusi kode sql berikut ini:
 INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Ubaid Khoiri', '082312795667', 'Ubaid@gmail.com', 'Jl. Citra No. 66 Tamanan', 'Yogyakarta', 'DIY','55163');

![image](https://user-images.githubusercontent.com/62320821/79437513-7afb5800-7ffc-11ea-8b3f-b3b0dd8da6d7.png)

Maka hasilnya seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79437757-d3caf080-7ffc-11ea-856c-796b2957e631.png)

Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

![image](https://user-images.githubusercontent.com/62320821/79445279-9cf9d800-8006-11ea-8d64-3f63a44aa2d4.png)

Selanjutnya buka file `application/controllers/Api.php`
kode di atas itu merupakan contoh API yang siap digunakan. Kemudian buka di browser `http://localhost/rest-api/index.php/api/data`

Menampilkan Data pada Aplikasi Angular
Pertama perbarui pada file `api.service.ts` sehingga menjadi seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79439031-8c456400-7ffe-11ea-9f13-9e5b912b5249.png)

Lalu jalankan aplikasi Angular dan coba periksa apakah data alamat nya ada yang salah atau data yang sudah tersedia dengan memeriksa **Network** pada browser

![image](https://user-images.githubusercontent.com/62320821/79439614-3f15c200-7fff-11ea-91dc-49a617610306.png)

Gambar di atas adalah respon data yang dihasilkan oleh fungsi `getData(). `

Kemudian perbarui file `app.component.html` sehingga seperti pada kode berikut :

![image](https://user-images.githubusercontent.com/62320821/79440223-ef83c600-7fff-11ea-8b93-d008f6429a45.png)

Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.

![image](https://user-images.githubusercontent.com/62320821/79445585-1bef1080-8007-11ea-85b8-06dec95fd40b.png)

***
# **Menambahkan Data Baru**
![image](https://user-images.githubusercontent.com/62320821/79446104-ec8cd380-8007-11ea-9722-48cae612837d.png)

Fungsi` simpan(data)` akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class `Api.php.`

buka file `tambah-alamat.component.ts.`

![image](https://user-images.githubusercontent.com/62320821/79446736-f236e900-8008-11ea-84ac-b0de7e3d37ab.png)

MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi `simpan(data).`

Kemudian buka file `tambah-alamat.component.html` dan sesuaikan kode menjadi seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79455800-9e7fcc00-8017-11ea-98db-db2e37f3c796.png)

Kita menggunakan `[(ngModel)]` untuk mengambil data input. Ada cara lain yaitu menggunakan FormBuilde
Penyimpanan diletakkan pada tombol pada saat di klik yaitu dengan menjalankan fungsi `simpan(data).`
Kemudian tambahkan modul Form pada `app.module.ts.` yaitu import { FormsModule, ReactiveFormsModule } from '@angular/forms';

Membuat List Daftar Alamat Otomatis Diperbarui 
Buka file `app.compponent.ts` maka tambahkan dialog dengan perintah `this.dialogRef.close(true);` 
***
# **Menampilkan Data**
Buka dialog detail data pada file `app.component.html.`

![image](https://user-images.githubusercontent.com/62320821/79453696-3b406a80-8014-11ea-9545-84da0a068650.png)

Kemudian buka file `app.component.ts` dan tambahkan Atribut `data:item` pada object `dialogRef` yang akan mengirimkan data item ke komponen dialog detail data.

Lalu bukalah file pada file `detail-alamat.component.ts` dan sesuaikan kode seperti gambar berikut :

![image](https://user-images.githubusercontent.com/62320821/79454447-72634b80-8015-11ea-93d6-f8d1fe4142e3.png)

Selanjutnya buka file `detail-alamat.component.html`, seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79454788-0503ea80-8016-11ea-8937-aefdd870b63b.png)

`{{data.nama}} `akan menampilkan variabel nama yang diperoleh dari list data dan nama atribut pada objek data merupakan nama atribut yang ada pada database.

***
# **Memperbarui  Data**
Sesuaikan file `tambah-alamat.component.ts` menjadi seperti gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79456217-4eedd000-8018-11ea-89fd-bfd8c3ca89d1.png)

Variabel `data` akan diisi oleh data detail alamat jika nilai variabel itemData bernilai `null`. Lalu jangan lupa memodifikasi file `app.component.ts` untuk fungsi` buatAlamat()`agar fungsi `simpan(data)` memiliki dua fungsi.

![image](https://user-images.githubusercontent.com/62320821/79457048-ba846d00-8019-11ea-9bb2-9da4072489c7.png)

***
# **Menghapus Data**
Untuk menambahkan fungsi menghapus data, maka buka file `app.component.ts.` dan sesuaikan pada gambar di bawah ini :

![image](https://user-images.githubusercontent.com/62320821/79457444-6e85f800-801a-11ea-9a72-81b6351ac8dd.png)

Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter `id` data pada `file app.component.html`
***
# **Mendidtribusikan Aplikasi ke Website**
Pertama buka cmd lalu tuliskan perintah sebagai berikut :

`ng build --base-href ./`

![image](https://user-images.githubusercontent.com/62320821/79458622-41d2e000-801c-11ea-8449-b93c2da216e9.png)

Maka Perintah tersebut akan menciptkan `dist` pada proyek Angular

![image](https://user-images.githubusercontent.com/62320821/79458062-785c2b00-801b-11ea-801d-e1778a6b30c9.png)

Kemudian jangan lupa pindahkan isi folder tersebut pada folder `htdocs` pada `Xampp`. Pastikan nama folder pada `htdocs` adalah `buku-alamat.` Akses melalui browser dengan alamat `localhost/buku-alamat`

![image](https://user-images.githubusercontent.com/62320821/79459500-9165db80-801d-11ea-8435-aa9a2873369b.png)