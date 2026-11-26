# Judul Proyek / Lab: [Contoh: Deteksi Serangan SSH Brute Force dengan Wazuh SIEM]

**Tanggal:** [DD/MM/YYYY]
**Kategori:** [Network Security / SOC Analysis / Cloud Security / Python Automation / GRC]
**Tools:** [Contoh: Ubuntu Linux, Wazuh, Hydra, Wireshark]

## 1. Ringkasan Eksekutif (Executive Summary)
Tuliskan 2–3 kalimat yang menjelaskan tujuan praktik ini dan hasil utamanya dengan bahasa yang jelas dan mudah dipahami.

## 2. Skenario & Lingkungan Pengujian
- **Sistem Target:** [Misal: Ubuntu Server 22.04 di VirtualBox]
- **Skenario:** [Misal: Simulasi percobaan login gagal berulang kali dari IP eksternal]

## 3. Langkah Analisis & Temuan Teknis
Jelaskan tahapan investigasi secara berurutan. Sertakan perintah (command) atau screenshot hasil temuan penting:
1. Memeriksa log autentikasi pada `/var/log/auth.log`.
2. Mengidentifikasi alamat IP penyerang, waktu kejadian, dan jumlah percobaan gagal.
3. Memverifikasi alert yang muncul pada dashboard SIEM.

## 4. Rekomendasi Mitigasi (Perbaikan)
Tuliskan langkah konkret untuk mencegah serangan serupa terulang:
- Menonaktifkan akses login langsung untuk user `root` pada konfigurasi SSH.
- Menerapkan autentikasi berbasis kunci (SSH Key) dan pembatasan percobaan login (Fail2Ban).

## 5. Pelajaran yang Didapat (Key Takeaways)
- Memahami pola log serangan autentikasi pada sistem Linux.
- Memahami cara kerja aturan deteksi (alert rule) pada SIEM.
