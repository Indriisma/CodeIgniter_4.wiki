Tugas tekweb lanjut, kita membuat from login atau sistem login dan validasinya dengan menggunakan CodeIgniter 4 dan bootstrap. Sebelum lanjut proses pembuatannya, kita harus mendownload CodeIgniternya terlebih dahulu melalui situs resminya www.codeigniter.com dan mendownload bootstrapnya melalui situs www.getstisla.com yang mana fungsi dari bootstap ini untuk membuat tampilan lebih bagus. Berikut tahap-tahapnya :

1. Download CodeIgniter di situs resminya **www.codeigniter.com**
![1](https://user-images.githubusercontent.com/62319020/86528917-d25fe480-bed6-11ea-910a-0ae5eb36e48c.png) 

2. Download bootstrap di situs **www.getstisla.com** 
![2](https://user-images.githubusercontent.com/62319020/86528918-d4c23e80-bed6-11ea-9fdb-55f8943b3053.png)

3. Setelah berhasil didownload pindahkan file codeigniter ke dalam file htdoc dan diberi nama **sistem-login**.
![3](https://user-images.githubusercontent.com/62319020/86528919-d55ad500-bed6-11ea-90ee-de38c7ae0a44.png)

4. Jika sudah kita buka kode editor disini saya menggunakan visual studio code, selanjutnya kita pilih **file->open file->nama foldernya(sistem-login)->open**
![4](https://user-images.githubusercontent.com/62319020/86529790-d8a58f00-bedd-11ea-9e7d-d9eeda71094f.JPG)

5. Tampilannya seperti dibawah ini
![5](https://user-images.githubusercontent.com/62319020/86529791-d93e2580-bedd-11ea-8d1a-0758a7e1359f.JPG)

6. Kemudian kita membuat database baru  dan diberi nama **sistem_login_db** dan kita buat isinya dengan **firstname, lastname, email, password, date_create, dan date_update** dan save. Seperti gambar dibawah ini.
![6](https://user-images.githubusercontent.com/62319020/86528923-d7bd2f00-bed6-11ea-918e-7562e40042d7.png) 

7. Dan kita konfigurasi dibagian **app.php** yang berada di folder **app > Config > App.php** dan isi **public $baseURL = 'http://localhost/sistem-login/public/';** dan **public $indexPage = '';** sesuai gambar tampilan dibawah ini.
![7](https://user-images.githubusercontent.com/62319020/86529792-d9d6bc00-bedd-11ea-969a-ec170e904959.JPG)

8. Dan dibagian **database.php** dibagian database nya isi nama database yang dibuat.
![8](https://user-images.githubusercontent.com/62319020/86528927-da1f8900-bed6-11ea-9678-d3888bb4a678.png) 
 
9. Selanjutnya file **env** diberi titik didepannya seperti **.env** dan dibagian **CI_ENVIRONMENT = production** diubah menjadi **CI_ENVIRONMENT = development**
![9](https://user-images.githubusercontent.com/62319020/86529794-db07e900-bedd-11ea-9f59-153f571dda5b.JPG)

10. Dan  buka folder template yang didownload tadi pindahkan ke dalam folder **sistem-login->public->template**
![10](https://user-images.githubusercontent.com/62319020/86528930-dbe94c80-bed6-11ea-87a1-b9acf17c0d7b.png) 

11. Dan dalam folder view kita buat folder baru dan diberi nama template dan didalam folder template dibuat  folder baru lagi diberi nama **content.php, footer.php, dan header,php**. 
![11](https://user-images.githubusercontent.com/62319020/86528931-dc81e300-bed6-11ea-999e-d9c546c0869c.png) 

12. Dan buat juga di folder view folder baru diberi nama **login.php** dan **register.php**
![12](https://user-images.githubusercontent.com/62319020/86528932-dd1a7980-bed6-11ea-9210-43ccd4358ed9.png) 

13. Selanjutnya kita buka folder **public->template->pages->auth-login.html** dan di copy semua lalu paste di **login.php**. 
 ![13](https://user-images.githubusercontent.com/62319020/86528933-ddb31000-bed6-11ea-8390-b56544404546.png) 

14. Kodingan login yang dipindahkan di **login.php** dipecah menjadi 3 bagian di letakkan di **header.php ,footer.php dan login.php**.

15. Pindahkan header dibagian **header.php** dan save
![15](https://user-images.githubusercontent.com/62319020/86528936-dee43d00-bed6-11ea-81c9-49431e6b6c43.png) 

16. Dan pindahkan footer dibagian **footer.php** dan save
![16](https://user-images.githubusercontent.com/62319020/86528937-df7cd380-bed6-11ea-84b9-f1d8618d0d0e.png) 

17. Sisanya tetap di **login.php** dan save
![17](https://user-images.githubusercontent.com/62319020/86528938-e0156a00-bed6-11ea-937c-9028ad38f637.png) 

18. Selanjutnya buat file di **controllers** dan diberi nama **User.php**
![18](https://user-images.githubusercontent.com/62319020/86529797-dba07f80-bedd-11ea-88c7-ef1ae6f332bf.JPG)

19. Jika sudah kita masuk ke **views->templates->content.php** untuk membuat tampilan panggilan atau dipanggil melalui controller user dan isi seperti gambar dibawah ini. 
![19](https://user-images.githubusercontent.com/62319020/86528940-e1469700-bed6-11ea-895c-2fe7023b2370.png) 

20. Kemudian buka file **wrapper.php** dan isinya seperti gambar dibawah ini dan fungsinya untuk pemanggilan.
![20](https://user-images.githubusercontent.com/62319020/86528941-e277c400-bed6-11ea-92dd-3c0fc6c5d868.png) 

21. Selanjutnya pilih **file app->Config->User.php** dan dibagian **echo view('templates/wrapper', $data);** yang berfungsi untuk pemanggilan di tampilan.
![21](https://user-images.githubusercontent.com/62319020/86529798-dc391600-bedd-11ea-9901-2365f8ceed18.JPG)

22. Kemudian kita konfigurasi dibagian folder **app->Config->Routes.php** seperti gambar dibawah ini lalu save.
![22](https://user-images.githubusercontent.com/62319020/86529801-dd6a4300-bedd-11ea-9a07-0942dcb4f11a.JPG)

23. Berikutnya kita menambahkan cssnya. Pada bagian tittle dibawah ini.
![23](https://user-images.githubusercontent.com/62319020/86529803-de02d980-bedd-11ea-8b01-22187b25f4f2.JPG)
 
24. Dan hapus css librarynya lalu ubah seperti gambar dibawah ini. Dimana fungsinya untuk memanggil template css yang berada di folder templatenya.
![24](https://user-images.githubusercontent.com/62319020/86529804-de9b7000-bedd-11ea-96ab-df1f5b693d6f.JPG)

25. Selanjutnya di run dan masuk ke localhost dan aktifkan xamppnya yg mysql dan apache. Dan masukkan link **http://localhost/sistem-login/public/** di google
![25](https://user-images.githubusercontent.com/62319020/86528947-e99ed200-bed6-11ea-931b-f1fab7e764ab.png) 

26. Kemudian kita membuat register. Pertama kita mengambil template di auth register lalu copy semuanya kecuali bagian footer dan header karena kita sudah isi dibagian tersebut.
![26](https://user-images.githubusercontent.com/62319020/86528948-eacfff00-bed6-11ea-9a7f-957ca422fbf5.png) 

27. Dan paste ke **register.php**
![27](https://user-images.githubusercontent.com/62319020/86528949-eb689580-bed6-11ea-843d-bf63cc16dc94.png) 

28. Jika sudah kebagian controller pilih **User.php** lalu menambahkan fungsi untuk pemanggilan register seperti gambar dibawah ini.
![28](https://user-images.githubusercontent.com/62319020/86528950-ed325900-bed6-11ea-9a13-230facdbd68f.png) 

29. Kemudian di run dan buka dibagian **creat New** 
![29](https://user-images.githubusercontent.com/62319020/86528951-edcaef80-bed6-11ea-8d87-ae46d4cdd35d.png) 

30. Selanjutnya kita buat fungsi di **User.php** yang digunakan untuk penginputan data di databse
![30](https://user-images.githubusercontent.com/62319020/86528952-eefc1c80-bed6-11ea-847b-3c7be00cd93d.png) 

31. Selanjutnya kita membuat folder baru di Models dan diberi **nama M_User.php** dan isi kodingan seperti dibawah ini.
![31](https://user-images.githubusercontent.com/62319020/86528954-f02d4980-bed6-11ea-827e-e5e30a15a6ac.png) 

32. Kemudian buat **validasi loginnya** seperti kodingan dibawah ini. Dimana alert digunakan jika password salah atau email tidak terdaftar.

![32](https://user-images.githubusercontent.com/62319020/86529805-df340680-bedd-11ea-804f-3f5395c3fdd2.JPG)
![32a](https://user-images.githubusercontent.com/62319020/86529788-d6433500-bedd-11ea-8cff-11c4828ff8bc.JPG)

33. Kemudian kita membuat folder baru yang diberi nama koneksi.php yang digunakan untuk validasinya seperti kodingan dibawah ini. Dan kita menambahkan folder baru dengan nama jadi.html dimana folder tersebut mengarahkan kea rah tampilan ketika setelah di klik loginnya.
![33](https://user-images.githubusercontent.com/62319020/86528957-f3283a00-bed6-11ea-993f-b48b6b31ec75.png) 

![33a](https://user-images.githubusercontent.com/62319020/86529789-d80cf880-bedd-11ea-8a82-b428cf78c679.JPG)

34. Contohnya kita akan membuat creat new seperti gambar dibawah ini kemudian register
![34](https://user-images.githubusercontent.com/62319020/86528958-f3c0d080-bed6-11ea-95d1-cd2f3c2aa596.png) 

35. Jika kita sudah membuat datanya kita cek datanya di databasenya
![35](https://user-images.githubusercontent.com/62319020/86528959-f4f1fd80-bed6-11ea-99d5-341196fc7f1c.png) 

36. Kemudian kita mencoba untuk masuk ke databasenya, kita mencoba dengan email yang terdaftar dan password yang terdaftar di database
![36](https://user-images.githubusercontent.com/62319020/86528960-f58a9400-bed6-11ea-8e5e-59d41ad5607d.png) 

37. Jika berhasil tampilannya seperti gambar dibawah ini
![37](https://user-images.githubusercontent.com/62319020/86528961-f6bbc100-bed6-11ea-8f11-a2f697ba3f06.png) 

38. Jika tampilan password salah akan muncul seperti gambar dibawah ini
![38](https://user-images.githubusercontent.com/62319020/86528962-f7545780-bed6-11ea-9158-ce2dae676d55.png) 

39. Jika email tidak terdaftar akan muncul seperti gambar dibawah ini
![39](https://user-images.githubusercontent.com/62319020/86528963-f91e1b00-bed6-11ea-8f3a-0ce18c50f957.png)

40. Jika sudah berhasil dibuka kita klik tombol logout dimana tujuannya akan ke tampilan login.
![40](https://user-images.githubusercontent.com/62319020/86528964-fa4f4800-bed6-11ea-88ba-60cc1cb08a11.png) 
