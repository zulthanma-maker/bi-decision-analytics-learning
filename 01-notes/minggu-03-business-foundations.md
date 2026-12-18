# Catatan Minggu 3: Applied Business Foundations & Stakeholder Mapping

## 1. Model Bisnis & Value Chain
- **Model Bisnis:** Cara perusahaan menciptakan nilai dan menghasilkan laba (Pendapatan dikurangi Biaya).
- **Value Chain (Rantai Nilai):** Urutan aktivitas dari hulu ke hilir hingga produk/jasa sampai ke pelanggan (contoh ritel: *Pemasok → Pembelian Stok → Gudang → Promosi & Penjualan → Pengiriman → Layanan Purna Jual*). Setiap titik aktivitas menghasilkan jejak data.

## 2. Peta Data dari 6 Departemen Utama
- **Sales:** *Leads*, *orders*, *invoicing*, *revenue*, `channel`, `kategori`, `qty`, `harga_satuan`, `diskon_persen`.
- **Marketing:** *Impressions*, *clicks*, *leads*, *conversion*, `biaya_iklan`, serta kampanye promo/diskon.
- **Operations:** Produksi, *inventory*, *fulfillment*, *delivery*, `ongkir_toko`, serta pemantauan QC dan `status` pesanan (`Selesai` / `Retur`).
- **Finance:** Pengakuan pendapatan, pengeluaran, *margin*, *budget*, serta perhitungan laba/rugi dari seluruh komponen biaya dan pendapatan.
- **Customer Service:** Tiket keluhan, *resolution time*, kepuasan pelanggan, dan alasan di balik `Retur`.
- **Human Resources (SDM):** *Headcount*, *turnover*, dan produktivitas.

## 3. Level Keputusan Stakeholder
- **Strategis (Direktur / CEO — Jangka Panjang):** Menentukan arah besar bisnis (misalnya fokus ekspansi *Online* vs. menahan pertumbuhan demi menjaga kesehatan *margin*).
- **Taktis (Manajer Divisi — Bulanan/Kuartalan):** Mengevaluasi program berjalan (misalnya membatasi diskon maksimal, menghentikan iklan berbiaya tinggi pada produk bermasalah, atau mengevaluasi QC dan logistik).
- **Operasional (Supervisor / Staf — Harian/Mingguan):** Memantau aktivitas rutin (cek stok harian atau memproses pesanan masuk).

## 4. Ringkasan Eksperimen Mini-Dataset (`retail_profit_mini.csv`)
- **Temuan Kasat Mata (Januari vs. Maret):** Terjadi fenomena **"ramai tapi rugi"**. Volume penjualan (*qty*) terlihat meningkat di bulan Maret, tetapi profit tergerus oleh:
  1. `diskon_persen` melonjak (dari 0–5% di Januari menjadi 10–20% di Maret).
  2. `biaya_iklan` membengkak drastis, terutama di *channel* `Online`.
  3. `ongkir_toko` meningkat seiring banyaknya transaksi `Online`.
  4. Muncul transaksi `Retur` di bulan Maret (`ORD-019` dan `ORD-022`) pada pesanan `Online` berdiskon dan berbiaya iklan tinggi.
- **Tindak Lanjut Lintas Departemen:** Melibatkan **Marketing** (evaluasi iklan), **Sales** (batas diskon), **Operations** (QC & ongkir), **Customer Service** (akar penyebab retur), dan **Finance** (patokan batas bawah *margin*).