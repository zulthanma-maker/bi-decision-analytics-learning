# 03: Decision-Making & Stakeholder Mapping

## 1. Gambaran Umum
Materi ini membahas dua fondasi sebelum analis mulai mengolah data: memahami level pengambilan keputusan (*strategic, tactical, operational decision-making*) dan memetakan pemangku kepentingan (*stakeholder mapping*). Tujuannya agar setiap analisis punya arah keputusan yang jelas dan menghasilkan *stakeholder map* yang rapi sebagai salah satu output wajib Proyek 1 (*Business Problem Framing*).

---

## 2. Tiga Level *Decision-Making* dalam Bisnis
Setiap laporan atau analisis data harus disesuaikan dengan siapa yang membaca dan keputusan apa yang perlu mereka ambil.

| Level Keputusan | Pengambil Keputusan | Rentang Waktu & Fokus | Contoh Kasus pada `retail_profit_mini` |
| :--- | :--- | :--- | :--- |
| **1. *Strategic* (Strategis)** | Direksi, Pemilik Usaha, VP | **Jangka panjang (tahunan):** Menentukan arah besar bisnis, model pendapatan, dan prioritas pertumbuhan. | `Total_Qty` naik dari 21 unit (Januari) ke 24 unit (Februari) dan 28 unit (Maret), tetapi `Total_Profit` turun dari Rp2.800.000 menjadi Rp1.394.000 lalu Rp314.000. Keputusan strategisnya: menentukan apakah toko tetap mengejar volume pembeli lewat promo agresif atau bergeser fokus menjaga profitabilitas. |
| **2. *Tactical* (Taktis)** | Manajer Departemen (Marketing, Sales, Finance, Ops) | **Jangka menengah (bulanan/kuartalan):** Mengatur anggaran, target tim, dan kebijakan promo. | `Total_Iklan` naik dari Rp275.000 (Januari) menjadi Rp965.000 (Maret), dan beberapa order di bulan Maret memakai `diskon_persen` sampai 20% (`ORD-017`, `ORD-018`, `ORD-019`, `ORD-021`, `ORD-022`, `ORD-024`). Keputusan taktisnya: menetapkan batas maksimal diskon dan membagi ulang anggaran iklan antar-channel. |
| **3. *Operational* (Operasional)** | Supervisor Lapangan, Staf Gudang, Admin/CS | **Harian atau mingguan:** Menangani eksekusi rutin dan masalah teknis di tingkat transaksi (`order_id`). | Tiga transaksi `Online` berstatus `Retur` mencatat rugi langsung: `ORD-012` (-Rp140.000), `ORD-019` (-Rp185.000), dan `ORD-022` (-Rp150.000). Keputusan operasionalnya: mengecek penyebab retur per transaksi (barang rusak, salah kirim, atau deskripsi keliru) dan memperketat pemeriksaan sebelum kirim. |

### Jebakan yang Perlu Dihindari
* Mengirim daftar transaksi harian yang terlalu teknis kepada pemilik usaha yang butuh gambaran strategis.
* Mengirim angka rata-rata bulanan kepada tim operasional yang butuh daftar `order_id` bermasalah untuk ditindaklanjuti hari itu juga.

---

## 3. Enam Fungsi Departemen & Potensi Konflik Kepentingan
Perusahaan terbagi menjadi enam fungsi bisnis dengan fokus proses dan ukuran keberhasilan yang berbeda:

1. **Sales:** *leads, orders, invoicing, revenue*.
2. **Marketing:** *impressions, clicks, leads, conversion*.
3. **Customer Service:** *tickets, resolution time, customer satisfaction*.
4. **Operations:** *production, inventory, fulfillment, delivery*.
5. **Finance:** *revenue recognition, expense, margin, budget*.
6. **Human Resources (HR):** *headcount, turnover, productivity*.

