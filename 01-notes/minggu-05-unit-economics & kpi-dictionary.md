# Minggu 5 — Unit Economics & KPI Dictionary

## 1. Gambaran Besar
Setelah memetakan proses bisnis dan menemukan gejala *"ramai tapi rugi"*, Minggu 5 berfokus pada dua fondasi utama sebelum masuk ke analisis mendalam:
1. **Unit Economics:** Mengukur apakah setiap **1 pelanggan** atau **1 transaksi** benar-benar menghasilkan keuntungan bersih atau justru membakar uang.
2. **KPI Dictionary:** Membuat "kontrak definisi tertulis" yang anti-ambigu agar semua departemen (Marketing, Sales, Finance, Operations) menghitung metrik dengan rumus, *grain*, dan aturan pengecualian yang sama.

---

## 2. Konsep Inti & Logika Pembagi (*Grain*)

| Metrik | Rumus | Mengapa Dibagi Variabel Tersebut? |
| :--- | :--- | :--- |
| **CAC** *(Customer Acquisition Cost)* | `Total Biaya Akuisisi ÷ Jumlah Pelanggan Unik` | Mengukur ongkos menjemput **1 orang baru** (bukan per order, karena 1 pelanggan bisa belanja berkali-kali). |
| **AOV** *(Average Order Value)* | `Total Nilai Bersih ÷ Jumlah Order Selesai` | Mengukur rata-rata isi keranjang belanja dalam **1 kali transaksi berhasil** (menggunakan omzet bersih setelah retur dinolkan, bukan margin). |
| **LTV Margin** *(Contribution Margin LTV)* | `Total Margin Bersih ÷ Jumlah Pelanggan Unik` | Mengukur total **keuntungan bersih** (margin kontribusi bebas retur) yang dibawa **1 pelanggan** selama berbelanja berulang kali. |
| **Rasio LTV / CAC** | `LTV Margin ÷ CAC` | Mengukur kelipatan pengembalian atas setiap Rp1 biaya iklan yang dikeluarkan. |
| **Payback Period (Order)** | `CAC ÷ Rata-rata Margin Bersih per Order` | Mengukur butuh berapa kali transaksi untuk menutup modal akuisisi. Wajib dibagi **Margin Bersih per Order** (bukan AOV), karena hanya margin yang benar-benar tersisa untuk mencicil biaya iklan. |

### Mengapa Memakai *Contribution Margin*, Bukan *Net Profit*?
* **Contribution Margin** = sisa uang transaksi setelah dikurangi **biaya variabel** (HPP, ongkir, biaya iklan).
* **Net Profit** = sisa uang setelah dikurangi **biaya tetap** (sewa, gaji karyawan tetap).
* *Unit Economics* memakai *Contribution Margin* agar kesehatan performa *channel* penjualan tidak tercampur oleh biaya operasional kantor yang bersifat tetap.

### Lagging vs. Leading Indicators
* **Lagging Indicator:** Indikator hasil akhir yang baru terlihat setelah kejadian (contoh: *Total Profit*, *LTV Margin*, *Net Profit Margin*).
* **Leading Indicator:** Sinyal peringatan dini yang bisa segera dikendalikan sebelum profit anjlok (contoh: *Return Rate*, *persentase diskon rata-rata*, *rasio biaya iklan*).

---

## 3. Hasil Audit Praktik (`customer_unit_economics_mini`)

| Channel | Pelanggan Unik | Order Selesai | CAC | AOV | LTV Margin | Rasio LTV/CAC | Payback Period (Order) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **All** | 14 | 34 | Rp109.286 | Rp349.706 | Rp263.571 | **2,41** | **1,01** |
| **Instagram Ads** | 5 | 8 | Rp154.000 | Rp258.750 | Rp113.000 | **0,73** | **2,18** |
| **Google Search** | 5 | 14 | Rp120.000 | Rp446.429 | Rp395.000 | **3,29** | **0,85** |
| **Referral** | 4 | 12 | Rp40.000 | Rp297.500 | Rp287.500 | **7,19** | **0,42** |

