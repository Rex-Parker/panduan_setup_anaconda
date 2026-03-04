# panduan_setup_anaconda
# Panduan Instalasi Anaconda di Windows

Anaconda adalah distribusi Python yang populer untuk analisis data, komputasi ilmiah, dan machine learning.

---

## 📋 Prasyarat

- Sistem operasi **Windows 7 ke atas** (64-bit)
- Ruang disk minimal **5 GB** (disarankan 10 GB)
- RAM minimal **4 GB** (disarankan 8 GB)
- Koneksi internet untuk mengunduh installer

---

## 🪟 Instalasi di Windows

### Langkah 1 — Unduh Installer

1. Kunjungi situs resmi: [https://www.anaconda.com/download](https://www.anaconda.com/download)
2. Pilih versi **Windows (64-bit)**
3. Klik tombol **Download** untuk mengunduh file `.exe`

### Langkah 2 — Jalankan Installer

1. Buka file installer yang telah diunduh (contoh: `Anaconda3-2024.xx-Windows-x86_64.exe`)
2. Klik **Next** pada layar selamat datang
3. Baca dan setujui **License Agreement**, klik **I Agree**
4. Pilih tipe instalasi:
   - **Just Me** *(disarankan)* — hanya untuk pengguna saat ini
   - **All Users** — membutuhkan hak administrator

### Langkah 3 — Pilih Direktori Instalasi

```
C:\Users\NamaAnda\anaconda3
```

> ⚠️ Hindari spasi atau karakter khusus pada path instalasi.

### Langkah 4 — Opsi Lanjutan

- ✅ **Register Anaconda3 as my default Python** *(disarankan)*
- ⬜ **Add Anaconda3 to my PATH environment variable** *(tidak disarankan, bisa menyebabkan konflik)*

Klik **Install** dan tunggu proses selesai, lalu klik **Finish**.

### Langkah 5 — Verifikasi Instalasi

Buka **Anaconda Prompt** dari Start Menu, lalu jalankan:

```bash
conda --version
python --version
```

Jika muncul versi conda dan python, instalasi berhasil. ✅

---

## ✅ Penggunaan Dasar

### Membuat Environment Baru

```bash
conda create --name myenv python=3.11
```

### Mengaktifkan & Menonaktifkan Environment

```bash
# Aktifkan
conda activate myenv

# Nonaktifkan
conda deactivate
```

### Melihat Daftar Environment

```bash
conda env list
```

### Menginstal Package

```bash
# Menggunakan conda
conda install numpy pandas matplotlib

# Menggunakan pip
pip install scikit-learn
```

### Membuka Jupyter Notebook

```bash
jupyter notebook
```

### Membuka Anaconda Navigator *(GUI)*

```bash
anaconda-navigator
```

> 💡 Anaconda Navigator juga bisa dibuka langsung dari **Start Menu**.

---

## 🔄 Memperbarui Anaconda

```bash
# Perbarui conda terlebih dahulu
conda update conda

# Perbarui semua package Anaconda
conda update anaconda
```

---

## ❌ Uninstalasi Anaconda

1. Buka **Control Panel** → **Programs** → **Uninstall a Program**
2. Cari **Anaconda3** lalu klik **Uninstall**
3. Ikuti petunjuk wizard uninstalasi hingga selesai

Setelah uninstalasi, hapus sisa folder jika masih ada:

```
C:\Users\NamaAnda\anaconda3
C:\Users\NamaAnda\.conda
C:\Users\NamaAnda\.jupyter
```

---

## 📚 Referensi

- 📖 [Dokumentasi Resmi Anaconda](https://docs.anaconda.com)
- 📖 [Dokumentasi Conda](https://docs.conda.io)
- 📖 [Anaconda Cheat Sheet](https://docs.conda.io/projects/conda/en/latest/user-guide/cheatsheet.html)
