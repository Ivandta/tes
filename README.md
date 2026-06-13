<div align="center">

# 🔍 ClueHunt
### *The Alden Case — A Text-Based Detective Mystery Game*

**EST. 2026** — *Every Clue Tells a Story*

---

![C++](https://img.shields.io/badge/Language-C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-gold?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge)
![Interface](https://img.shields.io/badge/Interface-TUI-black?style=for-the-badge)
![Team](https://img.shields.io/badge/Team-Kelompok%20XX-blueviolet?style=for-the-badge)

> *"Seorang pengusaha tewas di ruang kerja yang terkunci dari dalam. Tiga tersangka, satu pembunuh. Wawancarai, analisis bukti, lalu tentukan pelakunya."*

</div>

---

## 📌 Daftar Isi

- [Tentang Project](#-tentang-project)
- [Fitur Unggulan](#-fitur-unggulan)
- [Sinopsis Kasus](#-sinopsis-kasus)
- [Alur Sistem](#-alur-sistem)
- [Struktur Menu](#-struktur-menu)
- [Cara Menjalankan](#-cara-menjalankan)
- [Tim Pengembang](#-tim-pengembang)

---

## 🕵️ Tentang Project

**ClueHunt: The Alden Case** adalah game detektif berbasis teks (Terminal User Interface) yang dibangun menggunakan **C++**. Pemain berperan sebagai detektif yang menyelidiki kasus pembunuhan David Alden — mewawancarai tersangka, menganalisis bukti, lalu menyimpulkan siapa pelaku sebenarnya.

Project ini dikembangkan sebagai tugas oleh **Kelompok XX**, dengan gaya pemrograman **prosedural** (tanpa OOP), hanya memanfaatkan **STL**, tanpa library pihak ketiga, dan tanpa library OS-spesifik sehingga dapat dijalankan lintas platform. 🔦

---

## ✨ Fitur Unggulan

| Fitur | Deskripsi |
|-------|-----------|
| 🗣️ **Wawancara Tersangka** | Interogasi tiap tersangka untuk mengungkap alibi & rahasianya |
| 🔬 **Analisis Bukti** | Periksa bukti satu per satu untuk menemukan petunjuk |
| 📋 **Daftar Tersangka Dinamis** | Status berubah otomatis: belum / sudah diwawancara |
| ⚖️ **Tentukan Pelaku** | Ajukan tuduhan — salah akan diminta mencoba lagi sampai benar |
| 🎭 **Plot Twist** | Bukti permukaan sengaja menyesatkan; kebenaran harus digali |
| 🎨 **Tampilan TUI Berwarna** | Antarmuka terminal dengan warna via ANSI escape code |
| 🌐 **Lintas Platform** | Tanpa `<windows.h>`, berjalan di Windows, Linux, & macOS |

---

## 🎬 Sinopsis Kasus

Malam perayaan ulang tahun ke-25 perusahaan, **David Alden** naik ke ruang kerjanya membawa segelas minuman. Pukul 22.30 lampu padam sejenak — dan saat menyala, David ditemukan tewas. Ruang kerja **terkunci dari dalam**, tanpa senjata, tanpa tanda pembobolan, tanpa jejak orang asing.

Tiga orang berada di rumah malam itu:

| Tersangka | Peran | Alibi |
|-----------|-------|-------|
| 👩 **Emma Alden** | Istri korban | Di taman belakang bersama tamu |
| 👨 **Liam** | Direktur keuangan | Di ruang makan saat listrik padam |
| 🧥 **Lena** | Asisten pribadi | Menyiapkan dokumen di lantai dua |

*Semua bukti awal tampak mengarah ke satu orang… tetapi apakah itu yang sebenarnya terjadi?*

---

## 🔄 Alur Sistem

```
[ MULAI ]
    │
    ▼
┌──────────────┐
│   BRIEFING   │  (narasi kasus & fakta janggal)
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  MENU UTAMA  │
└──────┬───────┘
       │
   ┌───┼───────────────┬───────────────┐
   ▼   ▼               ▼               ▼
[INVESTIGASI]   [DAFTAR TERSANGKA] [TENTUKAN PELAKU] [KELUAR]
   │                   │                 │
   ├─► Wawancara       │                 ├─► Benar ─► 🏆 KASUS TERPECAHKAN
   │   Tersangka       │                 │
   └─► Analisis        │                 └─► Salah ─► 🔁 Coba lagi
       Bukti           │
                       └─► Status tiap tersangka (belum/sudah diwawancara)
```

---

## 🗂️ Struktur Menu

<details>
<summary>🔎 <b>INVESTIGASI</b> — Klik untuk expand</summary>

```
INVESTIGASI
│
├── 🗣️ Wawancara Tersangka
│   ├── Pilih tersangka
│   ├── Tampilkan alibi & dialog
│   └── Tandai "sudah diwawancara"
│
├── 🔬 Analisis Bukti
│   ├── Surat ancaman
│   ├── CCTV koridor
│   ├── Laptop David
│   ├── Botol minuman
│   ├── Forensik gelas David
│   ├── CCTV dapur
│   └── Kotak di kamar Lena
│
└── 🔙 Kembali
```
</details>

---

<details>
<summary>📋 <b>DAFTAR TERSANGKA</b> — Klik untuk expand</summary>

```
DAFTAR TERSANGKA
│
├── Emma Alden  → [BELUM/SUDAH DIWAWANCARA]
├── Liam        → [BELUM/SUDAH DIWAWANCARA]
└── Lena        → [BELUM/SUDAH DIWAWANCARA]

Catatan:
- Jika BELUM diwawancara → tampil instruksi menuju menu Investigasi.
- Jika SUDAH diwawancara → tampil alibi & catatan hasil wawancara.
```
</details>

---

<details>
<summary>⚖️ <b>TENTUKAN PELAKU</b> — Klik untuk expand</summary>

```
TENTUKAN PELAKU
│
├── Tampilkan daftar tersangka
├── Pemain memilih pelaku
│   ├── SALAH → "Coba lagi" (mengulang)
│   └── BENAR → Ending kemenangan & kasus selesai
```
</details>

---

## 🚀 Cara Menjalankan

### Prasyarat
Pastikan sudah terpasang compiler C++:
- **GCC / G++** (Linux / macOS)
- **MinGW** (Windows)
- **Visual Studio** (Windows)

### Langkah Kompilasi & Eksekusi

```bash
# 1. Clone repository ini
git clone https://github.com/kelompokXX/ClueHunt.git

# 2. Masuk ke direktori project
cd ClueHunt

# 3. Kompilasi program
g++ -std=c++17 cluehunt.cpp -o cluehunt

# 4. Jalankan program
./cluehunt           # Linux / macOS
cluehunt.exe         # Windows
```

> 💡 Disarankan dijalankan pada terminal yang mendukung ANSI (Windows Terminal, PowerShell, CMD versi baru, atau terminal Linux/macOS) agar warna tampil dengan benar.

---

## 👥 Tim Pengembang

<div align="center">

### 🏆 Kelompok XX

| Nama | NIM |
|------|-----|
| *(isi nama anggota)* | *(isi NIM)* |
| *(isi nama anggota)* | *(isi NIM)* |
| *(isi nama anggota)* | *(isi NIM)* |

*Dengan bangga mempersembahkan ClueHunt — EST. 2026*

</div>

---

<div align="center">

### 🌟 Struktur Konsep C++ yang Digunakan

| Konsep | Implementasi |
|--------|-------------|
| `struct` | Data tersangka & bukti (gaya prosedural, tanpa class) |
| `vector` | Menyimpan daftar tersangka dan bukti |
| `string` | Narasi kasus, dialog wawancara, nama |
| `function` | Modularisasi tiap menu & sub-menu |
| `loop & kondisi` | Navigasi menu, validasi input, ulang tuduhan |
| `ANSI escape code` | Tampilan TUI berwarna lintas-OS |

</div>

---

<div align="center">

🔍 **ClueHunt** — *The Alden Case*

**EST. 2026** | Built with ❤️ by **Kelompok XX**

*"Follow the clues, find the truth."* 🕯️

---

⭐ Jangan lupa kasih **Star** kalau project ini bermanfaat!

</div>
