## Screenshot Hasil Running & Operasi

### 1. Form Tambah Data Siswa
Tombol `Submit` dalam kondisi nonaktif selama field wajib (`Nama Siswa*`, `Alamat Siswa*`, `Telpon Siswa*`) belum terisi lengkap.

![Form Entry Kosong](screenshots/01_entry_kosong.png)

### 2. Form Tambah Data Siswa
Setelah seluruh field diisi (`Nur Rizqi`, `Yogyakarta`, `081234567890`), validasi terpenuhi dan tombol `Submit` aktif untuk menyimpan data ke Cloud Firestore.

![Form Entry Terisi](screenshots/02_entry_terisi.png)

### 3. Halaman Utama Setelah Menambah Data
Setelah menekan `Submit`, data berhasil disimpan ke Cloud Firestore dan langsung ditampilkan pada daftar siswa di `HomeScreen`.

![Halaman Home Setelah Tambah Data](screenshots/03_home_setelah_tambah.png)

### 4. Uji Persistensi Data / Aplikasi Dibuka Ulang
Setelah aplikasi ditutup paksa (*force-stop*) dan dijalankan ulang, data siswa tetap dimuat kembali dari server Cloud Firestore.

![Persistensi Data Firestore](screenshots/04_persistensi_firestore.png)

### 5. Verifikasi Data di Firebase Cloud Firestore Console
Dokumen siswa tersimpan pada koleksi `siswa` di Firebase Cloud Firestore (`fir-kotlin-4afb2`).

![Firestore Console](screenshots/05_firestore_console.png)
