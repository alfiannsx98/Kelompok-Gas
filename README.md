# Sistem Cerdas Diagnosis Hama & Penyakit Tanaman (Agroinformatika)

Aplikasi web **Sistem Pakar (Sistem Cerdas)** berbasis **CodeIgniter 3** (berada di direktori `sistem_cerdas/`) untuk membantu mengidentifikasi Organisme Pengganggu Tanaman (OPT) berdasarkan gejala lapangan serta merekomendasikan penanganan/pestisida yang sesuai.

## Fitur Utama

- **Basis Pengetahuan & Aturan (`gejala`, `opt`, `rule`)**: Pengelolaan daftar gejala tanaman, data OPT (hama/penyakit), dan relasi aturan inferensi diagnosis.
- **Rekomendasi Penanganan (`obat`, `assign_obat`)**: Pemetaan jenis OPT dengan rekomendasi obat/pestisida yang tepat.
- **Modul Konsultasi Sistem Cerdas (`Siscer`)**: Antarmuka pemilihan gejala untuk melakukan penelusuran diagnosis penyakit tanaman.
- **Manajemen Pengguna & RBAC (`auth`, `admin`, `users`, `menu`)**: Kontrol akses admin dan pengguna dengan dashboard ringkas.

## Teknologi

- PHP, CodeIgniter 3
- MySQL / MariaDB
- HTML, CSS, JavaScript, Bootstrap
