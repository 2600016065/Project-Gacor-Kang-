# **WORKBOOK: LEMBAR KERJA MAHASISWA WS05**

## **Formulasi Kebutuhan Fungsional: User Story & Acceptance Criteria**

Mata Kuliah: **Konsep Sistem Informasi (KSI)**  
Kerangka Kerja: **Project-Based Learning (PBL) Level 1**  
Fase Learning Spine: **Fase 3 — Define (Minggu 3\)**  
Sub-CPMK / SFIA: **S-01.1 (Intermediate \- Problem Framing) & S-03.1 (Intermediate \- Pemetaan SI)** \| **SFIA BUSA L1, REQM L2**  
Keterkaitan Deliverable: **Bahan Utama Deliverable D2 (System & Solution Design \- TPL-02)**

---

### **1\. Identifikasi Kelompok & Rotasi Kepemimpinan**

* **Nama Kelompok**: Gacor Kang  
* **Objek UMKM Mitra**:Clean Wave Laundry  
* **Phase Lead 3 (Define)**: Clearesta Zaky Edel Irawan   
* **Anggota Tim**:   
* 1\. Satria Lutfian Hafid Atallah   
* 2\. Muhammad Ilham   
  3\. Arbain Royyan Zein Alhadad   
  4\. Sebastianus Mita Betekeneng  
  5\. Clearesta Zaky Edel Irawan

---

### **2\. Landasan Konseptual: Analisis Sistem "What" vs "How"**

Dalam tahap *Systems Analysis*, fokus utama tim adalah menentukan **APA (*What*)** yang dibutuhkan pengguna bisnis untuk memecahkan masalahnya, **BUKAN BAGAIMANA (*How*)** sistem dibangun secara teknis (Marakas & O'Brien, 2013).

* **User Story** merepresentasikan kebutuhan fungsional dari sudut pandang pengguna bisnis dengan pola:  
  \$\$\\text{"Sebagai \[Peran Pengguna\], Saya ingin \[Kemampuan/Fitur\], Sehingga \[Manfaat Bisnis Nyata\]"}\$\$  
* **Acceptance Criteria (Given-When-Then)** mendefinisikan batas kondisi kapan sebuah fitur dinyatakan selesai dan memenuhi syarat penerimaan pengguna (Rainer et al., 2021).

---

### **3\. Workspace A: Formulasi User Story Fungsional**

Petakan minimal **3 User Story Utama** yang langsung menjawab akar masalah pada D1 / WS04:

#### **User Story 1 (Prioritas Utama / Core Feature)**

* **Sebagai (*As a*)**: Pemilik / Karyawan Cleanwave laundry  
* **Saya ingin (*I want to*)**: Mencatat pemakaian dan pembelian stok seperti deterjen, plastik, dan perlengkapan lainnya setiap hari.   
* **Sehingga (*So that*)**: Jumlah stok akhir selalu terpantau dan tidak ada lagi kehabisan stok mendadak.

#### **User Story 2 (Fitur Manajemen Stok / Data)**

* **Sebagai (*As a*)**: Pemilik CleanwaveLaundry   
* **Saya ingin (*I want to*)**: Menetapkan batas minimum tiap barang dan mendapat peringatan saat stok mendekati batas.  
* **Sehingga (*So that*)**: Pembelian bisa direncanakan sebelum stok habis.

#### **User Story 3 (Fitur Pelaporan / Informasi)**

* **Sebagai (*As a*)**: Pemilik Usaha Laundry   
* **Saya ingin (*I want to*)**: Melihat ringkasan laporan pendapatan harian, mingguan, dan bulanan serta metode pembayaran yang digunakan (Tunai/QRIS).   
* **Sehingga (*So that*)**: Saya dapat memantau omzet harian tanpa harus menghitung dan mencocokkan nota kertas secara manual setiap malam. 

---

### **4\. Workspace B: Acceptance Criteria Berbasis Skenario (Given-When-Then)**

Susun kriteria penerimaan terstruktur untuk **User Story 1** (mencakup Skenario Sukses dan Skenario Penanganan Eror):

#### **Skenario 1A: Transaksi Penjualan Berhasil (Happy Path)**

* **Diberikan (*Given*)**: Kasir berada di layar utama transaksi penerimaan laundry dan sistem telah siap mencatat data pelanggan baru/lama.   
* **Ketika (*When*)**: Kasir memasukkan nama pelanggan, memilih layanan "Cuci Komplit Kiloan", memasukkan berat (kg), dan menekan tombol "Simpan Transaksi".   
* **Maka (*Then*)**: Sistem berhasil menyimpan transaksi, menghitung total biaya secara otomatis (misal: $4kg\times Rp7.000=Rp28.000$), menerbitkan nomor resi unik, dan siap mencetak nota penerimaan. 

#### **Skenario 1B: Penanganan Pembayaran Kurang / Eror (Exception Path)**

* **Diberikan (*Given*)**:pelanggan sudah membayar DP, dan sisa pembayaran belum lunas.   
* **Ketika (*When*)**: pelanggan mengambil cucian tanpa melunasi sisa pembayaran   
* **Maka (*Then*)**: sistem menahan proses serah-terima dan menampilkan pesan "pelanggan belum melunasi sisa pembayaran" 

---

### **5\. Workspace C: Catatan Validasi Kebutuhan dengan Mitra (Field Confirmation)**

* **Tanggal Validasi**: 11 November 2026  
* **Narahubung Mitra**: Pemilik  
* **Hasil Konfirmasi User Story**:  
  \[Disetujui\] Seluruh User Story disetujui mitra  
  \[ \] Terdapat penyesuaian/revisi kebutuhan (Tuliskan revisi jika ada):  
    
  ---

---

### **6\. Verifikasi Integritas AI (TPL-07) & Pengesahan**

* **Penggunaan AI Co-pilot**:  
  Apakah tim menggunakan AI untuk membantu merumuskan skenario *Given-When-Then*? \[ya\]  
  *(Jika Ya, wajib melampirkan formulir **TPL-07: AI Usage Disclosure & Verification Note**)*.

**Tanda Tangan Tim & Pengesahan Dosen**:

* **Phase Lead 3**:Clearesta Zaky Edel Irawan  (Tanggal: 11 November 2026\)  
* **Dosen Coach**: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ (Tanggal: \_\_\_\_\_\_\_\_\_\_)  \[ \] Approved