<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/d1dba620-4069-4443-a6b5-182bda9581f1" /># **WORKBOOK: LEMBAR KERJA MAHASISWA (WS07)**

## **Simple Solution Design — IPO, Flowchart & Pseudocode**

---

### **INFORMASI UTAMA**

* **Mata Kuliah**: Konsep Sistem Informasi (KSI)  
* **Kerangka Kerja**: Project-Based Learning (PBL) Level 1  
* **Learning Moment**: *Fase 4: Design (Minggu 5–6)*  
* **Sub-CPMK / SFIA**: S-03.1 (Intermediate) \| SFIA ARCH L2, DESN L2  
* **Keterkaitan Deliverable**: Sumber utama pembuatan **Deliverable D2 (System & Solution Design \- TPL-02)**  
* **Phase Lead**: **Mahasiswa D** (*Phase Lead 4 — Design*)

---

### **RUANG KERJA TIM (WORKSPACE)**

#### **1\. IDENTIFIKASI KELOMPOK & SOLUSI**

* **Nama Tim**: Gacor\_Kang  
* **Nama UMKM Mitra**: CleanWave Laundry  
* **Judul Solusi SI**: Manajemen stock digital  
* **Phase Lead 4 (Design)**: Muhammad Ilham

---

#### **2\. PEMETAAN ARSITEKTUR 4 LAPISAN SI (M05)**

Petakan solusi Anda ke dalam 4 lapisan arsitektur terintegrasi:

| Lapisan Arsitektur | Komponen Solusi Tim | Keterangan & Batasan |
| :---- | :---- | :---- |
| **1\. Process Layer** *(Alur Kerja To-Be)* | Cek stok fisik tiap hari → update stok → cek stok minimum → kirim peringatan ke pemilik → pemilik setuju/tunda → beli bahan → cek barang dengan nota → catat stok masuk dan pengeluaran.   | Stok dicek setiap hari, jadi tidak lagi kehabisan mendadak. Bahan yang dipantau: deterjen, pewangi, parfum, plastik.  |
| **2\. Data Layer** *(Struktur Data Logis)* | Data : Tabel Barang, Stok Harian, Peringatan, Pembelian, dan Pengguna.  | Stok minimum sudah ditetapkan di data master barang.  |
| **3\. Application Layer** *(Modul Program)* | Login, input stok harian, cek status stok (aman/menipis), persetujuan pembelian, input stok masuk, riwayat pengeluaran.  | Karyawan input stok, hanya pemilik yang bisa menyetujui pembelian.  |
| **4\. Infrastructure Layer** *(Perangkat Fisik)* | Hardware: berbentuk aplikasi tetapi hanya bisa diakses smartphone android & web untuk ios, timbangan digital Network: wifi,jaringan data OS: android/windows/ios  | Hardware: Laptop/Tablet POS; Net: Wi-Fi/4G; OS: Windows/Android. |

---

#### **3\. SPESIFIKASI IPO (INPUT \- PROCESSING \- OUTPUT \- STORAGE \- CONTROL)**

##### **Fitur Fungsional Utama 1: Pemantauan Stok Harian & PeringatanPemantauan Stok Harian & Peringatan** 

* **Input**: id karyawan, tanggal, id barang, jumlah fisik.  
* **Processing**: cek input, simpan stok, bandingkan dengan stok minimum. Kalau jumlah ≤ minimum, statusnya "Menipis" dan sistem membuat peringatan. Kalau tidak, statusnya "Aman".  
* **Output**: status simpan (tersimpan/ditolak), status stok per barang, daftar barang menipis, peringatan ke pemilik.  
* **Storage**: stok harian dan stok terakhir diperbarui, peringatan baru disimpan.  
* **Control (Error Handling)**: kalau id tidak terdaftar atau jumlah kurang dari 0, input ditolak dan diminta isi ulang. Barang yang sudah punya peringatan aktif tidak dibuatkan peringatan lagi.

##### **Fitur Fungsional Utama 2: Persetujuan Pembelian Bahan oleh Pemilik** 

