# Week 03 Day 07 — Ujian Fundamental Gabungan

**Hasil akhir: PASS — 90,5/100** (passing grade: 80/100).

> **Catatan sumber:** Ujian memakai materi dan dataset sintetis latihan kedai kopi yang dibuat sementara oleh mentor. Dataset bukan data perusahaan nyata. Hasil merupakan analisis latihan, bukan laporan kinerja bisnis nyata.

## Rubrik Penilaian

| Komponen | Skor |
|---|---:|
| A. Business Questions | 12/15 |
| B. Data Quality & Cleaning | 24/25 |
| C. Calculations & SQL | 25/25 |
| D. Data Interpretation | 12/15 |
| E. Recommendation & Manager Summary | 17,5/20 |
| **Total** | **90,5/100 — PASS** |

## Basis Analisis dan Penanganan Data

Analisis perbandingan inti memakai S001–S009 dengan satu baris S009. S009 muncul dua kali identik; satu baris dipertahankan untuk basis kerja setelah penanganan kandidat duplikat. Status duplikasi masih perlu dikonfirmasi dengan bukti transaksi/timestamp sumber.

Channel S008 kosong. Nilai ini diberi label analitis `Unassigned`; label tersebut bukan nilai channel asli. Karena nilai penjualannya lengkap, S008 tetap masuk ke perhitungan inti sementara.

S010 (jumlah negatif) dan S011 (diskon 120%) dikeluarkan dari total inti sampai retur/transaksi dan diskon sumber diverifikasi. Nilai mentah tidak dikoreksi diam-diam; keduanya tetap menjadi pengecualian pending verification.

## Hasil Perhitungan Inti Sementara

| Metrik | Januari 2026 | Februari 2026 |
|---|---:|---:|
| Calculated Net Sales | Rp706.200 | Rp352.600 |
| Unit | 45 | 25 |
| Transaksi yang dihitung | 5 | 4 |
| AOV | Rp141.240 | Rp88.150 |

- Perubahan Net Sales: **-50,07%**.
- Perubahan unit: **-44,44%**.
- Perubahan AOV: **-37,59%**.
- Net Sales kategori Minuman: Rp607.200 → Rp277.800 (**-54,25%**); penurunan Minuman menyumbang **93,16%** dari penurunan total Net Sales.

Angka tersebut adalah hasil skenario inti latihan dengan S008 tetap berstatus channel `Unassigned`, satu S009 dipertahankan, dan S010/S011 dikecualikan pending verification.

## Evaluasi dan Pembelajaran

- Business questions dan perhitungan utama sudah konsisten dengan dataset serta rumus yang diminta.
- Analisis mengidentifikasi bahwa jumlah transaksi turun 20% sementara AOV turun 37,59%; keduanya berkontribusi pada penurunan Net Sales.
- Penurunan kategori atau perbedaan antara transaksi diskon dan non-diskon adalah sinyal investigasi, bukan bukti penyebab.
- Hipotesis tentang stok, operasional, dan perilaku pelanggan perlu diuji dengan data tambahan seperti log persediaan, jam operasional, identitas pelanggan, dan detail kampanye.
- Conversion rate, CAC, dan ROAS tidak dapat dihitung dari dataset ini karena data traffic, biaya pemasaran, atau atribusi tidak tersedia.
- Area latihan berikutnya: memperketat batas antara insight deskriptif dan klaim kausal.

## Status

- **Week 3 Day 7: Completed — PASS 90,5/100.**
- **Gate ke fase Excel: lulus** berdasarkan passing grade minimal 80/100.
- Materi dan dataset latihan bersifat sintetis dan sementara dari mentor.
