# 05: MECE, Issue Tree, Hypothesis-Driven Analysis, & Root-Cause Analysis

## 1. Gambaran Umum
Materi ini membahas cara memecah masalah bisnis yang masih luas menjadi bagian-bagian terukur sebelum mengolah data lebih dalam. Empat konsep utamanya adalah prinsip MECE, *issue tree* (pohon masalah), *hypothesis-driven analysis* (analisis berbasis hipotesis), dan *root-cause analysis* (analisis akar masalah). Catatan ini juga menjadi salah satu output wajib pada Proyek 1 (*Business Problem Framing*).

---

## 2. Empat Konsep Utama

### A. MECE (*Mutually Exclusive, Collectively Exhaustive*)
MECE adalah aturan untuk memecah satu masalah besar ke dalam beberapa cabang dengan dua syarat wajib:

1. ***Mutually Exclusive* (Tidak tumpang tindih):** Satu faktor atau kejadian hanya boleh masuk ke satu cabang, tidak boleh dihitung ganda di cabang lain.
2. ***Collectively Exhaustive* (Menyeluruh):** Seluruh kemungkinan penyebab utama sudah tercakup di dalam struktur tersebut, tidak ada komponen penting yang tertinggal.

**Catatan penting:** Keberadaan *issue tree*, hipotesis, atau *root-cause analysis* tidak otomatis membuat sebuah struktur menjadi MECE. Penilaian MECE atau tidaknya murni diukur dari dua aturan di atas (apakah cabang-cabangnya bebas tumpang tindih dan sudah menyeluruh).

* **Contoh struktur yang BELUM MECE:** Memecah penyebab turunnya profit menjadi *(1) Diskon terlalu besar*, *(2) Biaya iklan mahal*, dan *(3) Promo bulan Maret terlalu boros*.
  * **Melanggar *Mutually Exclusive*:** Cabang (3) tumpang tindih dengan cabang (1) dan (2) karena aktivitas promo umumnya berisi potongan diskon dan biaya iklan. Cara pengelompokannya juga tidak konsisten (jenis potongan/biaya dicampur dengan periode/kegiatan).
  * **Melanggar *Collectively Exhaustive*:** Komponen pembentuk profit lain seperti HPP, `ongkir_toko`, perubahan bauran produk, dan transaksi berstatus `Retur` tidak tercakup.

### B. *Issue Tree* (Pohon Masalah)
Bagan bercabang yang menurunkan pertanyaan utama (*problem statement*) menjadi komponen penyebab yang lebih kecil dan bisa diukur langsung di data. Pada kasus keuangan, cara paling aman menjaga pohon tetap MECE adalah memecahnya mengikuti rumus pembentuk metrik utamanya (`Profit = Pendapatan_Bersih - Total_Biaya`).

### C. *Hypothesis-Driven Analysis* (Analisis Berbasis Hipotesis)
Alih-alih mengecek seluruh kolom secara acak, analis menyusun dugaan sementara dari cabang *issue tree*, lalu mengujinya satu per satu memakai data transaksi.

### D. *Root-Cause Analysis* (Analisis Akar Masalah)
Menelusuri penyebab paling mendasar di balik turunnya angka bisnis agar solusi tidak hanya menambal gejala di permukaan.

---

## 3. Studi Kasus: *Issue Tree* & Hipotesis pada `retail_profit_mini` (Januari–Maret 2026)

### A. Pemetaan *Issue Tree*
Berdasarkan data rekap bulanan, `Total_Qty` naik dari 21 unit (Januari) menjadi 24 unit (Februari) dan 28 unit (Maret), tetapi `Total_Profit` turun dari Rp2.800.000 menjadi Rp1.394.000 lalu Rp314.000. Berikut pemetaan pohon masalah yang sudah mengikuti rumus pembentuk `Profit`:

```text
Mengapa Total_Profit turun dari Rp2.800.000 (Jan) menjadi Rp314.000 (Mar)?
│
├── 1. Pendapatan_Bersih turun (Rp9.330.000 -> Rp7.524.000)
│   ├── a. Perubahan bauran produk (lebih banyak Aksesoris harga Rp120.000 dibanding Elektronik)
│   ├── b. Potongan diskon membesar (diskon_persen naik hingga 20% di bulan Maret)
│   └── c. Kehilangan pendapatan dari pesanan Retur (pendapatan dinolkan pada ORD-012, ORD-019, ORD-022)
│
└── 2. Total_Biaya naik (Rp6.530.000 -> Rp7.210.000), didorong biaya non-HPP
    ├── a. Total_HPP turun tipis (Rp6.180.000 -> Rp6.060.000) akibat pergeseran ke Aksesoris & HPP Retur = 0
    ├── b. Total_Iklan melonjak lebih dari 3 kali lipat (Rp275.000 -> Rp965.000)
    └── c. Total_Ongkir naik lebih dari 2 kali lipat (Rp75.000 -> Rp185.000)
```

### B. Daftar Hipotesis Awal
Berdasarkan cabang-cabang pada *issue tree* di atas, berikut hipotesis utama yang akan diuji menggunakan data transaksi:

* **Hipotesis 1 (Beban iklan dan ongkir di saluran `Online`):** Kenaikan `Total_Iklan` dari Rp275.000 (Januari) menjadi Rp965.000 (Maret) dan `Total_Ongkir` dari Rp75.000 menjadi Rp185.000 menggerus margin keuntungan di setiap pesanan `Online`.
* **Hipotesis 2 (Diskon agresif menekan pendapatan per unit):** Pada bulan Maret, beberapa pesanan `Online` (`ORD-017`, `ORD-018`, `ORD-019`, `ORD-021`, `ORD-022`, `ORD-024`) diberi `diskon_persen` sebesar 20%, sehingga meskipun `Total_Qty` naik dari 21 ke 28 unit, `Total_Pendapatan` justru lebih rendah daripada Januari (Rp7.524.000 dibanding Rp9.330.000).
* **Hipotesis 3 (Transaksi `Retur` menyumbang rugi langsung):** Tiga pesanan `Online` berstatus `Retur` (`ORD-012` sebesar -Rp140.000, `ORD-019` sebesar -Rp185.000, dan `ORD-022` sebesar -Rp150.000) tidak menghasilkan `Pendapatan_Bersih`, tetapi toko tetap menanggung `biaya_iklan` dan `ongkir_toko`.
