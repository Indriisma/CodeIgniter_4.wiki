**Membuat tampilan CRUD dengan menggunakan CodeIgniter 4**.

1. Karena kita sudah membuat tampilan login menggunakan **CodeIgniter 4** maka kita akan menggunakan projek kemarin dengan menambahkan **CRUD** di projek tersebut. Kita menambahkan file baru di dalam folder **Controller** yang diberi nama **User_login.php** , di dalam folder **Models** yang diberi nama **User_model.php** dan di dalam folder **Views** yang diberi nama **User_view.php**. Seperti tampilan dibawah ini.
![1](https://user-images.githubusercontent.com/62319020/87380714-48daa180-c5bd-11ea-9754-d9f04d52ff8a.JPG) 

2. Membuat isi dari file Models di dalam file **User_model.php** seperti kodingan tampilan dibawah ini, dimana **user** adalah nama tabel yang ada didalam database yang kita buat. 
![2a](https://user-images.githubusercontent.com/62319020/87380717-49733800-c5bd-11ea-92c0-80f42be85b07.JPG) 
![2b](https://user-images.githubusercontent.com/62319020/87380719-4aa46500-c5bd-11ea-9090-71ac15f261eb.JPG) 


3. Membuat isi file **controller** di dalam file **User_login.php**. Seperti kodingan tampilan dibawah ini. Dimana terdapat di **public function index** dibagian echo view terdapat **user_view** dimana **user_view** ini tampilan yang akan ditampilkan nanti.
![3a](https://user-images.githubusercontent.com/62319020/87380721-4b3cfb80-c5bd-11ea-8420-c0cbc54ea981.JPG) 
![3b](https://user-images.githubusercontent.com/62319020/87380723-4bd59200-c5bd-11ea-8234-788f51f0fb94.JPG) 

4. Selanjutnya membuat file view di dalam folder **views** yang diberi nama **User_view.php**. Dimana **User_view** ini akan menampilan tampilan **CRUD** yang akan muncul. Dan ketikan kodingan seperti dibawah ini.
![4a](https://user-images.githubusercontent.com/62319020/87380725-4c6e2880-c5bd-11ea-8e8e-46a3d359bdc2.JPG) 
![4b](https://user-images.githubusercontent.com/62319020/87380728-4d06bf00-c5bd-11ea-820c-2703ea77fb85.JPG) 
![4c](https://user-images.githubusercontent.com/62319020/87380731-4e37ec00-c5bd-11ea-8a7f-a579b55e8fdc.JPG) 
![4d](https://user-images.githubusercontent.com/62319020/87380732-4ed08280-c5bd-11ea-9239-e0531de8aad2.JPG) 
![4e](https://user-images.githubusercontent.com/62319020/87380733-4f691900-c5bd-11ea-8ff3-4ad9e868ad12.JPG) 
![4f](https://user-images.githubusercontent.com/62319020/87380734-509a4600-c5bd-11ea-9077-4b6eebe079c4.JPG) 
![4g](https://user-images.githubusercontent.com/62319020/87380737-5132dc80-c5bd-11ea-99b3-de77103e133c.JPG) 

5. Kemudian kita mencoba **testing** atau bisa kita klik langsung link dibawah ini.
** http://localhost/sistem-login/public/user_login/index **
![5](https://user-images.githubusercontent.com/62319020/87380739-51cb7300-c5bd-11ea-87a0-2dd50bde9dc5.JPG) 

6. Selanjutnya kita menghubungkan dengan **login**. Caranya buka **login.php** dibagian folder **views** dan ubah kodingannya seperti dibawah ini.
![6](https://user-images.githubusercontent.com/62319020/87380740-52640980-c5bd-11ea-8ef2-d664fd88e479.JPG) 

7. Kemudian kita mencoba untuk masuk kedalam **CRUD** menggunakan **login**, seperti gambar tampilan dibawah ini.
Sebelumnya kita masukin email dan password yang sudah terdaftar di databsenya lalu klik login.
![7](https://user-images.githubusercontent.com/62319020/87380742-52fca000-c5bd-11ea-983d-ba555b02855b.JPG) 

8. Kemudian akan muncul tampilan **CRUD** dan kita mencoba menambahkan dengan pilih **Add New**.
![8](https://user-images.githubusercontent.com/62319020/87380744-53953680-c5bd-11ea-816b-dd1b61bb1ef0.JPG) 

9. Lalu tampilannya seperti gambar dibawah ini dan kita mencoba masukan datanya lalu kita pilihn **save**.
![9](https://user-images.githubusercontent.com/62319020/87380746-54c66380-c5bd-11ea-9ff4-0c9709026daa.JPG) 

10. Kemudian tampilannya akan seperti dibawah ini.
![10](https://user-images.githubusercontent.com/62319020/87380747-555efa00-c5bd-11ea-8ca3-63b9011ecdbe.JPG) 

11. Dan kita melihat data yang kita buat di **CRUD** sudah masuk kedalam **database**, seperti gambar dibawah ini.
![11](https://user-images.githubusercontent.com/62319020/87380749-55f79080-c5bd-11ea-84bb-5ec4bb246566.JPG) 

12. Dan kita mencoba **edit** password yang awalnya cuman ibal menjadi ibaleee lalu pilih **update**. 
![12](https://user-images.githubusercontent.com/62319020/87380752-5728bd80-c5bd-11ea-8f33-6483ffda973e.JPG) 

13. Lalu tampilannya seperti gambar dibawah ini.
![13](https://user-images.githubusercontent.com/62319020/87380754-57c15400-c5bd-11ea-88b9-f7f6b31dcbfa.JPG) 

14. Dan untuk **hapus** kita pilih **Delete** lalu pilih **Yes**, maka data otomatis yang kita buat tadi akan terhapus.
![14](https://user-images.githubusercontent.com/62319020/87380756-5859ea80-c5bd-11ea-8aaf-1fcce1d2b899.JPG) 


15. Tampilannya seperti gambar dibawah ini.
![15](https://user-images.githubusercontent.com/62319020/87380758-58f28100-c5bd-11ea-95ab-9fa21132a4a9.JPG)

16. Selanjutnya kita pilih keluar maka tampilannya akan kemenu utama login, seperti gambar dibawah ini.
![16](https://user-images.githubusercontent.com/62319020/87380709-47a97480-c5bd-11ea-8343-ee4f3f96a860.JPG) 