### Temuan Bisnis Utama
* **Angka gabungan (`All`) menipu:** Secara agregat, rasio LTV/CAC terlihat cukup aman di angka **2,41x** (*payback* 1,01 order).
* **Kebocoran di `Instagram Ads`:** Begitu dipecah per *channel*, `Instagram Ads` ternyata **membakar uang** (LTV/CAC **0,73x** < 1,0) dengan *Payback Period* **2,18 order** serta menyumbang seluruh transaksi `Retur` (`TRX-015` dan `TRX-029`).
* **Mesin profit utama:** `Google Search` menghasilkan AOV dan LTV tertinggi (**Rp446.429** & **Rp395.000**), sedangkan `Referral` paling efisien secara biaya akuisisi (**Rp40.000**) dengan rasio **7,19x** dan balik modal dalam **0,42 order**.

---

## 4. Pelajaran Teknis & *Edge Cases* (*Lessons Learned*)
1. **Aturan Emas `SUMIF` / `SUMIFS`:** Rentang syarat dan rentang penjumlahan harus **sejajar persis** baris awal dan akhirnya (misalnya `$F:$F` dengan `$G:$G`, atau `$F$2:$F$37` dengan `$G$2:$G$37`). Mencampur `$F:$F` dengan `G2:G37` menyebabkan pergeseran 1 baris (*row offset*).
2. **Perlakuan `Retur` Berbeda Antar-Metrik:**
   * Pada **`CAC`**, pelanggan yang melakukan `Retur` **tetap dihitung** karena biaya iklan sudah terlanjur keluar dan tidak dikembalikan oleh platform iklan.
   * Pada **`AOV`** dan **`LTV Margin`**, nilai transaksi `Retur` **wajib dinolkan** karena uang pembelian dikembalikan ke pelanggan.
3. **Keterbatasan Data (*Data Limitation*):** Dataset mini ini hanya mencakup periode 2 bulan dengan 14 pelanggan unik (sehingga sangat sensitif terhadap 1–2 kasus `Retur`), serta belum memasukkan biaya tetap perusahaan (*fixed cost*).

# KPI Dictionary — Customer Unit Economics

## 1. CAC (Customer Acquisition Cost)
* **Nama KPI:** CAC (Customer Acquisition Cost)
* **Tujuan (*Objective*):** Mengetahui rata-rata biaya yang dikeluarkan untuk menarik 1 pelanggan baru di tiap *channel* akuisisi, sebagai dasar evaluasi efektivitas biaya iklan (dipasangkan dengan LTV Margin untuk memutuskan *channel* mana yang dipertahankan atau dihentikan).
* **Formula:** `Total Biaya Akuisisi ÷ Jumlah Pelanggan Unik`
* **Grain:** Per pelanggan unik per `channel_akuisisi`.
* **Unit / Satuan:** Rupiah (`Rp`).
* **Periode Pengukuran:** Bulanan *(pada dataset latihan mini diukur per 2 bulan: Jan–Feb)*.
* **Sumber Data:** Tabel `customer_unit_economics_mini` — kolom `biaya_akuisisi`, `channel_akuisisi`, `transaksi_ke`, dan `tanggal_daftar`.
* **Pengecualian (*Exclusions*) & Aturan Tepi:**
  * **Transaksi Berulang:** `biaya_akuisisi` hanya dicatat **1 kali** pada transaksi pertama pelanggan (`transaksi_ke = 1`), tidak dihitung ulang pada transaksi berikutnya.
  * **Perlakuan `Retur`:** Pelanggan yang melakukan `Retur` **tetap dihitung** dalam `CAC` karena biaya iklan tetap keluar dan tidak dikembalikan.
  * **Basis Tanggal:** Menggunakan `tanggal_daftar` (waktu pelanggan pertama kali diakuisisi), bukan `tanggal_transaksi`.
* **Pemilik Bisnis (*Owner*):** Marketing.

---

