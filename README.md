# BreatheSync — Company Profile (Smart Spirometry)

**Project oleh Ahmad Dafanda Abdullah** — Web Developer & IoT Engineer, Universitas Amikom Purwokerto.

## Ringkasan Proyek (5W1H)

| Aspek | Keterangan |
|---|---|
| **What (Apa)** | Halaman company profile BreatheSync yang memperkenalkan tim, produk, teknologi, dan diagnosa AI di balik Smart Spirometry. |
| **Why (Kenapa)** | Memberikan konteks sebelum pengguna mencoba dashboard atau uji tiupan: menjelaskan siapa pengembangnya, bagaimana alat bekerja, dan batasan bahwa hasil bersifat indikatif bukan diagnosis medis. |
| **Who (Siapa)** | BreatheSync / Ahmad Dafanda Abdullah (Universitas Amikom Purwokerto) untuk calon pengguna, dosen, mitra, dan publik umum. |
| **When (Kapan)** | Dibuat 9 Oktober 2026. |
| **Where (Di mana)** | Universitas Amikom Purwokerto; di-deploy di Vercel: https://profilesmartspirometry.vercel.app. |
| **How (Bagaimana / Mekanisme)** | Situs statis satu halaman (`index.html` + aset di `assets/`, `Foto/`) dengan Tailwind CSS dan JavaScript vanilla. Memuat seksi Tentang, Produk, Teknologi (ESP8266, sensor aliran air terkalibrasi, REST API HTTPS, LCD 16x2 & Tri-LED), Diagnosa AI, Ekosistem, dan Tim, serta efek 3D scroll-interactive dan tombol menuju dashboard. Tema gelap/terang tersimpan di localStorage (`spirometry-tema`) dan mengikuti `prefers-color-scheme` bila belum dipilih. |

**Link live:** https://profilesmartspirometry.vercel.app

---

## Cara Menjalankan

Lihat struktur folder dan berkas konfigurasi di repositori ini. Untuk proyek statis, cukup buka `index.html` di browser atau jalankan `python -m http.server 8000`.
