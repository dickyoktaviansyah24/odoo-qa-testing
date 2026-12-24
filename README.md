# ERP Quality Assurance Portfolio: Odoo 17 UAT

User Acceptance Testing implementasi Odoo 17 Enterprise untuk bisnis retail dan jasa ban multi-cabang. Cakupan: Purchasing, Sales, Gudang, Kasir, Admin SPK, Billing, AR, AP, dan approval.

## Peran saya

- Menyusun skenario UAT berdasarkan alur bisnis Purchasing, Sales, Gudang, dan Finance.
- Menjalankan pengujian di server staging dan mencatat hasilnya.
- Melaporkan temuan ke developer dan melakukan retest setelah perbaikan.
- Mendampingi user saat UAT dan membuat panduan penggunaan.
- Membantu deployment ke server production.

## Ringkasan hasil

| Indikator dari lembar UAT | Jumlah |
|---|---|
| Baris scenario | 101 |
| Accept pada hasil uji dan UAT akhir | 99 |
| Kedua kolom hasil kosong | 2 |

Accept tidak berarti semua catatan sudah tertutup. Status yang masih terbuka: uji ulang Coretax untuk gabungan invoice.

## Isi repository

- [Test case](test-cases/test-cases.md)
- [BUG-01: Sales Order tanpa stok](bug-reports/BUG-01-sales-order-tanpa-stok.md)
- [BUG-02: Laporan penjualan](bug-reports/BUG-02-laporan-penjualan.md)
- [BUG-03: Pelunasan multi-customer](bug-reports/BUG-03-pelunasan-multi-customer.md)

## Riwayat retest

| Temuan | Tanggal retest | Versi atau server | Hasil |
|---|---|---|---|
| BUG-01 | 20/08/2026 | Staging Odoo 17 | Pass |
| BUG-02 | 20/08/2026 | Staging Odoo 17 | Pass |
| BUG-03 | 20/08/2026 | Staging Odoo 17 | Pass |
| Coretax gabungan | 26/08/2026 | Staging Odoo 17 | In Progress |

*Data perusahaan sudah dianonimkan.*
