Kita akan membuat aplikasi untuk melakukan CRUD (Create, Read, Update, dan Delete) data di basisdta. Operasi Read sudah kita buat pada modul sebelumnya dengan menampilkan isi dari tabel user pada database praktikum.

berikut-berikut langkah-langkahnya :

1. Menambahkan data baru.
   Buat file view add_user_view.php di app/Views
   
   ![1](https://user-images.githubusercontent.com/62323789/87805929-55425100-c880-11ea-9631-565d9a2b914a.png)
   
2. Tambahkan fungsi add_new dan save pada controller User.php di app/Controllers

   ![2](https://user-images.githubusercontent.com/62323789/87805939-583d4180-c880-11ea-8f54-b04988087705.png)
   ![22](https://user-images.githubusercontent.com/62323789/87805980-63906d00-c880-11ea-981d-1e608726a6ec.png)

3.Tambahkan fungsi saveUser pada UserModel.php di app/Models

  ![3](https://user-images.githubusercontent.com/62323789/87805948-596e6e80-c880-11ea-8b87-86640129e65f.png)

  http://localhost:8080/product/add_new

4. Update Data. Untuk update data, kita akan tambahkan link untuk memanggil form edit ke masing-masing baris data yang ditampilkan pada user_view 
   di app/Views, sehingga menjadi sebagai berikut 
    
   ![4](https://user-images.githubusercontent.com/62323789/87805953-5a9f9b80-c880-11ea-83d7-f88d8360d9f8.png)
   ![44](https://user-images.githubusercontent.com/62323789/87805984-64c19a00-c880-11ea-95b0-6c35f149d13f.png)
   
5. Kemudian kita tambahkan fungsi edit dan update di controller User. Fungsi edit untuk menampilkan form untuk mengedit data, dan fungsi update 
   untuk mengupdate data dari form ke database.

   ![5](https://user-images.githubusercontent.com/62323789/87805958-5d01f580-c880-11ea-928c-0091e3253d22.png)
   
6. Kita tambahkan link untuk aksi Delete di tampilan utama user_view.php, sebagai berikut 

   ![6](https://user-images.githubusercontent.com/62323789/87805964-5e332280-c880-11ea-8d50-e37e55a2cb11.png)
    
7. Kemudian pada controlle User anda tambahkan fungsi delete 
   
   ![7](https://user-images.githubusercontent.com/62323789/87805965-5f644f80-c880-11ea-941d-61b72aa83877.png)

8. Tambahkan fungsi deleteUser pada ModelUser untuk menghapus user berdasarkan id yang dipilih pada link

   ![8](https://user-images.githubusercontent.com/62323789/87805971-612e1300-c880-11ea-8647-fd569cc78367.png)
    
9. Hasil akan terlihat seperti ini : 

   ![a](https://user-images.githubusercontent.com/62323789/87805991-668b5d80-c880-11ea-80a9-c73d63d3ae3a.jpg)
   ![b](https://user-images.githubusercontent.com/62323789/87805998-68edb780-c880-11ea-931c-8f2bd1eef679.jpg)
   ![c](https://user-images.githubusercontent.com/62323789/87806001-6ab77b00-c880-11ea-8b65-43e624aa0446.jpg)
   ![d](https://user-images.githubusercontent.com/62323789/87806005-6c813e80-c880-11ea-9281-fb39fa969e0d.jpg)
   ![e](https://user-images.githubusercontent.com/62323789/87806012-6ee39880-c880-11ea-8e83-c9d4c8a47d1f.jpg)
   ![f](https://user-images.githubusercontent.com/62323789/87806015-70ad5c00-c880-11ea-8617-7a11e97a78c4.jpg)
