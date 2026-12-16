# **WORKBOOK: LEMBAR KERJA MAHASISWA (WS08)**

## **Peer Critique I & Design Revision / Decision Log**

---

### **INFORMASI UTAMA**

* **Mata Kuliah**: Konsep Sistem Informasi (KSI)  
* **Kerangka Kerja**: Project-Based Learning (PBL) Level 1  
* **Learning Moment**: *Fase 4: Design (Minggu 6–7)*  
* **Sub-CPMK / SFIA**: S-03.1 (Intermediate) \| SFIA CSMG L2 (*Communication & Peer Assessment*)  
* **Keterkaitan Deliverable**: Sumber utama penyusunan **Decision Log (TPL-08)** dan **Deliverable D2 Final (TPL-02)**  
* **Phase Lead**: **Mahasiswa D** (*Phase Lead 4 — Design*)

---

### **RUANG KERJA TIM (WORKSPACE)**

#### **1\. IDENTIFIKASI KELOMPOK & REVIEWER**

* **Nama Tim Penyaji**: INTEGRA  
* **Nama Tim Penguji (Reviewer)**: Gacor\_Kang  
* **Tanggal Sesi Critique I**: 12 November 2026

---

#### **2\. MATRIKS EVALUASI SAKSI CRITIQUE I (PENGUJI SEJAWAT)**

*Petunjuk untuk Tim Penguji: Berikan skor (1-5) dan catatan konstruktif berdasarkan protokol Be Kind, Be Specific, Be Helpful.*

| Aspek Evaluasi | Skor (1-5) | Catatan Kritis Penilai (*Be Specific & Be Helpful*) |
| :---- | :---: | :---- |
| **1\. Kejelasan Problem Framing & Boundaries** | 4 | Pemetaan masalah mitra (Tini Laundry dan Kos Putri) sudah terfokus pada pencatatan keuangan manual. Namun, batasan mengenai bagaimana pemisahan antara keuangan laundry dan kos putri sebaiknya diperjelas pada scope sistem. |
| **2\. Konsistensi Arsitektur 4 Lapisan SI** | 4 | Arsitektur 4 lapisan sudah terpetakan dengan baik (Process, Data, Application, Infrastructure). Keterangan bahwa sistem berbasis web yang diakses via browser HP mitra sangat realistis dan hemat biaya. |
| **3\. Kelengkapan IPO & Error Handling** | 3 | Spesifikasi IPO untuk pencatatan dan rekapitulasi sudah memuat Input, Processing, Output, Storage, dan Control. Namun, mekanisme Control/Error Handling saat input nominal bernilai minus/teks atau tanggal yang salah perlu dibuat lebih spesifik pada level validasi form. |
| **4\. Kebenaran Logika Flowchart & Pseudocode** | 3 | Pseudocode sudah terstruktur dengan baik (memuat filter laporan harian/mingguan/bulanan). Namun, perlu ditambahkan penanganan eror percabangan saat query database kosong/tidak ada transaksi pada periode yang dipilih agar tidak menyebabkan error tampilan. |
| **5\. Kelayakan Operasional untuk Mitra** | 4 | Sangat layak secara operasional karena mitra menggunakan HP yang sudah dimiliki tanpa biaya lisensi/perangkat baru. Tampilan antarmuka berbasis browser HP perlu dibuat sesederhana mungkin agar mudah digunakan. |

---

#### **3\. REKAPITULASI CATATAN UMPAN BALIK CRITIQUE I**

*Petunjuk untuk Tim Penyaji: Catat seluruh masukan sticky notes dari tim penilai dan dosen pembimbing.*

`[ Gacor_Kang ]`  
`1. Masukan Arsitektur & Infrastruktur:`

* `Diperlukan pemisahan kategori transaksi/kategori unit usaha (Laundry vs Kos Putri) pada Data Layer dan Application Layer agar rekapitulasi keuangan tidak tercampur.`  
* `Penggunaan hosting gratisan perlu diantisipasi terkait keterbatasan uptime atau performa server.`

`2. Masukan Logika Flowchart & Error Handling:`

* `Tambahkan pesan peringatan/error handling pada Pseudocode/Flowchart jika rentang tanggal/periode yang dipilih tidak memiliki data transaksi (data kosong).`  
* `Tambahkan validasi tipe data (misal: nominal harus berupa angka positif > 0) sebelum data disimpan ke database.`

   
`3. Masukan Kelayakan Operasional Mitra:`

* `Buat fitur export/simpan laporan dalam format yang mudah dibaca (seperti cetak PDF sederhana atau file ringkasan) agar mitra dapat menyimpan arsip bulanan dengan mudah.` 

---

#### **4\. MATRIKS DECISION LOG REVISI DESAIN (SINKRON DENGAN TPL-08)**

Saring umpan balik di atas menggunakan 3 Dimensi Kelayakan O'Brien (**Operasional, Teknis, Ekonomi**):

| ID Masukan | Catatan Umpan Balik Diterima | Status (*Diterima / Ditolak*) | Alasan Pertimbangan Kelayakan (O'Brien) | Rencana Tindak Lanjut Revisi |
| :---- | :---- | :---: | :---- | :---- |
| **CR-01** | *Tambahkan validasi input nominal \> 0 dan pemisahan kategori transaksi (Laundry vs Kos Putri) pada Pseudocode dan IPO.* | **DITERIMA** | **Teknis:** Mencegah eror validasi data dan salah kalkulasi saldo pada sistem saat tahap pengkodean.. | Memperbarui spesifikasi Control pada IPO serta menyempurnakan alur validasi input pada Pseudocode WS07 & D2. |
| **CR-02** | *Tambahkan fitur integrasi pembayaran otomatis (payment gateway/e-wallet via API).* | **DITOLAK** | **Teknis & Operasional**: Kompleksitas tinggi dan membutuhkan biaya transaksi API serta legalitas usaha, melebihi batasan ruang lingkup semester (Out of Scope). | Mempertahankan sistem pencatatan transaksi manual yang diinput oleh mitra via browser HP. |
| **CR-03** | Tambahkan penanganan kondisi data kosong (data null/empty) saat mitra memilih periode laporan tertentu. | **DITERIMA** | **Teknis:** Mencegah aplikasi mengalami crash atau unhandled exception saat menampilkan laporan. | Menambahkan cabang percabangan pada Pseudocode WS07. |

---

### **CHECKLIST REFLEKSI & PENGESAHAN WS08**

* Seluruh masukan Critique I telah tercatat dengan rapi.  
* Keputusan DITERIMA/DITOLAK didasarkan pada analisis kelayakan terukur.  
* Berkas **TPL-08 (Decision Log)** telah diperbarui berdasarkan hasil WS08.  
* Diagram flowchart dan pseudocode pada D2 (TPL-02) telah direvisi.  
* Tim penilai memberikan rating profesional pada **TPL-09 (Meeting & Assessment Log)**.

**Tanggal Pengesahan**: 12/11/2026  
**Tanda Tangan Phase Lead 4 (Design)**: Muhammad Ilham  
**Tanda Tangan Dosen Pembimbing / Coach**: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_