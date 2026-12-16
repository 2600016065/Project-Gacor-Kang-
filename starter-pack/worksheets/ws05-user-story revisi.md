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
* **Objek UMKM Mitra**:CleanWave Laundry  
* **Phase Lead 3 (Define)**: Clearesta Zaky Edel Irawan   
* **Anggota Tim**:   
  1\. Satria Lutfian Hafid Atallah   
  2\. Muhammad Ilham   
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

#### **User Story 1 (Pencatatan stok fisik harian)**

* **Sebagai (*As a*)**: Pemilik / Karyawan Cleanwave laundry  
* **Saya ingin (*I want to*)**: Mencatat jumlah stok fisik deterjen, pewangi, parfum, dan plastik setiap hari.   
* **Sehingga (*So that*)**: Jumlah stok akhir selalu terpantau dan tidak ada lagi kehabisan stok mendadak.

#### **User Story 2 (Peringatan stok menipis dan keputusan pembelian)**

* **Sebagai (*As a*)**: Pemilik Cleanwave Laundry   
* **Saya ingin (*I want to*)**: Menerima peringatan saat stok menipis (batas minimum sudah ditetapkan di data barang) dan memutuskan setuju atau tunda pembelian.  
* **Sehingga (*So that*)**: Pembelian direncanakan sebelum stok habis.

**User Story 3 (Pemantauan pesanan berpotensi terlambat)**

* **Sebagai (As a)**: Pemilik dan Karyawan CleanWave Laundry  
* **Saya ingin:** melihat daftar pesanan beserta status pengerjaan dan tenggat selesainya, dengan penanda untuk pesanan yang berpotensi terlambat  
* **Sehingga:** pesanan tersebut bisa diprioritaskan dan keluhan keterlambatan berkurang

---

### **4\. Workspace B: Acceptance Criteria Berbasis Skenario (Given-When-Then)**

Susun kriteria penerimaan terstruktur untuk **User Story 1** (mencakup Skenario Sukses dan Skenario Penanganan Eror):

#### **Skenario 1A: Pencatatan Stok Berhasil (Happy Path)**

* **Diberikan (*Given*)**: Karyawan berada di halaman pencatatan stok harian, dan data barang (deterjen, pewangi, parfum, plastik) sudah terdaftar.  
* **Ketika (*When*)**: Karyawan mengisi jumlah stok fisik setiap barang lalu menekan "Simpan".  
* **Maka (*Then*)**: Sistem menyimpan catatan beserta tanggal dan nama pencatat, memperbarui stok akhir, dan menampilkan pesan "Stok berhasil dicatat".

#### **Skenario 1B: Penanganan Pembayaran Kurang / Eror (Exception Path)**

* **Diberikan (*Given*)**: Karyawan berada di halaman pencatatan stok harian.  
* **Ketika (*When*)**: Karyawan mengosongkan jumlah salah satu barang atau memasukkan angka negatif, lalu menekan "Simpan".  
* **Maka (*Then*)**: Sistem tidak menyimpan catatan, menandai kolom yang salah, dan menampilkan pesan "Jumlah stok wajib diisi dan tidak boleh negatif".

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