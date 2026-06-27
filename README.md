# 🛠️ Sistem Pakar Diagnosis Gangguan Jaringan LAN (Local Area Network)

Aplikasi Web Sistem Pakar berbasis **Flask (Python)** untuk mendiagnosis gangguan, kerusakan, dan kendala pada infrastruktur jaringan lokal (LAN). Aplikasi ini mengadopsi basis pengetahuan (*Knowledge Base*) dari administrator jaringan senior untuk memandu penanganan masalah teknis secara cepat, mandiri, dan akurat.

Sistem inferensi menggunakan metode **Forward Chaining** (Penalaran Maju) dikombinasikan dengan kalkulasi persentase kecocokan (*Rule Matching Accuracy*) untuk menentukan tingkat kemiripan gejala dengan diagnosis pakar.

---

## 🚀 Fitur Utama
1. **Landing Page Interaktif**: Desain modern menggunakan visualisasi topologi jaringan dan manfaat sistem.
2. **Form Diagnosis**: Antarmuka pemilihan gejala teknis berbasis checkbox yang dinamis dan terstruktur.
3. **Inference Engine (Forward Chaining)**: Mesin inferensi yang melakukan pencocokan aturan berdasarkan gejala yang dipilih.
4. **Perhitungan Persentase Akurasi**: Menghitung tingkat keandalan hasil diagnosis dengan rumus kecocokan aturan terhadap syarat gejala dari pakar.
5. **Pendeteksi Terminal Command**: Secara dinamis memformat langkah-langkah solusi yang berisi perintah Command Line (seperti `ping`, `ipconfig`, `nslookup`, `tracert`, dll.) ke dalam tampilan kotak terminal CMD.
6. **Cetak Laporan PDF**: Pengguna dapat mencetak atau menyimpan laporan hasil analisis diagnosis secara langsung dengan format yang bersih (*print-friendly*).

---

## 📁 Struktur Direktori Project
```text
Sistem_Pakar_Jaringan/
│
├── app.py                 # File utama aplikasi Flask (Backend & Inference Engine)
│
├── static/                # Aset statis aplikasi
│   ├── css/
│   │   ├── style.css      # Style untuk Landing Page
│   │   ├── diagnosa.css   # Style untuk Halaman Input Gejala
│   │   └── result.css     # Style untuk Halaman Hasil Diagnosis
│   ├── LAN.jpg            # Gambar ilustrasi topologi jaringan
│   └── utb.png            # Logo Institusi / UTB
│
└── templates/             # Template HTML (Jinja2)
    ├── index.html         # Tampilan Halaman Utama / Landing Page
    ├── input.html         # Tampilan Form Pemilihan Gejala
    └── result.html        # Tampilan Hasil Diagnosa & Solusi Perbaikan
```

---

## 🧮 Penjelasan Algoritma & Rumus Inferensi
Sistem pakar ini menggunakan metode **Forward Chaining**. Proses dimulai dari fakta-fakta yang diberikan oleh pengguna (gejala-gejala yang dipilih), kemudian mencocokkannya dengan aturan-aturan (*rules*) yang tersimpan di dalam basis data untuk mengambil kesimpulan (diagnosa kerusakan).

### Perhitungan Persentase Akurasi (Rule Matching)
Setiap diagnosa memiliki sekelompok gejala wajib (syarat) yang ditentukan oleh pakar. Akurasi kecocokan dihitung dengan rumus:

$$\text{Akurasi (\%)} = \left( \frac{\text{Jumlah Gejala yang Cocok}}{\text{Total Gejala Syarat Pakar}} \right) \times 100\%$$

### Batas Kelayakan (Threshold)
* Sistem menerapkan batas ambang kelayakan (*threshold*) sebesar **50%**.
* Jika persentase akurasi kecocokan suatu diagnosa kurang dari 50%, diagnosa tersebut diabaikan dan tidak ditampilkan kepada pengguna.
* Hasil akhir yang memenuhi syarat akan diurutkan dari persentase akurasi tertinggi ke terendah (*descending*).

---

## 🗄️ Struktur & Setup Basis Data (MySQL)
Aplikasi ini membutuhkan database MySQL bernama `sistem_pakar`. Di bawah ini adalah struktur tabel beserta relasi relasional data yang digunakan:

### Skema Database (DDL) & Data Awal
Silakan buat database baru melalui phpMyAdmin atau MySQL CLI dan jalankan perintah SQL berikut:

```sql
-- 1. Buat Database
CREATE DATABASE IF NOT EXISTS `sistem_pakar`;
USE `sistem_pakar`;

-- 2. Buat Tabel Gejala (symptoms)
CREATE TABLE IF NOT EXISTS `symptoms` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `code` VARCHAR(10) NOT NULL UNIQUE,
  `name` VARCHAR(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 3. Buat Tabel Diagnosa / Kerusakan (diagnoses)
CREATE TABLE IF NOT EXISTS `diagnoses` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `code` VARCHAR(10) NOT NULL UNIQUE,
  `name` VARCHAR(255) NOT NULL,
  `solution` TEXT NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 4. Buat Tabel Aturan Relasi (rules)
CREATE TABLE IF NOT EXISTS `rules` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `diagnosis_id` INT NOT NULL,
  `symptom_id` INT NOT NULL,
  FOREIGN KEY (`diagnosis_id`) REFERENCES `diagnoses`(`id`) ON DELETE CASCADE,
  FOREIGN KEY (`symptom_id`) REFERENCES `symptoms`(`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ==========================================
-- 5. SEED DATA AWAL (CONTOH DATA)
-- ==========================================

