# Test Case

TC-01 sampai TC-09 diturunkan dari skenario UAT. TC-10 sampai TC-15 adalah skenario tambahan; TC-10 dan TC-11 sudah diuji, TC-12 sampai TC-15 belum dijalankan.

| ID | Skenario | Data dan langkah | Expected result | Status |
|---|---|---|---|---|
| TC-01 | Pembelian normal | 10 item, 2 distributor; buat PO, terima barang, buat invoice, bayar | Stok, tagihan, dan pembayaran sesuai PO | Pass |
| TC-02 | Penerimaan parsial | PO 10 unit; terima 6, lalu 4 | 2 dokumen penerimaan, total stok 10 | Pass |
| TC-03 | Surat jalan ganda | Terima barang dengan nomor SURATJALAN-A dua kali | Penyimpanan kedua ditolak | Pass |
| TC-04 | Penjualan dengan Job Order | Customer retail; buat Job Order, pasang, buat invoice | Supply Slip dan invoice sesuai pesanan | Pass |
| TC-05 | Ubah pesanan | Pesan 4 ban, ubah saat Supply Slip belum dibuat | Job Sheet lama bisa dibatalkan dan dibuat ulang | Pass |
| TC-06 | Batal setelah invoice | Penjualan fleet yang sudah dikirim; batalkan invoice dan SO, retur barang | Dokumen batal, stok kembali | Pass |
| TC-07 | Gabung invoice | 2 SO untuk customer sama | 1 invoice, total sama dengan jumlah kedua SO | Pass |
| TC-08 | Pembayaran dua metode | 1 invoice dibayar dengan 2 pembayaran | 2 Customer Receipt, sisa tagihan nol | Pass |
| TC-09 | Faktur pajak gabungan | 4 invoice, 1 faktur; ekspor Coretax | File terbentuk dengan total 4 invoice | Retest |
| TC-10 | Stok tidak cukup | Stok 2, jual 4 | Ditahan atau diperingatkan sesuai aturan bisnis | Pass |
| TC-11 | Jumlah minus | Isi quantity -1 pada SO retail | Input ditolak | Pass |
| TC-12 | Field wajib kosong | Simpan SO tanpa customer | Muncul pesan validasi | Not Run |
| TC-13 | Klik ganda | Klik Confirm dua kali dengan cepat | Hanya 1 dokumen pengiriman | Not Run |
| TC-14 | Hak akses | User gudang membuka pembayaran vendor | Akses ditolak | Not Run |
| TC-15 | Bayar berlebih | Bayar lebih besar dari sisa tagihan | Selisih tercatat sesuai aturan bisnis | Not Run |
