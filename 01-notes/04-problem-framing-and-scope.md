# 04: Problem Framing, Business Objectives, Problem Statement, & Scope Definition

## 1. Gambaran Umum
Materi ini membahas tahap awal sebelum mengolah data lebih jauh: membingkai masalah bisnis (*problem framing*), menetapkan tujuan yang terukur (*business objectives*), merumuskan pernyataan masalah (*problem statement*), dan mengunci batasan ruang lingkup (*scope definition*). Langkah ini memastikan pembaca lain langsung memahami apa masalah bisnisnya, keputusan apa yang perlu diambil, data apa yang dibutuhkan, serta bagaimana keberhasilan akan diukur.

---

## 2. Empat Komponen Utama
1. **Problem Framing (Membingkai Masalah):** Memisahkan gejala yang terlihat di permukaan dari keputusan bisnis yang ingin diambil, sebelum memilih metode analisis.
2. **Business Objectives (Tujuan Bisnis):** Menjelaskan hasil akhir yang ingin dicapai perusahaan beserta target terukurnya.
3. **Problem Statement (Pernyataan Masalah):** Ringkasan kondisi nyata dan kesenjangan terhadap harapan bisnis, dilengkapi periode waktu serta angka spesifik.
4. **Scope Definition (Batasan Ruang Lingkup):** Daftar tegas mengenai data, periode, segmen, dan variabel yang masuk cakupan (*in-scope*) maupun di luar cakupan (*out-of-scope*) agar analisis tetap fokus.

---

## 3. Studi Kasus: `retail_profit_mini` (Januari sampai Maret 2026)

### A. Draf Awal vs. Hasil Revisi *Problem Statement*
* **Draf awal (baris 27 Excel):** Masih belum memuat angka spesifik dan masih mencampurkan dugaan penyebab serta metode analisis (MECE) ke dalam satu kalimat.
* **Problem Statement final:**
  > Selama periode Januari sampai Maret 2026, volume penjualan (`Total_Qty`) meningkat dari 21 unit menjadi 28 unit, namun `Total_Profit` justru turun tajam dari Rp2.800.000 (Januari) menjadi Rp1.394.000 (Februari) dan Rp314.000 (Maret). Toko perlu mengidentifikasi komponen pendapatan dan biaya yang paling menekan profit agar manajemen dapat menetapkan batas maksimal diskon, alokasi anggaran iklan, serta pengendalian biaya operasional pada kuartal berikutnya.
  
  *(Catatan: Dugaan penyebab seperti `biaya_iklan`, `diskon_persen`, dan `ongkir_toko`, serta metode analisis MECE dipindahkan ke catatan `05-mece-dan-issue-tree.md`.)*

### B. *Business Objectives* (Target Kuartal Berikutnya)
1. Memulihkan `Total_Profit` bulanan minimal ke angka Rp2.000.000 per bulan tanpa menurunkan volume penjualan di bawah rata-rata kuartal pertama.
2. Menetapkan batas atas `diskon_persen` per transaksi (sebelumnya menyentuh 20% pada Maret) dan mengendalikan `biaya_iklan` yang melonjak dari Rp275.000 (Januari) menjadi Rp965.000 (Maret).

### C. *Scope Definition*

| Kategori | Cakupan (*In-Scope*) | Di Luar Cakupan (*Out-of-Scope*) |
| :--- | :--- | :--- |
| **Periode** | Transaksi Januari sampai Maret 2026 (`ORD-001` sampai `ORD-024`, total 24 transaksi). | Data penjualan sebelum Januari 2026 atau sesudah Maret 2026. |
| **Saluran & Produk** | Saluran `Toko Fisik` dan `Online`, mencakup kategori `Elektronik`, `Aksesoris`, dan `Rumah Tangga`. | Saluran penjualan lain yang tidak tercatat di tabel. |
| **Variabel Keuangan** | `harga_satuan`, `hpp_satuan`, `diskon_persen`, `biaya_iklan`, `ongkir_toko`, dan status pesanan (`Selesai` dan `Retur`). | Biaya tetap perusahaan (sewa toko, gaji staf, listrik) karena tidak tersedia di dataset. |
| **Unit Analisis** | Tingkat transaksi (`order_id`) dan rekap bulanan (`Januari`, `Februari`, `Maret`). | Analisis retensi atau perilaku pelanggan unik (*repeat purchase*), karena belum ada kolom `customer_id`. |
