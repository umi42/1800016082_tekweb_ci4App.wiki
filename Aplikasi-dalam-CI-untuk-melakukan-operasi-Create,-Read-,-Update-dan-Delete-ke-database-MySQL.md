Kita akan membuat aplikasi untuk melakukan CRUD (Create, Read, Update, dan Delete) data di basisdta. Operasi Read sudah kita buat pada modul sebelumnya dengan menampilkan isi dari tabel user pada database praktikum.

berikut-berikut langkah-langkahnya :

1. Menambahkan data baru.
   Buat file view add_user_view.php di app/Views
   
   
2. Tambahkan fungsi add_new dan save pada controller User.php di app/Controllers

3.Tambahkan fungsi saveUser pada UserModel.php di app/Models

  http://localhost:8080/product/add_new

4. Update Data. Untuk update data, kita akan tambahkan link untuk memanggil form edit ke masing-masing baris data yang ditampilkan pada user_view 
   di app/Views, sehingga menjadi sebagai berikut :
   
5. Kemudian kita tambahkan fungsi edit dan update di controller User. Fungsi edit untuk menampilkan form untuk mengedit data, dan fungsi update 
   untuk mengupdate data dari form ke database.
   
6. Kita tambahkan link untuk aksi Delete di tampilan utama user_view.php, sebagai berikut 
    
7. Kemudian pada controlle User anda tambahkan fungsi delete 

8. Tambahkan fungsi deleteUser pada ModelUser untuk menghapus user berdasarkan id yang dipilih pada link
    
9. Hasil akan terlihat seperti ini : 