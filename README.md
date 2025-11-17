# Aplikasi Student Dashboard (Tugas Pertemuan 9)


## Fitur

1.  **Modern UI/UX**: Menggunakan `ThemeData` konsisten (Indigo & White) dan komponen `Card` yang estetik.
2.  **Validasi Form**: Mencegah input kosong sebelum memproses login.
3.  **Dynamic Drawer Header**: Menampilkan inisial dan nama pengguna secara otomatis pada Side Menu.
4.  **Secure Logout**: Fitur logout yang membersihkan data sesi dari memori lokal.
5.  **Navigation Guard**: Menggunakan `pushReplacement` agar pengguna tidak bisa kembali ke halaman login setelah masuk.

---

## Struktur Kode & Penjelasan

Berikut adalah dokumentasi teknis mengenai fungsi setiap file dalam proyek ini:

### 1. `lib/main.dart` (Entry Point)
Gerbang utama aplikasi.
- **Fungsi**: Menginisialisasi aplikasi dan mengatur tema global.
- **Logika Utama**:
  - Menggunakan `MaterialApp` sebagai root widget.
  - Mengatur `ThemeData` dengan warna dasar `Colors.indigo`.
  - Mengarahkan halaman awal langsung ke `LoginPage`.

### 2. `lib/login_page.dart` (Autentikasi)
Halaman untuk masuk ke dalam sistem.
- **Fungsi**: Menerima input user, memvalidasi, dan menyimpan sesi.
- **Logika Utama**:
  - **Validasi**: Memastikan kolom username/password tidak kosong.
  - **Cek Kredensial**: Login berhasil jika username: `admin` dan password: `admin123`.
  - **Shared Preferences**: Menyimpan username ke memori HP agar bisa dibaca di halaman lain.
  - **Navigasi**: Menggunakan `pushReplacement` untuk mencegah tombol *Back* kembali ke login.

### 3. `lib/sidemenu.dart` (Navigasi Drawer)
Menu samping untuk navigasi antar halaman.
- **Fungsi**: Menampilkan menu navigasi dan profil singkat pengguna.
- **Logika Utama**:
  - **UserAccountsDrawerHeader**: Widget khusus untuk menampilkan foto profil (dummy) dan nama user yang diambil dari `SharedPreferences`.
  - **Logout Logic**: Tombol logout akan menghapus seluruh data di `SharedPreferences` (`prefs.clear()`) dan melempar user kembali ke halaman login.

### 4. `lib/dashboard_page.dart` (Halaman Utama)
Halaman beranda setelah login berhasil.
- **Fungsi**: Menampilkan dashboard menu mahasiswa.
- **Logika Utama**:
  - **initState()**: Memanggil fungsi untuk memuat nama user dari penyimpanan lokal segera setelah halaman dibuka.
  - **UI Layout**: Menggunakan `GridView` untuk menyusun menu (Jadwal, Tugas, Profil, dll) agar responsif dan rapi.

### 5. `lib/about_page.dart` (Halaman Info)
Halaman statis informasi aplikasi.
- **Fungsi**: Menampilkan informasi tentang pembuat aplikasi.
- **Logika Utama**: Menggunakan `Navigator.pop(context)` pada tombol "Kembali" untuk menutup halaman ini.

## Alur Data (Data Flow)

Aplikasi ini menggunakan **Shared Preferences** untuk mengelola sesi pengguna sederhana:

1.  **Input**: User memasukkan data di *Login Page*.
2.  **Save**: Saat tombol *Masuk* ditekan (dan valid), data `username` disimpan ke Local Storage.
3.  **Retrieve (Dashboard)**: *Dashboard Page* membaca data `username` untuk menampilkan ucapan "Selamat Datang".
4.  **Retrieve (Side Menu)**: *Side Menu* membaca data `username` untuk ditampilkan di Header Drawer.
5.  **Clear**: Saat tombol *Logout* ditekan, data dihapus dari penyimpanan.


## Cara Menjalankan

1.  **Install Dependencies**:
    Pastikan berada di folder project, lalu jalankan:
    ```bash
    flutter pub get
    ```

2.  **Run Application**:
    ```bash
    flutter run
    ```

3.  **Akun Login (Demo)**:
    - **Username**: `admin`
    - **Password**: `admin123`

## Screenshot tampilan
<div align="center">
  <img src="https://github.com/user-attachments/assets/6a5817cb-d031-420d-89de-5e64480f234d" width="45%" />
  <img src="https://github.com/user-attachments/assets/5e08ed34-874c-4f20-b513-cd684c7ec73f" width="45%" />
  <img src="https://github.com/user-attachments/assets/f6cb733b-ed8f-4a74-91c4-7146bc354bc6" width="45%" />
  <img src="https://github.com/user-attachments/assets/db185ba6-41cf-4129-9a35-08cbe6d5bc4c" width="45%" />
</div>


---

## Dependencies

- [flutter](https://flutter.dev)
- [shared_preferences](https://pub.dev/packages/shared_preferences) (Versi ^2.2.2)
