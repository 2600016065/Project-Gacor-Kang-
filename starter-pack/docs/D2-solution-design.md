# D2 — System & Solution Design

**Project**: Digital Problem Framing Mini Project — Cleanwave Laundry
**Tim**: Gacor Kang | **Tanggal**: 16/10/2026 | **Versi**: [v1.0]
**Template**: TPL-02

> **Petunjuk**: Hapus teks dalam `[...]` setelah diisi.
> Worksheet terkait: WS05, WS06, WS07

---

## 1. Daftar Kebutuhan (User Story)

| # | User Story | Prioritas |
|---|---|---|
| 1 | sebagai Pemilik / Staf Operasional Laundry, saya ingin menambah dan memperbarui status pencatatan stok harian, sehingga Staf dapat menyatukan jumlah stok harian dengan jelas sehingga masalah kehabisan stok secara tiba-tiba bisa teratasi | Tinggi |
| 2 | Sebagai pemilik, saya ingin mendapat peringatan saat stok menipis lalu memilih setuju atau tunda beli, sehingga pembelian bisa direncanakan sebelum stok habis | Tinggi |
| 3 | Sebagai pemilik/karyawan, saya ingin melihat status dan tenggat pesanan beserta penanda yang berpotensi terlambat, sehingga pesanan itu bisa didahulukan | Sedang |

## 2. Kriteria Penerimaan

| # | Kriteria Penerimaan (terukur & dapat diuji) |
|---|---|
| 1 | Saat karyawan mengisi semua stok lalu menekan "Simpan", sistem menyimpan data beserta tanggal dan nama pencatat, memperbarui stok, dan menampilkan "Stok berhasil dicatat" |
| 2 | 	Jika ada jumlah yang kosong atau negatif, data tidak disimpan, kolom yang salah ditandai, dan muncul pesan "Jumlah stok wajib diisi dan tidak boleh negatif" |
| 3 | 	Jika stok kurang dari atau sama dengan batas minimum, barang berstatus "Menipis" dan pemilik mendapat peringatan. Peringatan yang masih aktif tidak dibuat dua kali |
| 4 |  	Hanya pemilik yang bisa memilih setuju atau tunda. Jika setuju, jumlah beli harus lebih dari 0. Jika tunda, alasan wajib diisi  
| 5 |  	Daftar pesanan menampilkan status, tenggat, dan penanda untuk pesanan yang berpotensi terlambat  |

## 3. Success Metrics

| Metrik | Baseline (Sekarang) | Target | Cara Mengukur |
|---|---|---|---|
| Kehabisan Stok | 1 kali/minggu | 0 kali/minggu | Hitung kejadian stok habis tiap minggu |
| Pencatatan Stok | Stok akhir tidak diketahui | [stok akhir diketahui setiap hari | Cek catatan stok harian |
| Waktu rekap harian pemilik | 25 menit | 20 menit | Catat lama rekap, konfirmasi ke pemilik |
| Waktu layanan transaksi | 2 menit | Tetap 2 menit (sudah efisien) | Rata-rata dari 3-5 sampel transaksi |

## 4. Desain Solusi

### 4.1 Konsep Solusi (ringkasan)

_[Satu paragraf bagaimana prototipe menjawab masalah dari D1]_

### 4.2 Peta Komponen (IPO)

```
Input  ──▶  Proses  ──▶  Output
  │                           │
  └───── Data/Penyimpanan ────┘
```

- **Input**: [apa data yang masuk]
- **Proses**: [apa yang dilakukan sistem]
- **Output**: [apa hasil yang keluar]
- **Data/Penyimpanan**: [di mana data disimpan, mis. file CSV]

### 4.3 Flowchart & Pseudocode

_[Tempel flowchart di `assets/` dan tulis pseudocode di bawah]_

```
[PSEUDOCODE]
```

## 5. Hasil Validasi Pemilik Usaha

- **Tanggal validasi**: [DD/MM/YYYY]
- **Feedback pemilik**: [...]
- **Perubahan setelah validasi**: [...]

---

**Status**: ⬜ Draf → ⬜ Review Tim → ⬜ Validasi Pemilik → ⬜ Final (GATE 1)