-- Insert Gejala
INSERT INTO `symptoms` (`code`, `name`) VALUES
('G01', 'Koneksi internet lambat atau sering terputus'),
('G02', 'Lampu indikator LAN pada switch/router mati'),
('G03', 'Muncul pesan "No Internet Access" atau "Unidentified Network" pada Windows'),
('G04', 'Ping ke Gateway bernilai Request Timed Out (RTO)'),
('G05', 'IP Address komputer bernilai 169.254.x.x (APIPA)'),
('G06', 'Kabel LAN terlihat rusak fisik atau konektor RJ-45 longgar'),
('G07', 'Tidak bisa membuka website tertentu (DNS Error)');

-- Insert Diagnosa & Solusi Perbaikan
INSERT INTO `diagnoses` (`code`, `name`, `solution`) VALUES
('D01', 'Kerusakan Fisik Kabel LAN atau RJ-45', '1. Periksa sambungan fisik kabel LAN dari komputer ke port switch/router.\n2. Lakukan crimping ulang konektor RJ-45 jika longgar.\n3. Gunakan LAN Tester untuk mengecek kontinuitas pin kabel.\n4. Jalankan perintah ping ke Gateway lokal untuk memastikan koneksi fisik:\n> ping 192.168.1.1 -t\n5. Jika terus RTO dan indikator switch mati, ganti dengan kabel LAN baru.'),
('D02', 'Masalah Layanan DHCP Server (Gagal Mendapatkan IP)', '1. Periksa apakah DHCP Server di router sudah aktif dan membagikan IP Address.\n2. Lakukan perpanjangan IP (lease renew) menggunakan Command Prompt:\n> ipconfig /release\n> ipconfig /renew\n3. Jika masalah tetap berlanjut, konfigurasi IP secara static (manual) untuk sementara waktu.'),
('D03', 'Kesalahan Konfigurasi DNS Server', '1. Periksa DNS server di adapter settings TCP/IPv4.\n2. Ubah DNS primary ke DNS Google (8.8.8.8) atau Cloudflare (1.1.1.1).\n3. Bersihkan cache DNS komputer dengan perintah berikut:\n> ipconfig /flushdns\n4. Lakukan verifikasi resolusi domain via terminal:\n> nslookup google.com');

-- Insert Aturan / Rules (Pemetaan Gejala terhadap Diagnosa)
-- Diagnosa D01 dikaitkan dengan: G02, G04, G06
INSERT INTO `rules` (`diagnosis_id`, `symptom_id`) VALUES
(1, 2), (1, 4), (1, 6),
-- Diagnosa D02 dikaitkan dengan: G03, G05
(2, 3), (2, 5),
-- Diagnosa D03 dikaitkan dengan: G01, G07
(3, 1), (3, 7);
```

---

## 🛠️ Panduan Instalasi & Cara Menjalankan

### Prerequisites
Pastikan Anda sudah menginstal:
* [Python 3.x](https://www.python.org/downloads/)
* [Laragon](https://laragon.org/) / XAMPP / MySQL Server lokal
* Browser modern (Chrome, Edge, Firefox)

### Langkah-Langkah Penyiapan Aplikasi
1. **Clone repositori** atau salin kode project ke server lokal Anda:
   ```bash
   git clone https://github.com/IrgiRanggaSaputra/Diagnosa-Ganggungan-Jaringan-LAN.git
   cd Diagnosa-Ganggungan-Jaringan-LAN
   ```

2. **Buat dan Aktifkan Virtual Environment** (Sangat disarankan):
   ```bash
   python -m venv venv
   # Di Windows (Command Prompt)
   venv\Scripts\activate
   # Di Git Bash/Terminal Linux/macOS
   source venv/bin/activate
   ```

3. **Install Dependensi**:
   ```bash
   pip install flask pymysql
   ```

4. **Konfigurasi Database**:
   * Buka phpMyAdmin (jika menggunakan Laragon, buka di `http://localhost/phpmyadmin` atau melalui menu Database).
   * Buat database bernama `sistem_pakar` dan import skema SQL di atas.
   * Buka file `app.py` dan sesuaikan koneksi database jika diperlukan pada baris:
     ```python
     def get_db_connection():
         return pymysql.connect(
             host="127.0.0.1",
             user="root",              # Username default database
             password="",              # Password default database (kosong)
             database="sistem_pakar",  # Nama database
             port=3306,
             cursorclass=pymysql.cursors.DictCursor
         )
     ```

5. **Jalankan Aplikasi Flask**:
   ```bash
   python app.py
   ```
   Aplikasi akan berjalan di host lokal dengan port default `8000`: `http://127.0.0.1:8000/`

---

## 🖥️ Cara Penggunaan Aplikasi
1. Buka browser dan arahkan ke alamat `http://127.0.0.1:8000`.
2. Klik tombol **"Mulai Diagnosis Sekarang"** pada Landing Page.
3. Anda akan diarahkan ke halaman Gejala. Centang gejala-gejala yang terjadi pada jaringan Anda.
4. Klik tombol **"Proses Hasil Diagnosis"**.
5. Sistem akan menampilkan:
   * Gejala yang Anda pilih.
   * Kemungkinan jenis gangguan/kerusakan beserta tingkat akurasinya.
   * Langkah-langkah penyelesaian masalah serta kolom CMD/Terminal interaktif untuk penanganan.
6. Untuk mencetak laporan hasil diagnosis atau menyimpannya sebagai file PDF, klik tombol **"🖨️ Cetak Laporan (PDF)"**.