## 2. LTV Margin (Contribution Margin Lifetime Value)
* **Nama KPI:** LTV Margin (Contribution Margin Lifetime Value)
* **Tujuan (*Objective*):** Mengukur total keuntungan bersih (margin kontribusi) yang dihasilkan oleh 1 pelanggan unik selama berbelanja berulang kali di tiap *channel*, sekaligus menjadi patokan batas maksimal biaya akuisisi (`CAC`) yang masih aman ditanggung perusahaan.
* **Formula:** `Total Margin Bersih ÷ Jumlah Pelanggan Unik`
* **Grain:** Per pelanggan unik per `channel_akuisisi`.
* **Unit / Satuan:** Rupiah (`Rp`).
* **Periode Pengukuran:** Bulanan *(pada dataset latihan mini diukur per 2 bulan: Jan–Feb)*.
* **Sumber Data:** Tabel `customer_unit_economics_mini` — kolom `margin_kontribusi` (yang telah dibersihkan menjadi `Margin_Bersih`), `status`, `channel_akuisisi`, `transaksi_ke`, dan `tanggal_daftar` / `tanggal_transaksi`.
* **Pengecualian (*Exclusions*) & Aturan Tepi:**
  * **Perlakuan `Retur`:** Transaksi berstatus `Retur` **wajib dinolkan / dikeluarkan** dari `Margin Bersih` karena uang dikembalikan ke pelanggan dan tidak menjadi keuntungan perusahaan.
  * **Transaksi Berulang:** Seluruh transaksi berstatus `Selesai` (`transaksi_ke = 1, 2, 3, ...`) **dijumlahkan** ke dalam `Margin Bersih`, sedangkan penyebutnya tetap menghitung jumlah pelanggan unik (1 kali per orang).
  * **Basis Tanggal:** Dikelompokkan berdasarkan `tanggal_daftar` jika ingin melihat nilai kohort akuisisi pelanggan pada periode tertentu.
* **Pemilik Bisnis (*Owner*):** Marketing (bekerja sama dengan tim Growth / Retention).

---

## 3. Payback Period (Order)
* **Nama KPI:** Payback Period (Order)
* **Tujuan (*Objective*):** Mengukur berapa kali transaksi berhasil yang dibutuhkan dari 1 pelanggan agar biaya akuisisinya (`CAC`) tertutup kembali oleh margin kontribusi, untuk menjaga kesehatan arus kas (*cash flow*) dan menguji apakah sebuah *channel* layak didanai lebih besar.
* **Formula:** `CAC ÷ Rata-rata Margin Bersih per Order` *(di mana `Rata-rata Margin Bersih per Order = Total Margin Bersih ÷ Jumlah Order Selesai`)*
* **Grain:** Per pelanggan rata-rata per `channel_akuisisi` (dinyatakan dalam jumlah order).
* **Unit / Satuan:** Jumlah pesanan (`order`).
* **Periode Pengukuran:** Bulanan *(pada dataset latihan mini diukur per 2 bulan: Jan–Feb)*.
* **Sumber Data:** Tabel `customer_unit_economics_mini` — menggunakan hasil `CAC`, kolom `margin_kontribusi` (`Margin_Bersih`), `status`, dan `channel_akuisisi`.
* **Pengecualian (*Exclusions*) & Aturan Tepi:**
  * **Pembagi Wajib Margin, Bukan AOV:** Penyebut wajib memakai rata-rata `Margin Bersih` per order selesai (bukan omzet/`AOV`), karena hanya margin kontribusi yang tersisa untuk menutup biaya iklan.
  * **Perlakuan `Retur`:** Mengikuti aturan masing-masing komponen pembentuknya—`CAC` tetap menghitung pelanggan yang retur, sedangkan `Margin Bersih per Order` menolkan transaksi `Retur` dan hanya membagi dengan `Jumlah Order Selesai`.
* **Pemilik Bisnis (*Owner*):** Finance & Marketing *(Finance menjaga standar arus kas dan batas maksimal periode balik modal; Marketing bertanggung jawab mengoptimalkan biaya iklan dan retensi order ulang)*.
