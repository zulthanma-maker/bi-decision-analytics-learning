# Catatan Minggu 2: Diagnostic, Konsep Database, Pemrograman, & Istilah Teknis

## 1. Matematika & Kuantitatif Dasar

- **Urutan Operasi (PEMDAS / Kabataku):** Tanda kurung `(...)` → Pangkat (`^`) → Perkalian/Pembagian (`*`, `/`) → Penjumlahan/Pengurangan (`+`, `-`). Selalu gunakan tanda kurung pada rumus pertumbuhan agar pembagian tidak dikerjakan lebih dulu.
- **Rasio & Proporsi:**
  - *Rasio* membandingkan satu bagian dengan bagian lain (contoh: 60 kopi : 40 teh = 3 : 2).
  - *Proporsi* membandingkan satu bagian terhadap total keseluruhan (total seluruh proporsi dalam satu kelompok harus berjumlah 1 atau 100%).
- **Persentase:**
  - *Kontribusi (Share of Total):* `(Nilai Bagian / Total Keseluruhan) × 100%`.
  - *Pertumbuhan (Growth):* `((Nilai Baru - Nilai Lama) / Nilai Lama) × 100%` (pembagi selalu **Nilai Lama**).
  - *Jebakan:* Naik 50% lalu turun 50% tidak kembali ke angka awal. Bedakan juga antara **persentase poin** (selisih langsung dua persentase) dan **pertumbuhan relatif**.
- **Aljabar Dasar:** Digunakan untuk membalik rumus mencari nilai awal yang belum diketahui (`x`), misalnya mencari harga asli sebelum diskon: `Harga Setelah Diskon / (1 - %Diskon)`.

## 2. Literasi Tabel, Grafik, & Logika Kondisional

- **4 Langkah Baca Tabel:** Cek konteks & satuan → pahami arti satu baris (*grain*) → cari pola ekstrem/anomali → cek total & rata-rata.
- **3 Grafik Utama:** *Bar chart* (perbandingan antar-kategori), *Line chart* (tren dari waktu ke waktu), *Pie chart* (porsi terhadap 100%). Selalu periksa angka awal pada sumbu Y agar tidak tertipu skala grafik.
- **Logika Kondisional (`IF–THEN`):**
  - `AND`: Semua syarat wajib terpenuhi agar bernilai Benar.
  - `OR`: Cukup salah satu syarat terpenuhi agar bernilai Benar.
  - Pada logika bertingkat (*Else-If*), **urutan pengecekan berpengaruh** karena komputer berhenti pada syarat pertama yang cocok.

## 3. Konsep Dasar Database & Pemrograman

- **Primary Key (PK):** Kolom pengenal unik di sebuah tabel (tidak boleh kembar dan tidak boleh kosong).
- **Foreign Key (FK):** Kolom di tabel lain yang merujuk ke *Primary Key* untuk menghubungkan dua tabel (di SQL memakai `JOIN`, mirip konsep `XLOOKUP` / `INDEX-MATCH` di Excel).
- **4 Konsep Dasar Pemrograman:** Variabel & tipe data (*integer*, *float*, *string*, *boolean*), percabangan (`if / else`), perulangan (`for / while`), dan fungsi.

## 4. Teknik Membaca Dokumentasi Teknis (Scanning)

Dokumentasi resmi (Excel, Git, SQL, Python) cukup dipindai pada 5 bagian utama:

1. **Description / Summary:** Ringkasan 1–2 kalimat di awal untuk memastikan fungsi yang dicari sesuai.
2. **Syntax:** Pola penulisan perintah/rumus. Tanda kurung siku `[...]` berarti **opsional**, sedangkan yang tanpa kurung siku adalah **wajib**.
3. **Parameters / Arguments:** Penjelasan tiap input yang dimasukkan ke dalam fungsi.
4. **Examples:** Contoh nyata penggunaan (bagian tercepat untuk memahami cara kerja fungsi).
5. **Remarks / Notes / Errors:** Peringatan kasus khusus dan penyebab error.

## 5. Kosakata Teknis yang Dipelajari

- **Syntax:** Aturan penulisan rumus, kueri, atau kode agar bisa dimengerti komputer.
- **Argument / Parameter:** Nilai atau referensi yang dimasukkan ke dalam fungsi (di dalam tanda kurung).
- **Return / Output:** Hasil yang dikembalikan komputer setelah menjalankan suatu fungsi atau perintah.
- **Delimiter:** Karakter pemisah antar-kolom pada file teks seperti CSV (umumnya `,` atau `;`).
- **Default:** Pengaturan bawaan otomatis jika tidak diubah secara manual.
- **Optional vs. Required:** Input yang boleh dikosongkan (*optional*) dibanding yang wajib diisi (*required*).
- **Deprecated:** Fitur lama yang masih berjalan tetapi sudah tidak disarankan dan akan dihapus di versi baru.
- **Troubleshooting:** Langkah-langkah sistematis untuk melacak dan memperbaiki masalah atau error.