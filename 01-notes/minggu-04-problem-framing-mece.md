# Catatan Minggu 4: Problem Framing, MECE, & Issue Tree

## 1. Problem Framing & Problem Statement

- **Problem Framing:** Mengunci batasan masalah bisnis sejak awal agar analisis tidak melebar. Wajib menjawab 3 hal:
  1. **Apa yang bermasalah?** (Metrik spesifik yang diukur, misalnya *Profit* atau *Margin*).
  2. **Kapan dan di mana terjadinya?** (Rentang waktu dan titik awal/*baseline* perbandingannya).
  3. **Apa keputusan bisnisnya (*So What?*)** setelah analisis selesai.
- **Koreksi Istilah Penting (Pendapatan vs. Profit):**
  - **Pendapatan Bersih (*Net Revenue*):** Hanya dipengaruhi oleh `qty`, `harga_satuan`, `diskon_persen`, dan pembatalan/`Retur`.
  - **Profit (Laba):** Hasil dari `Pendapatan Bersih - Total Biaya` (HPP + `biaya_iklan` + `ongkir_toko`). Biaya iklan dan ongkir memengaruhi **Profit**, bukan mengurangi pendapatan.

## 2. Prinsip MECE (*Mutually Exclusive, Collectively Exhaustive*)

Aturan memecah masalah agar rapi dan tidak bias:

- **Mutually Exclusive (Tidak Tumpang Tindih):** Setiap cabang terpisah jelas dan tidak ada data yang terhitung ganda.
- **Collectively Exhaustive (Lengkap Menyeluruh):** Gabungan semua cabang mencakup 100% kemungkinan tanpa ada yang tertinggal (contoh: membagi `channel` menjadi `Toko Fisik` dan `Online`).

## 3. Issue Tree & Hypothesis-Driven Analysis

Pohon masalah tingkat pertama untuk kasus penurunan profit yang 100% MECE:

- **Profit = Pendapatan Bersih − Total Biaya**
  - **Cabang Pendapatan Bersih:** Dipengaruhi `qty`, `harga_satuan`, `diskon_persen`, dan `status` (`Selesai` vs. `Retur`).
  - **Cabang Total Biaya:** Dipengaruhi `hpp_satuan × qty`, `biaya_iklan`, dan `ongkir_toko`.

## 4. Catatan Praktik Rumus Excel (`retail_profit_mini.csv`)

- **Logika `IF` untuk transaksi `Retur` & Diskon:**
  - `Pendapatan_Bersih`: `=IF(K2="Retur", 0, E2*F2*(1-H2/100))` — angka `1` mewakili `100%`, dikurangi persentase diskon (`H2/100`), dan tanda kurung wajib ada sesuai aturan urutan operasi (PEMDAS).
  - `Total_HPP`: `=IF(K2="Retur", 0, E2*G2)` (dengan asumsi barang retur kembali ke stok gudang, sedangkan `biaya_iklan` dan `ongkir_toko` tetap dihitung sebagai biaya hangus di `Total_Biaya`).
- **Rekap Bulanan dengan `MONTH` & `SUMIFS`:**
  - Ekstrak angka bulan dari kolom tanggal menggunakan `=MONTH(B2)`.
  - Pola rekap: `=SUMIFS(kolom_yang_dijumlahkan, $P$2:$P$25, $R2)` — gunakan tanda dolar (`$`) untuk mengunci rentang tabel agar tidak bergeser saat rumus ditarik ke bawah.

## 5. Hasil Pembuktian Data & Kesimpulan Analisis (Januari–Maret)

- **Rekap Angka Bulanan:**
  - **Januari:** `Total_Qty` = 21 | `Total_Pendapatan` = Rp9.330.000 | `Total_Iklan` = Rp275.000 | `Total_Ongkir` = Rp75.000 | **`Total_Profit` = Rp2.800.000**
  - **Februari:** `Total_Qty` = 24 | `Total_Pendapatan` = Rp7.164.000 | `Total_Iklan` = Rp575.000 | `Total_Ongkir` = Rp125.000 | **`Total_Profit` = Rp1.394.000**
  - **Maret:** `Total_Qty` = 28 | `Total_Pendapatan` = Rp7.524.000 | `Total_Iklan` = Rp965.000 | `Total_Ongkir` = Rp185.000 | **`Total_Profit` = Rp314.000**
- **Akar Masalah:** Terjadi fenomena **"ramai tapi rugi"**. Volume penjualan naik **33,3%** (21 → 28 unit), tetapi profit anjlok hampir **89%** (Rp2.800.000 → Rp314.000) akibat kombinasi:
  1. Diskon agresif hingga **20%** yang menekan pendapatan bersih.
  2. Lonjakan `biaya_iklan` lebih dari **3,5x lipat** dan `ongkir_toko` hampir **2,5x lipat** (terutama di *channel* `Online`).
  3. Kerugian biaya iklan dan ongkir yang hangus pada transaksi `Retur` (1 kali di Februari, 2 kali di Maret).
- **Rekomendasi Keputusan:** Batasi diskon maksimal (Sales), hentikan iklan pada produk/kampanye bermargin tipis atau berisiko retur tinggi (Marketing), serta audit QC barang dan skema subsidi ongkir *Online* (Operations & Customer Service).
