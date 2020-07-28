# Membuat Project Baru 

Langkah pertama yang dapat dilakukan yaitu membuat projek baru menggunakan terminal / CMD dengan menuliskan perintah **ng new (nama project)** 

![1](https://user-images.githubusercontent.com/62318507/88478604-011c2880-cf74-11ea-9c3f-542ef074ea9f.PNG)

Gambar 1

Jika sudah berhasil maka tampilannya akan seperi Gambar 2 dibawah ini.

![2](https://user-images.githubusercontent.com/62318507/88478605-02e5ec00-cf74-11ea-9db5-849f8a1697ca.PNG)

Gambar 2

Agar kita bisa Merunning project tersebut kita perlu menuliskan perintah **ng serve** pastikan kita sudah ada pada project kita sebelum menuliskan perintah tersebut.

![3](https://user-images.githubusercontent.com/62318507/88478614-109b7180-cf74-11ea-9c9c-ca3cb9a5e61a.PNG)
Gambar 3

Langkah selanjutnya yaitu menginstal Angular Material dengan menuliskan perintah **ng add @angular/material** ketika sudah menuliskan perintah tersebut kita akan di berika 4 pilihan tema kita hanya perlu memilih salah satu dari tema tersebut.

![4](https://user-images.githubusercontent.com/62318507/88478625-1c873380-cf74-11ea-97ff-ce4f8a2633b5.PNG)
Gambar 4

# Membuat Component Untuk Login Form 

Langkah selanjutnya yaitu membuat Component baru untuk Login Form yaitu dengan menuliskan perintah **ng generate componet (Nama Component)** setelah succes maka akan terbuat folder baru di **/src/App** Folder baru yang sudah terbuat tersebut berisikan 4 file yaitu html,css,ts,dan spec.ts

![6](https://user-images.githubusercontent.com/62318507/88478627-1ee98d80-cf74-11ea-863d-5fdecb00d8ff.PNG)
Gambar 5

Selanjutnya Impor beberapa Material Module pad file **app.module.ts** kemudian importkan juga Component yang sudah kita buat ke dalam app.module.ts

![7](https://user-images.githubusercontent.com/62318507/88478629-227d1480-cf74-11ea-8c46-1f353b75b248.PNG)

Gambar 6

Kemudian Buat Tampilan untuk Halaman Login sesuai dengan keinginan kita.Jika terjadi beberapa error mungkin karena ada beberapa Material Modul yang belum terinmpor di app.module.ts 

![8](https://user-images.githubusercontent.com/62318507/88478633-2dd04000-cf74-11ea-8977-df4a6bfd4fd0.PNG)

Gambar 7

Kemudian agar tampilan sesuai dengan yang kita inginkan seperti penempatan, margin, background dll tambahkan codenya pada file login.component.css 

![9](https://user-images.githubusercontent.com/62318507/88478641-39236b80-cf74-11ea-8dc1-f5e0f8fa0ac8.PNG)

Gambar 8

Selanjutnya agar component Login dapat diakses buat Routing pada **app-routing.module.ts** dengan membuat path. Jangann lupa berikan tambahkan tag **<router-outlet>** pada file **app.component.html**. Jika berhasil ketika kita menuliskan **https://localhost:4200/login** maka tampilannya akan seperti gambar 10

![10](https://user-images.githubusercontent.com/62318507/88478642-3a549880-cf74-11ea-9bca-0723145d7654.PNG)

Gambar 9

![11](https://user-images.githubusercontent.com/62318507/88478644-3b85c580-cf74-11ea-8196-34f26a11d6dc.PNG)
Gambar 10

# Membuat Component untuk Halaman Utama 

Langkah selanjutnya yaitu membuat component untuk halaman utama dengan menuliskan perintah **ng generate component (Nama Component)** Jika sudah berhasil maka dengan otomatis akan terbuat folder baru yang berisi 4 fle pada **/src/App**.

![12](https://user-images.githubusercontent.com/62318507/88478645-3cb6f280-cf74-11ea-91be-972fe193219f.PNG)

Gambar 11

Langkah selanjutnya sama seperi saat membuat component login kita perlu meroutingnya pada **app-touting.module.ts** dengan membuat path baru.

![13](https://user-images.githubusercontent.com/62318507/88478646-3e80b600-cf74-11ea-8961-8b6b1a6f5ca4.PNG)

Gambar 12

Setelah itu buat tampilannya sesuai dengan keinginan kita kemudian jika sudah running dengan menuliskan perintah **https://localhost:4200/user-view** Maka tampilanya akan seperti Gambar berikut 

![14](https://user-images.githubusercontent.com/62318507/88478664-59ebc100-cf74-11ea-88ab-c857e8f53034.PNG)

Gambar 13

# Membuat Component Baru untuk Menambahkan Data Baru

Langkah selanjutnya yaitu membuat Component baru untuk dialog Menambahkan Data baru yaitu dengan menulsikan perntah **ng generate component (Nama Componnet)**

![15](https://user-images.githubusercontent.com/62318507/88478654-50faef80-cf74-11ea-9935-b885dd6f54bc.PNG)

Gambar 14

Setelah itu Importkan pada file **App.module.ts**

![16](https://user-images.githubusercontent.com/62318507/88478597-f1044900-cf73-11ea-9f25-35bb41dfebce.PNG)

Gambar 15

Selanjutnya tambahkan function buatData untuk membuka dialog Tambah Data baru pad file **app.component.ts**

![17](https://user-images.githubusercontent.com/62318507/88663784-51c38b00-d106-11ea-8a1c-679feb1cb200.PNG)

Gambar 16

# Membuat Component Baru untuk Detail Data 

Langkah selanjutnya yaitu membuat component baru untuk Dialog Detail Data dengan menuliskan perintah **ng g c (Nama Component)** kemudian maka secara otomatis akan terbuat folder baru yang berisikan 4 file yaitu html, css, ts, dan spect.ts.

![18](https://user-images.githubusercontent.com/62318507/88663790-5425e500-d106-11ea-9db8-4875c104d581.PNG)

Gambar 17

Setelah itu kita membuat tampilan untuk dialog Detail Data pada file **detaidata.component.html** bisa disesuaikan dengan kebutuhan.

![19](https://user-images.githubusercontent.com/62318507/88663794-55571200-d106-11ea-895f-b95456d936f1.PNG)

Gambar 18

Kemudian Importkan Detai data ke dalam **app.module.ts**

![20](https://user-images.githubusercontent.com/62318507/88663797-56883f00-d106-11ea-82a6-27ffc5e491eb.PNG)

Gambar 19

Setelah itu membuat function detailData() pad file **app.component.ts** untuk membuka dialog Detail data ketika kita mengklik detai data.

![21](https://user-images.githubusercontent.com/62318507/88663803-58520280-d106-11ea-9ce4-d173072a7a4a.PNG)

Gambar 20

kemudian pada button detail data panggil function yang sebelumnya sudah kita buat.

![22](https://user-images.githubusercontent.com/62318507/88663804-59832f80-d106-11ea-8906-4daa93aa4b00.PNG)

Gambar 21

# Membuat Component Baru utuk Dialog Hapus Data 

Selanjutnye yaitu emmbuat Component Baru untuk Dialog Hapus Data dengan menuliskan perintah **ng g c component (nama component)** dengan otomatis akan terbuat folder baru untuk dialog hapus.

![23](https://user-images.githubusercontent.com/62318507/88663809-5a1bc600-d106-11ea-9248-0e3bf3e67239.PNG)

Gambar 22

Setelah itu kita membuat function **konfirmasiHapus()** untuk memanggil / membuka dialog Hapus data pada file **app.component.ts**

![24](https://user-images.githubusercontent.com/62318507/88663812-5b4cf300-d106-11ea-92e0-b14c270fb3f4.PNG)

Gambar 23

Setelah itu kita tinggal membuat tampilan untuk dialog Hapusnya.

![25](https://user-images.githubusercontent.com/62318507/88663831-61db6a80-d106-11ea-8807-a7f65b7cd338.PNG)

Gambar 24

Setelah itu buat function Konfirmasi untuk memberikan nilai true jika kita memilih **Ya Hapus** 

![26](https://user-images.githubusercontent.com/62318507/88663776-4f613100-d106-11ea-879c-54d137bc46a3.PNG)

Gambar 25

# Membuat Rest Api Code Igniter 4

Langkah pertma yang dapat dilakukan yaitu mendownload CodeIgniter 4 kemudian mengekstraknya dan mengubah nama foldernya sesuai dengan kebutuhan kiat. Setelah itu pindahkan folder tersebut kedalam folder **/xampp/htdocs**. Setelah itu buak file env yang ada pad folder tersebut kemudian hapus tag **#** kemudian isiskan nama database username password sesuai dengan database kita. kemudian rename file env tersebut menjadi **.env**. 

![1](https://user-images.githubusercontent.com/62318507/88663885-73bd0d80-d106-11ea-8633-ee83f31f86a8.PNG)

Gambar 26

![2](https://user-images.githubusercontent.com/62318507/88663888-74ee3a80-d106-11ea-90e8-7d895ca63156.PNG)

Gambar 27 

Setelah itu buka file **/app/Config/Database.php** kemudian konfigurasikan dengan database yang akan digunakan

![3](https://user-images.githubusercontent.com/62318507/88663894-76b7fe00-d106-11ea-9e89-622115049e66.PNG)

Gambar 28

Setelah itu buat database dan tabel baru karena akan membuat Aplikasi Data Mahasiswa maka tabel yang buat berisikan informasi dari masing masing mahasiswa tersebut.

![4](https://user-images.githubusercontent.com/62318507/88663895-77e92b00-d106-11ea-9f60-f2c7bda3adfd.PNG)

Gambar 29

Selanjutnya saya juga membuat tabel dengan nama userr tabel user ini berfungsi untuk Login Form yang akan kita buat nantinya.

![5](https://user-images.githubusercontent.com/62318507/88663900-791a5800-d106-11ea-82d9-b0859cdb2029.PNG)

Gambar 30

Setelah itu buat Models baru dengan nama dataModel.php 

![6](https://user-images.githubusercontent.com/62318507/88663905-7a4b8500-d106-11ea-851e-56854e4279f5.PNG)

Gambar 31

kemudian buat function getData, insertData, Update data dan deletData

![7](https://user-images.githubusercontent.com/62318507/88663913-7d467580-d106-11ea-9091-3f19ece271f2.PNG)

Gambar 32

![8](https://user-images.githubusercontent.com/62318507/88663925-7fa8cf80-d106-11ea-9d63-65d30ccf0d4e.PNG)

Gambar 33

![9](https://user-images.githubusercontent.com/62318507/88663927-81729300-d106-11ea-8619-9134e709eb2c.PNG)

Gambar 34

![10](https://user-images.githubusercontent.com/62318507/88664189-e4fcc080-d106-11ea-9ce8-faaac0a943c0.PNG)

Gambar 35

Selanjutnya buat Controller baru dengan nama datamhs

![11](https://user-images.githubusercontent.com/62318507/88663989-93eccc80-d106-11ea-866d-259af467cea8.PNG)

Gambar 36 

Kemudian deklarasikan database yang sudah kita buat di model kemudian buat function index

![12](https://user-images.githubusercontent.com/62318507/88663996-964f2680-d106-11ea-9ecf-f02ba4b33b8d.PNG)

Gambar 37

Kemudian pada file router.php tambahkan resource dari controller yang sudah kita buat.

![13](https://user-images.githubusercontent.com/62318507/88664009-99e2ad80-d106-11ea-8870-b1bc5f121a41.PNG)

Gambar 38

Kemudian buat validation untuk database kita 

![14](https://user-images.githubusercontent.com/62318507/88664184-e29a6680-d106-11ea-8e1d-aaee767e7f17.PNG)

Gambar 39 

Setelah itu buat functio Create data, get data update data dan delete data pada file controller yang sudah kita buat.

![15](https://user-images.githubusercontent.com/62318507/88664100-be3e8a00-d106-11ea-998f-55317864b68c.PNG)

Gambar 40 

![16](https://user-images.githubusercontent.com/62318507/88664117-c1d21100-d106-11ea-80b6-316b9ca5805b.PNG)

Gambar 41

![17](https://user-images.githubusercontent.com/62318507/88664138-c72f5b80-d106-11ea-8b2b-5ae4c06e13f8.PNG)

Gambar 42

![18](https://user-images.githubusercontent.com/62318507/88663878-715ab380-d106-11ea-8b98-7d258bc3a91b.PNG)

Gambar 43