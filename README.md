File Task digunakan untuk menyimpan struktur data tugas yang 
akan masuk ke database Room. Setiap atribut pada kelas ini 
merepresentasikan kolom pada tabel tugas di database, 
yaitu id, judul, dan status. 

File TaskDao berisi metode-metode untuk operasi CRUD pada
data tugas di database, seperti menambahkan tugas baru, 
mengambil semua tugas, memperbarui tugas, dan menghapus tugas.

File TaskDatabase digunakan untuk mengatur koneksi ke database 
Room dan menyediakan akses ke TaskDao. Fungsi getdatabase() 
memastikan hanya ada satu instance database yang digunakan di 
aplikasi. File ini juga mendefinisikan entitas apa saja yang 
digunakan dan versi databasenya.

File TaskRepository berfungsi sebagai lapisan abstraksi 
antara ViewModel dan TaskDao. Repository ini menyediakan 
metode-metode untuk mengakses data tugas, sehingga ViewModel 
tidak perlu berinteraksi langsung dengan database.

File TaskViewModel berfungsi untuk menampung state aplikasi 
seperti daftar tugas, dan menyediakan fungsi-fungsi untuk 
menambah, memperbarui, menghapus, atau mengganti nama tugas.
File ini juga memastikan agar data tetap tersimpan dan tidak 
hilang walaupun tampilan berubah.

File MainActivity digunakan untuk menampilkan daftar tugas 
menggunakan Jetpack Compose dan mengatur interaksi pengguna, 
seperti menambah, menghapus, menandai selesai, dan mengubah 
nama tugas. Database (TaskDatabase), repository 
(TaskRepository), dan ViewModel (TaskViewModel) diinisialisasi 
agar aplikasi dapat mengakses dan mengelola data dari Room 
secara langsung. Tampilan utama diatur dengan beberapa fungsi 
Compose seperti TaskScreen, TaskInput, TaskList, dan TaskItem 
yang masing-masing menangani bagian UI tertentu.