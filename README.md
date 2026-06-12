# STEGANOGRAFI CITRA DIGITAL MENGGUNAKAN METODE DISCRETE COSINE TRANSFORM PADA POSTER FILM OPPENHEIMER

## Deskripsi Proyek

Proyek ini merupakan implementasi metode steganografi citra digital menggunakan Discrete Cosine Transform (DCT) pada domain frekuensi. Pesan rahasia disisipkan ke dalam citra dengan memodifikasi koefisien DCT tertentu sehingga informasi dapat disembunyikan tanpa menimbulkan perubahan visual yang signifikan pada citra.

Pada penelitian ini digunakan poster film **Oppenheimer** sebagai media penyisipan (cover image), sedangkan pesan rahasia disisipkan menggunakan pendekatan **Sign-Based DCT Embedding**.

---

## Tujuan

- Mengimplementasikan metode steganografi berbasis DCT.
- Menyisipkan pesan teks ke dalam citra digital.
- Mengekstraksi kembali pesan yang telah disisipkan.
- Menganalisis perubahan koefisien DCT akibat proses embedding.
- Mengevaluasi kualitas citra stego menggunakan MSE dan PSNR.

---

## Pesan yang Disisipkan

Pesan yang digunakan dalam penelitian ini adalah:

> Per Januari 2026, TNI Angkatan Udara (TNI AU) mengoperasikan sekitar 33 unit pesawat tempur F-16 Fighting Falcon.

Pada akhir pesan ditambahkan penanda:

```text
<END>
```

untuk menandai akhir pesan saat proses ekstraksi.

---

# Diagram Alur Sistem

![Diagram Alir](diagram_alir_project.png)
Proses steganografi terdiri dari dua tahap utama, yaitu **Embedding (Penyisipan Pesan)** dan **Extraction (Ekstraksi Pesan)**.

---

## Tahap Embedding (Penyisipan Pesan)

### 1. Input Citra dan Pesan Rahasia

Sistem menerima citra poster Oppenheimer sebagai media penyisipan serta pesan rahasia dalam bentuk teks.

### 2. Konversi Pesan ke Biner

Pesan teks dikonversi ke bentuk biner menggunakan representasi ASCII sehingga dapat diproses oleh sistem.

### 3. Pengecekan dan Penyesuaian Dimensi Citra

Dimensi citra diperiksa agar dapat dibagi habis menjadi blok berukuran 8×8 piksel. Jika diperlukan, dilakukan proses padding.

### 4. Mengambil Channel R (Red)

Dari citra RGB, hanya channel merah (R) yang digunakan sebagai media embedding.

### 5. Pembagian Citra Menjadi Blok 8×8

Channel R dibagi menjadi blok-blok kecil berukuran 8×8 piksel.

### 6. Transformasi DCT

Setiap blok ditransformasikan ke domain frekuensi menggunakan Discrete Cosine Transform (DCT).

### 7. Pemilihan Koefisien DCT

Koefisien DCT pada posisi:

```text
(2,3)
```

dipilih sebagai lokasi penyisipan pesan karena berada pada area frekuensi sedang (*mid-frequency*).

### 8. Penyisipan Bit Pesan

Metode Sign-Based DCT Embedding digunakan dengan aturan:

| Bit | Nilai Koefisien |
|------|------|
| 0 | -5 |
| 1 | +5 |

Setiap blok menyimpan satu bit informasi.

### 9. Inverse DCT

Setelah seluruh bit berhasil disisipkan, dilakukan proses Inverse DCT (IDCT) untuk mengembalikan blok ke domain spasial.

### 10. Penggabungan Channel RGB

Channel R hasil embedding digabungkan kembali dengan channel G dan B asli.

### 11. Citra Steganografi

Hasil akhir proses embedding berupa citra stego yang telah mengandung pesan tersembunyi namun tetap mempertahankan kualitas visual citra.

---

## Tahap Extraction (Ekstraksi Pesan)

### 1. Mengambil Channel R (Red)

Citra stego dibaca kembali dan channel R dipisahkan untuk proses ekstraksi.

### 2. Pembagian Citra Menjadi Blok 8×8

Channel R dibagi kembali menjadi blok berukuran 8×8 piksel.

### 3. Transformasi DCT

Setiap blok ditransformasikan kembali ke domain frekuensi menggunakan DCT.

### 4. Pembacaan Koefisien DCT

Koefisien DCT pada posisi (2,3) dibaca untuk menentukan bit pesan.

Aturan ekstraksi:

| Tanda Koefisien | Bit |
|------|------|
| Negatif | 0 |
| Positif atau Nol | 1 |

### 5. Penyusunan Kembali Data Biner

Seluruh bit yang diperoleh dari setiap blok disusun kembali menjadi rangkaian data biner.

### 6. Konversi Biner ke Teks

Data biner dikonversi kembali menjadi karakter ASCII.

### 7. Pesan Hasil Ekstraksi

Pesan rahasia berhasil dipulihkan kembali dari citra stego.

### 8. Evaluasi MSE dan PSNR

Kualitas citra dievaluasi menggunakan:

- **Mean Squared Error (MSE)** untuk mengukur perbedaan antara citra asli dan citra stego.
- **Peak Signal-to-Noise Ratio (PSNR)** untuk mengukur kualitas citra stego.

### 9. Selesai

Proses steganografi dan ekstraksi selesai dijalankan.

---
## Hasil Penelitian

### Informasi Citra

| Parameter | Nilai |
|-----------|-----------|
| Resolusi Awal | 1895 × 3000 |
| Resolusi Setelah Padding | 1896 × 3000 |
| Total Blok 8×8 | 88.875 |
| Panjang Pesan | 944 bit |

### Evaluasi Kualitas

| Metrik | Nilai |
|---------|---------|
| MSE | 0,00586 |
| PSNR | 70,45 dB |

Nilai PSNR yang tinggi menunjukkan bahwa citra stego masih sangat mirip dengan citra asli dan perubahan visual hampir tidak dapat dibedakan oleh mata manusia.

---

## Penulis

### Kelompok 12 – Kelas 2024 D

- Dwi Ferianto Hamzah (24031554019)
- Vincentius Putra Mahardika (24031554110)
- Cut Azzahra Firdausi Syakiena Nazwa (24031554180)

Program Studi S1 Sains Data

Fakultas Matematika dan Ilmu Pengetahuan Alam

Universitas Negeri Surabaya (UNESA)

---

## Mata Kuliah

Pengolahan Citra Digital

## Lisensi

Proyek ini dibuat untuk keperluan akademik sebagai bagian dari Project Akhir Mata Kuliah Pengolahan Citra Digital, Program Studi S1 Sains Data, Universitas Negeri Surabaya.