* **Input**: id peringatan, keputusan (setuju/tunda), jumlah beli (kalau setuju), alasan (kalau tunda).  
* **Processing**: cek peringatan masih menunggu, lalu ubah statusnya jadi "Disetujui" atau "Ditunda".  
* **Output**: status peringatan dan jumlah beli yang disetujui untuk karyawan.  
* **Storage**: keputusan, jumlah beli, dan alasan tunda disimpan di tabel peringatan.  
* **Control (Error Handling)**: kalau keputusan belum dipilih, jumlah beli 0, atau alasan tunda kosong, sistem menolak dan meminta pemilik mengisi lagi.

---

#### **4\. DIAGRAM ALIR (FLOWCHART) LOGIKA PROGRAM**

*Petunjuk: Gambarkan diagram alir terstruktur menggunakan simbol standar (Persegi Panjang \= Proses, Belah Ketupat \= Keputusan IF-ELSE, Jajar Genjang \= Input/Output, Oval \= Start/End). Lampirkan hasil gambaran digital/foto kertas A3 di bawah ini.*

```
https://drive.google.com/file/d/1-9Q5KZEPSFyQWB76IsjvNaF2oXUqTMuV/view?usp=drive_link
```

---

#### **5\. PSEUDOCODE TERSTRUKTUR (INDEPENDEN TEKNOLOGI)**

Tuliskan kode semu terstruktur (*pseudocode*) untuk modul logika utama solusi Anda:

```py
MULAI

    // === KARYAWAN ===
    // Dilakukan setiap outlet buka
    stokFisik ← PERIKSA_STOK_FISIK()

   
  // ===== KARYAWAN =====
  // 1. Periksa stok fisik setiap outlet buka
  BACA stok_fisik

  // ===== SISTEM MANAJEMEN STOK =====
  // 2. Perbarui stok
  SIMPAN tanggal, stok_fisik KE tabel Stok

  // 3. Cek batas minimum
  JIKA stok_fisik <= stok_minimum MAKA

      // 4. Kirim peringatan ke owner
      KIRIM peringatan "Stok menipis" KE Owner

      // ===== OWNER / PEMILIK =====
      // 5. Keputusan pembelian
      BACA status_persetujuan

      JIKA status_persetujuan = "Ya" MAKA

          // ===== KARYAWAN =====
          // 6. Beli bahan sesuai persetujuan
          LAKUKAN pembelian_bahan

          // 7. Periksa barang, cocokkan dengan nota
          LAKUKAN pemeriksaan_barang(nota)

          // 8. Input stok masuk
          BACA jumlah_masuk, biaya_pembelian

          // ===== SISTEM =====
          // 9. Catat data stok dan pengeluaran
          stok_fisik ← stok_fisik + jumlah_masuk
          SIMPAN tanggal, jumlah_masuk, biaya_pembelian, stok_fisik KE tabel Stok

      SELAIN ITU      // status_persetujuan = "Tidak"
          // 10. Tunda pembelian
          BACA alasan_tunda
          SIMPAN alasan_tunda KE catatan pembelian
      AKHIR JIKA

  SELAIN ITU          // stok aman
      TAMPILKAN "Stok aman"
  AKHIR JIKA
SELESAI



```

---

### **CHECKLIST REFLEKSI & PENGESAHAN WS07**

- [ ] Arsitektur 4 lapisan SI telah terdefinisi konsisten.  
- [ ] Tabel IPO mencakup kriteria *Storage* dan *Control* (penanganan eror).  
- [ ] Flowchart menggambarkan logika percabangan (*IF-ELSE*) dan perulangan (*Loops*) tanpa *infinite loop*.  
- [ ] Pseudocode terstruktur dengan rapi dan independen terhadap bahasa pemrograman.  
- [ ] Form **TPL-07 (AI Usage Disclosure & Verification Note)** telah dilampirkan.

**Tanggal Pengesahan**: 11 November 2026  
**Tanda Tangan Phase Lead 4 (Design)**: Muhammad ilham  
**Tanda Tangan Dosen Pembimbing / Coach**: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
