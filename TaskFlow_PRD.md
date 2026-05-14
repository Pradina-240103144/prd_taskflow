# Product Requirements Document (PRD)
# TaskFlow – Aplikasi Manajemen Tugas

## 1. Ringkasan Produk

TaskFlow adalah aplikasi manajemen tugas berbasis mobile yang dirancang untuk membantu pengguna mengatur aktivitas harian, meningkatkan produktivitas, dan memantau progres pekerjaan secara sederhana namun modern.

Aplikasi ini memungkinkan pengguna membuat, mengedit, menghapus, mengategorikan, dan memprioritaskan tugas dengan tampilan antarmuka modern bertema glassmorphism.

TaskFlow ditujukan untuk pengguna umum seperti pelajar, mahasiswa, pekerja kantoran, freelancer, dan siapa saja yang ingin mengelola tugas lebih efektif.

---

# 2. Tujuan Produk

Tujuan utama TaskFlow:

- Membantu pengguna tetap produktif dan terorganisir
- Menyediakan sistem manajemen tugas yang mudah digunakan
- Membantu pengguna memantau deadline tugas
- Menyediakan statistik progres produktivitas
- Memberikan pengalaman UI modern dan nyaman

---

# 3. Target Pengguna

## Target Utama

### Pelajar & Mahasiswa
Mengatur tugas sekolah, jadwal kuliah, dan deadline.

### Karyawan & Profesional
Mengelola pekerjaan harian dan prioritas kerja.

### Freelancer
Mengatur project dan deadline klien.

### Pengguna Umum
Mengelola aktivitas harian dan checklist pribadi.

---

# 4. Platform

- Android

---

# 5. Fitur Utama

## 5.1 Tambah Tugas

Pengguna dapat membuat tugas baru dengan:
- Judul tugas
- Deskripsi
- Deadline
- Prioritas
- Kategori

### Requirement
- Tombol tambah tugas tersedia pada halaman utama
- Form validasi tidak boleh kosong pada judul tugas

---

## 5.2 Edit Tugas

Pengguna dapat mengubah informasi tugas yang sudah dibuat.

### Requirement
- Data lama otomatis tampil
- Perubahan tersimpan setelah tombol simpan ditekan

---

## 5.3 Hapus Tugas

Pengguna dapat menghapus tugas.

### Requirement
- Muncul dialog konfirmasi sebelum menghapus

---

## 5.4 Status Tugas

Pengguna dapat menandai tugas sebagai:
- Selesai
- Pending

### Requirement
- Status berubah secara real-time
- Statistik otomatis diperbarui

---

## 5.5 Prioritas Tugas

Pengguna dapat memilih prioritas:
- Tinggi
- Sedang
- Rendah

### Requirement
- Prioritas memiliki indikator warna

---

## 5.6 Kategori Tugas

Kategori bawaan:
- Personal
- Kerja
- Belanja
- Kesehatan
- Lainnya

### Requirement
- Pengguna dapat memfilter berdasarkan kategori

---

## 5.7 Deadline Tugas

Pengguna dapat menambahkan tenggat waktu.

### Requirement
- Menggunakan date picker
- Deadline tampil pada kartu tugas

---

## 5.8 Pencarian dan Filter

Pengguna dapat mencari tugas berdasarkan judul.

Filter:
- Prioritas
- Kategori
- Status

---

## 5.9 Statistik Produktivitas

Menampilkan:
- Total tugas
- Tugas selesai
- Tugas pending
- Persentase progres

### Requirement
- Statistik diperbarui otomatis

---

## 5.10 Swipe Gesture

Pengguna dapat:
- Swipe untuk menyelesaikan tugas
- Swipe untuk menghapus tugas

---

# 6. User Flow

## Tambah Tugas

Home → Klik tombol tambah → Isi form → Simpan → Tugas tampil di dashboard

## Edit Tugas

Klik tugas → Edit → Simpan perubahan

## Hapus Tugas

Swipe / Klik hapus → Konfirmasi → Tugas terhapus

---

# 7. UI/UX Requirements

## Tema Desain

- Modern
- Minimalis
- Glassmorphism
- Dominasi warna ungu dan putih
- Rounded corner
- Animasi halus

## Komponen UI

- Floating Action Button
- Card tugas
- Modal dialog
- Progress indicator
- Filter chips

---

# 8. Teknologi

## Frontend
- Flutter

## Backend
- Firebase (opsional)

## Database
- Hive / SQLite / Firebase Firestore

---

# 9. Struktur Halaman

## Home Screen
Menampilkan:
- Statistik
- Daftar tugas
- Filter
- Search bar

## Add/Edit Task Screen
Form input tugas.

## Detail Tugas
Informasi lengkap tugas.

---

# 10. Non Functional Requirements

- Responsif pada berbagai ukuran layar
- Waktu loading cepat
- UI ringan
- Mendukung mode portrait
- Mudah digunakan pengguna baru

---

# 11. Keamanan Data

- Data pengguna disimpan secara aman
- Tidak mengumpulkan data sensitif
- Tidak membagikan data ke pihak ketiga

---

# 12. KPI Produk

Target keberhasilan aplikasi:

- Pengguna aktif harian meningkat
- Tingkat penyelesaian tugas meningkat
- Retensi pengguna tinggi
- Rating Play Store minimal 4.5

---

# 13. Future Development

Fitur yang dapat ditambahkan:

- Sinkronisasi cloud
- Notifikasi reminder
- Dark mode
- Kalender tugas
- Widget home screen
- Kolaborasi tim
- Export data

---

# 14. Kesimpulan

TaskFlow adalah aplikasi manajemen tugas modern yang fokus pada kemudahan penggunaan, produktivitas, dan tampilan UI yang menarik.

Dengan fitur manajemen tugas lengkap dan desain modern glassmorphism, TaskFlow diharapkan menjadi solusi produktivitas harian yang sederhana namun efektif.
