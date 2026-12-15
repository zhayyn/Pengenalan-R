> [!NOTE]
> **Arsip Historis & Catatan Pembelajaran:** Repositori ini adalah arsip pembelajaran dasar-dasar statistika dan pemrograman **bahasa R** dari tahun 2023 yang dipertahankan sebagai rekam jejak eksplorasi komputasi numerik dan struktur data matriks.

# Pengenalan R — Catatan Dasar Statistika & Pemrograman R

Kumpulan skrip latihan dasar pemrograman R yang membahas pengelompokan tipe data statistika, manipulasi vektor, pembuatan matriks, serta operasi aritmatika dan *slicing* matriks. Repositori ini disusun sebagai catatan praktis saat mempelajari fondasi komputasi data menggunakan R dan RStudio.

---

## Fitur Utama & Materi yang Dipelajari

- **Konsep Tipe Data Statistika (`1. Pengenalan.r`):** Catatan klasifikasi data numerik (*discrete* vs *continuous*, *interval* vs *ratio*), kategorikal (*nominal*), dan peringkat (*ordinal*).
- **Tipe Data Dasar & Vektor (`2. Dasar.r`):** Deklarasi variabel, pemeriksaan tipe (`class()`), vektor satu dimensi (`c()`), penamaan elemen (`names()`), dan *type coercion*.
- **Konstruksi Matriks & Penamaan Dimensi (`3. Matriks.r`, `4. Matriks Studio.R`):** Pembuatan matriks dengan `matrix()`, pengaturan `colnames()` & `rownames()`, penambahan baris (`rbind()`), serta agregasi `colSums()`, `rowSums()`, `colMeans()`, dan `rowMeans()`.
- **Aritmatika & Slicing Matriks (`5. Aritmatika Matrix.R`):** Operasi elemen demi elemen vs perkalian aljabar linier (`%*%`), serta pengindeksan baris/kolom (`bil[c(...), c(...)]`).
- **Referensi Video Data Kategori (`6. Data Kategori.R`):** Tautan referensi materi lanjutan tentang data kategori di R.

---

## Tech Stack & Arsitektur Singkat

- **Bahasa:** R (`>= 4.x`)
- **IDE yang Digunakan:** RStudio

```text
Pengenalan-R/
├── 1. Pengenalan.r           # Catatan tipe data statistik (numerik, nominal, ordinal)
├── 2. Dasar.r                # Variabel, tipe data logika/numerik, dan vektor
├── 3. Matriks.r              # Konstruksi matriks & studi kasus data saham
├── 4. Matriks Studio.R       # Agregasi kolom & baris matriks (colSums, rowMeans)
├── 5. Aritmatika Matrix.R    # Operasi matriks & slicing/indexing
├── 6. Data Kategori.R        # Tautan referensi materi data kategori
├── .gitignore
├── LICENSE                   # Lisensi MIT
└── README.md
```

---

## Prasyarat & Cara Menjalankan Lokal

1. **Prasyarat:**
   - **R** (`>= 4.0`) dan disarankan **RStudio** (atau ekstensi R di VS Code).
2. **Menjalankan Skrip:**
   ```bash
   git clone https://github.com/zhayyn/Pengenalan-R.git
   cd Pengenalan-R
   Rscript "2. Dasar.r"
   ```
   Atau buka berkas `.r` / `.R` langsung di RStudio dan jalankan baris per baris dengan `Ctrl+Enter`. *(Catatan: `1. Pengenalan.r` dan `6. Data Kategori.R` berisi catatan teks/tautan, bukan skrip eksekusi langsung).*

---

## Screenshots / Demo

| Sesi Latihan | Pratinjau |
| :--- | :--- |
| Eksekusi Matriks & Agregasi di RStudio Console | *(Tambahkan screenshot di sini)* |

---

## Lisensi

Proyek ini dirilis di bawah lisensi [MIT](LICENSE).
