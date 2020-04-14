Langkah-langkah dalam membuat aplikasi buku alamat menggunakan angular dan codeigniter adalah sebagai berikut :
1. Memulai Angular
   - Buka cmd dengan menekan win+r. Pastikan Anda telah menginstal angular. Kemudian masukkan perintah ng new buku-alamat 
     untuk membuat project baru. Perintah tersebut akan menghasilkan output "Would you like to add Angular routing?" maka 
     pilih y. Dan untuk "Which stylesheet format would you like to use?" pilih CSS
   - Setelah itu masuk ke project yang telah dibuat dengan perintah cd buku-alamat, lalu ng serve
   - Kemudian buka http://localhost:4200/, maka tampilannya seperti berikut
2. Memasang Template
   - Untuk memasukkan Material Design kedalam project angular masukkan perintah ng add @angular/material. Lalu pilih tema 
     yang ada sesuai dengan yang diinginkan
   - Setelah itu buka text editor seperti Visual Studio Code/lainnya untuk membuka folder src=>app yang berisi app-routing-module.ts, app.component.css, app.component.html, app.component.ts, dan app.module.ts dari project buku-alamat
   - Kemudian buka file app.module.ts dan masukkan kode program seperti berikut
   - Memasukkan komponen desain pada file app.component.html
3. Membuat Toolbar
   - Tambahkan CSS pada file app.component.css
   - Tambahkan modul komponen Button pada app.module.ts
   - Tambahkan button pada app.component.html
4. Membuat Card Daftar Alamat
   - Memasukkan komponen Card, List, dan Icon kedalam file app.module.ts
   - Membuat desain card pada file app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets dengan kode program seperti yang saya blok pada gambar dibawah
   - Menambahkan CSS pada file app.component.css
   - Buka file app.module.ts dan masukkan kode program seperti berikut
   - Pada file app.component.html tambahkan kode seperti yang saya blok pada digambar dibawah
5. Dialog Penambahan Alamat
   - Tambahkan modul MatDialog, MatFormField, dan MatInput pada file app.module.ts
   - Buka cmd (pastikan sudah berada dalam project buku-alamat) dan masukkan perintah ng generate component tambah alamat untuk membuat beberapa file secara otomatis seperti berikut
   - Tambahkan kode baru pada file app.module.ts
   - Pada file tambah-alamat/tambah-alamat.component.html masukkan kode seperti berikut
   - Tambahkan kode berikut pada file app.component.ts
   - Menambahkan perintah (click)="tambahAlamat()" pada file app.component.html

 

