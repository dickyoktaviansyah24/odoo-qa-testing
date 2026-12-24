# BUG-01: Sales dapat input Sales Order saat stok tidak ada

- **Severity:** High
- **Langkah:** buat sales order dengan stok kosong
- **Expected:** penjualan tanpa stok tidak bisa di-confirm, kecuali pesanan DP
- **Actual:** user sales tetap bisa input sales order dan dokumen terkirim ke divisi gudang
- **Status di lembar UAT:** sudah diperbaiki