Karena target tiap tim berbeda, rekomendasi yang menguntungkan satu departemen bisa berbenturan dengan target departemen lain. Misalnya, saat **Finance** ingin memotong anggaran iklan dan diskon agar `Profit` pulih, **Sales** dan **Marketing** bisa keberatan karena khawatir volume `qty` dan *conversion* ikut turun.

---

## 4. *Stakeholder Mapping* (*Power* vs. *Interest*)
Sebelum analisis dimulai, *stakeholder* dipetakan berdasarkan dua ukuran terpisah:

* ***Power* (Pengaruh / Wewenang):** Seberapa besar hak mereka untuk menyetujui, mengubah, atau membatalkan rekomendasi analisis.
* ***Interest* (Minat / Keterlibatan):** Seberapa besar pekerjaan harian mereka terdampak langsung oleh masalah atau solusi yang dianalisis.

Selain memetakan wewenang, matriks ini juga menentukan peran mereka dalam proyek analisis (apakah sebagai **penerima hasil**, **sumber konteks lapangan**, atau **keduanya**):

| Kelompok *Stakeholder* | Peran dalam Proyek Analisis | Cara Menyikapi | Contoh pada Kasus Toko Ritel |
| :--- | :--- | :--- | :--- |
| ***High Power, High Interest*** | **Keduanya:** Pemberi aturan bisnis di awal sekaligus pengambil keputusan utama di akhir. | Kelola intensif: ajak diskusi sejak perumusan masalah, samakan definisi KPI, dan tampung kekhawatiran mereka sebelum rapat keputusan. | Pemilik Usaha, Manajer Finance, Manajer Marketing. |
| ***High Power, Low Interest*** | **Penerima hasil:** Memegang hak persetujuan atau veto, tetapi tidak mengurusi detail harian. | Jaga kepuasannya: kirim ringkasan eksekutif yang singkat dan langsung menyoroti dampak keuangan tanpa membebani tabel mentah. | Direktur Utama / Pimpinan puncak. |
| ***Low Power, High Interest*** | **Sumber konteks lapangan:** Tidak berwenang mengubah kebijakan harga/iklan, tetapi merasakan dampak langsung dan tahu fakta di balik angka. | Beri informasi rutin dan gali temuan lapangan dari mereka (misalnya alasan di balik transaksi `Retur`). | Staf Operations (gudang dan pengiriman), Customer Service. |
| ***Low Power, Low Interest*** | **Bukan keduanya:** Pekerjaan hariannya tidak terdampak langsung oleh kebijakan promo atau iklan. | Pantau seperlunya: tidak perlu dilibatkan dalam rapat rutin analisis, cukup beri info jika ada kebijakan umum perusahaan. | Staf admin umum atau tim rekrutmen HR. |

---

## 5. Contoh *Stakeholder Map* Mini (`retail_profit_mini`)

| Departemen | Metrik Utama | Kuadran (*Power/Interest*) | Peran Analisis | Potensi Konflik saat Diskon & Iklan Dipangkas |
| :--- | :--- | :--- | :--- | :--- |
| **Finance** | *Margin, expense, budget* | *High Power, High Interest* | Pemberi aturan & penerima keputusan | Mendukung pemangkasan diskon dan iklan demi menyelamatkan `Profit`. |
| **Marketing** | *Clicks, leads, conversion* | *High Power, High Interest* | Pemberi konteks promo & penerima keputusan | Khawatir jumlah pembeli baru turun jika `biaya_iklan` dan `diskon_persen` dibatasi. |
| **Sales** | *Orders, revenue* | *High Power / Medium-High Interest* | Penerima keputusan target | Khawatir target volume `qty` sulit tercapai tanpa promo diskon 15–20%. |
| **Operations** | *Fulfillment, delivery* | *Low Power, High Interest* | Sumber fakta lapangan (`Retur` & `ongkir_toko`) | Terdampak lonjakan paket dan beban penanganan barang `Retur` di *channel* `Online`. |
