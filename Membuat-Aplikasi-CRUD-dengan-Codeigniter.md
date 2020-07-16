![codeigniter](https://user-images.githubusercontent.com/62318181/87681561-fbbb2300-c7a8-11ea-99f8-e24e755dc921.png)

Pada sebelumnya kita telah membuat form login dengan menggunakan CI4 , sekarang kita akan lanjutkan membuat halaman user yang memuat CRUD(Create, Read , Update, Delete). Pada kali ini kita akan menggunakan database sebelumnya.

Adapun Langkah – langkah membuat Aplikasi CRUD sebagai berikut :

1.	Pada kali ini saya mengupdate database yang saya gunakan kemarin menjadi seperti dibawah ini :

![1](https://user-images.githubusercontent.com/62318181/87681915-6c623f80-c7a9-11ea-9d58-642e9b6c4aa8.JPG)

2.	Kemudian kita membuat fungsi untuk menampilkan data , kali ini saya membuat file model baru yang saya beri nama update_M.php dalam folder Models. Lalu kita tambahkan fungsi get_user seperti berikut ini :

![2](https://user-images.githubusercontent.com/62318181/87682042-94ea3980-c7a9-11ea-8159-ad385f8bb6e4.JPG)

3.	Setelah itu kita buat controller untuk  menampilkan view nya , dengan nama user.php, lalu tambahkan kode berikut ini :

![3](https://user-images.githubusercontent.com/62318181/87682267-d975d500-c7a9-11ea-86a3-fc65b122077e.JPG)

4.	Lalu membuat halaman user view pada folder views , pada kali ini saya beri nama user_view lalu buat kode seperti berikut :

![4a](https://user-images.githubusercontent.com/62318181/87682448-0924dd00-c7aa-11ea-8bfd-733a6b6ab5c3.JPG)

![4b](https://user-images.githubusercontent.com/62318181/87682509-19d55300-c7aa-11ea-9704-ab90b3dad712.JPG)

Dalam kode diatas terdapat tombol button tambah data , edit, delete dan juga logout, dimana pada setiap button telah diarahkan pada Controller user yang bila di klik  akan memanggil fungsi dari setiap button.

5.	Kemudian membuat halaman tambah data pada folder views, kali ini saya beri nama tambah.php kemudian masukkan kode seperti dibawah ini :

![5](https://user-images.githubusercontent.com/62318181/87682727-6456cf80-c7aa-11ea-8f7e-98c49d878ca5.JPG)

Dalam kode diatas memuat atribut yaitu action="/user/save" method="POST" artinya ketika tobol save di tekan maka akan diarahkan ke Controller user dan memanggil fungsi save.


6.	Setelah itu kita membuat halaman edit data pada folder views ,pada kali ini saya beri nama editdata.php . Lalu masukkan kode data seperti dibawah ini :

![6](https://user-images.githubusercontent.com/62318181/87682851-894b4280-c7aa-11ea-9be5-0ba6f44f9277.JPG)

7.	Kemudian membuat fungsi untuk menambah data pada model dan menghapus data pada model, lalu masukkan kode sperti dibawah ini :

![7](https://user-images.githubusercontent.com/62318181/87683094-d6c7af80-c7aa-11ea-9a6d-490b3f428cf4.JPG)

8.	Selanjutnya membuat fungsi untuk update data pada update_M, lalu tambahkan kode dibawah ini :

![8](https://user-images.githubusercontent.com/62318181/87683082-d3342880-c7aa-11ea-8037-2380a2dca486.JPG)

9.	Lalu kita buat fungsi tambah data dan delete pada Controller user, lalu tambahkan kode di bawah ini :

![9](https://user-images.githubusercontent.com/62318181/87683086-d4fdec00-c7aa-11ea-80ed-3b71eb9cd5de.JPG)

10.	Kemudian kita buat fungsi edit dan update pada Controller user, lalu tambahkan kode dibawah ini :

![10](https://user-images.githubusercontent.com/62318181/87683091-d62f1900-c7aa-11ea-955e-f894d364334b.JPG)

Berikut adalah tampilan aplikasi yang berhasil di buat :

* Tampilan Login

![11](https://user-images.githubusercontent.com/62318181/87684336-573ae000-c7ac-11ea-8a93-10a23ac9f94d.JPG)

* Tampilan Halaman user_view ketika berhasil Login

![12](https://user-images.githubusercontent.com/62318181/87684534-8f422300-c7ac-11ea-8142-6af67e41863f.JPG)

* Tampilan ketika kita coba menambahkan data , dengan cara menekan tombol tambah data

![13](https://user-images.githubusercontent.com/62318181/87684974-0f688880-c7ad-11ea-896c-2ce79474113a.JPG)

* Tampilan halaman user ketika berhasil menambahkan data

![14](https://user-images.githubusercontent.com/62318181/87685254-5f474f80-c7ad-11ea-9e29-58e223c932fe.JPG)

* Tampilan ketika kita coba edit data, dengan cara menekan tombol edit 

![15](https://user-images.githubusercontent.com/62318181/87685547-bb11d880-c7ad-11ea-9ad7-ef50a30167f4.JPG)

* Tampilan berhasil edit, perhatikan pada email gallang sadewa yang berubah ketika berhasil di edit dari halaman sebelumnya

![16](https://user-images.githubusercontent.com/62318181/87685828-06c48200-c7ae-11ea-85d4-460107f32420.JPG)

* Tampilan ketika kita mencoba menghapus data , dengan cara tekan tombol delete

![17](https://user-images.githubusercontent.com/62318181/87686260-80f50680-c7ae-11ea-8e1e-888638174e18.JPG)

* Tampilan ketika data berhasil dihapus

![12](https://user-images.githubusercontent.com/62318181/87684534-8f422300-c7ac-11ea-8142-6af67e41863f.JPG)