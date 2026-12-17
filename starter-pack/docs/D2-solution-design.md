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

CleanWave Laundry kadang kehabisan bahan secara mendadak karena stok akhirnya tidak diketahui. Kami merancang prototype manajemen stok digital. Karyawan mencatat stok setiap hari, lalu sistem membandingkannya dengan batas minimum. Kalau stok menipis, pemilik mendapat peringatan dan memutuskan beli sekarang atau ditunda. Barang yang dibeli dicek dengan nota, kemudian stok masuk dan biayanya dicatat.

### 4.2 Peta Komponen (IPO)

```
Input  ──▶  Proses  ──▶  Output
  │                           │
  └───── Data/Penyimpanan ────┘
```

- **Input**: ID karyawan, tanggal, ID barang, jumlah stok fisik, keputusan pemilik (setuju/tunda), jumlah beli atau alasan tunda, jumlah stok masuk, dan biaya pembelian.
- **Proses**: cek input, simpan stok, bandingkan dengan batas minimum, buat peringatan, catat keputusan, dan perbarui stok.
- **Output**: pesan tersimpan/ditolak, status stok (Aman/Menipis), peringatan ke pemilik, status pembelian, dan riwayat pengeluaran.
- **Data/Penyimpanan**: tabel Barang, Stok Harian, Peringatan, Pembelian, dan Pengguna.

### 4.3 Flowchart & Pseudocode

_[Tempel flowchart di `assets/` dan tulis pseudocode di bawah]_

```
MULAI
  UNTUK SETIAP barang LAKUKAN

    // Karyawan mencatat stok
    BACA stok_fisik
    SELAMA stok_fisik kosong ATAU stok_fisik < 0 LAKUKAN
      TAMPILKAN "Jumlah stok wajib diisi dan tidak boleh negatif"
      BACA stok_fisik
    AKHIR SELAMA
    SIMPAN tanggal, id_karyawan, id_barang, stok_fisik

    // Sistem mengecek batas minimum
    JIKA stok_fisik <= stok_minimum MAKA
      TAMPILKAN "Menipis"

      JIKA belum ada peringatan aktif MAKA
        KIRIM peringatan KE pemilik

        // Pemilik mengambil keputusan
        BACA keputusan        // Setuju / Tunda
        JIKA keputusan = "Setuju" MAKA
          BACA jumlah_beli    // harus > 0
          SIMPAN keputusan, jumlah_beli

          // Karyawan membeli dan mengecek barang
          BELI bahan
          CEK barang dengan nota
          BACA jumlah_masuk, biaya_pembelian
          stok_fisik ← stok_fisik + jumlah_masuk
          SIMPAN jumlah_masuk, biaya_pembelian, stok_fisik
        SELAIN ITU
          BACA alasan_tunda   // wajib diisi
          SIMPAN keputusan, alasan_tunda
        AKHIR JIKA
      AKHIR JIKA

    SELAIN ITU
      TAMPILKAN "Aman"
    AKHIR JIKA

  AKHIR UNTUK
SELESAI
```

## 5. Hasil Validasi Pemilik Usaha

- **Tanggal validasi**: 11/11/2026
- **Feedback pemilik**: Seluruh User Story disetujui
- **Perubahan setelah validasi**: [...]

---

**Status**: ⬜ Draf → ⬜ Review Tim → ⬜ Validasi Pemilik → ⬜ Final (GATE 1)
