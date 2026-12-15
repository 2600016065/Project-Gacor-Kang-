# **WS04: Problem Identification & Scope**

**Mata Kuliah**: Konsep Sistem Informasi (KSI)  
**Kerangka Kerja**: Project-Based Learning (PBL) Level 1  
**Fase Learning Spine**: **Fase 2 — Frame (Problem Discovery & Scope)**  
**Minggu / Alokasi Waktu**: Minggu 2 / 14 Jam Belajar  
**Sub-CPMK / SFIA**: S-01.1 (Introduce \- Problem Framing) \| SFIA BUSA L1 (*Business Analysis*), IRMG L1  
**Penanggung Jawab Fase**: **Phase Lead 2 (Frame — Mahasiswa B)**  
**Keterkaitan Deliverable**: Sumber Utama Penyusunan **Deliverable D1 (Problem Brief \- TPL-01)**

---

## **1\. Identifikasi Tim & Objek Proyek**

| Elemen Informasi | Rincian Identitas Kelompok & Mitra |
| :---- | :---- |
| **Nama Kelompok / Kelas** | Gacor\_Kang / B |
| **Phase Lead 2 (Frame \- M2)** | Arbain Royyan Zein Alhadad — 2600016065 |
| **Nama UMKM Mitra Lapangan** | Cleanwave Laundry  |
| **Pemilik / Kontak Mitra** | Esa Saputra |

---

## **2\. Matriks Problem Framing & Analisis Akar Masalah (Root Cause Analysis)**

Gunakan temuan kuantitatif dari `WS03` untuk memisahkan antara **Gejala Permukaan (*Symptoms*)** dan **Akar Masalah Utama (*Root Cause*)** operasional bisnis mitra:

| No | Kategori Observasi | Gejala Permukaan (*Symptoms*) | Akar Masalah Operasional (*Root Cause*) | Bukti Kuantitatif (*Baseline Data*) |
| :---: | :---- | :---- | :---- | :---- |
| **1** | **Pengelolaan stok** | Persediaan deterjen dan perlengkapan laundry terkadang habis tanpa diketahui sebelumnya sehingga pembelian dilakukan mendadak.  | Belum tersedia fitur monitoring stok secara langsung pada aplikasi.  | Tidak ada data jumlah stok minimum. Pembelian stok masih dilakukan ketika persediaan habis  |
| **2** | **Komunikasi internal** | Terjadi kesalahan komunikasi dalam membedakan jenis pakaian, seperti selimut dan bed cover. | Belum optimalnya standar identifikasi dan komunikasi antarpegawai.  | Kesalahan pencatatan atau identifikasi dilaporkan sekitar 1–2 kali per minggu pada data sebelumnya.  |
| **3** | **Penggunaan aplikasi** | Sebagian karyawan belum lancar menggunakan aplikasi operasional laundry.  | Pelatihan dan pendampingan penggunaan aplikasi belum optimal.  | Belum tersedia angka jumlah karyawan yang mengalami kesulitan atau frekuensi kesalahan penggunaan aplikasi.  |
| **4** | **Pengelolaan kapasitas mesin** | Ketika pesanan meningkat, proses pengerjaan membutuhkan waktu tambahan dan terkadang lembur. | Pengelolaan kapasitas mesin dan pembagian beban kerja perlu disesuaikan dengan volume pesanan. | Volume cucian tertinggi mencapai sekitar 150 kg sehari, sedangkan kapasitas maksimal mesin 6 kg dengan toleransi 1 kg. |
| **5** | **Aplikasi masih memiliki bug system** | Aplikasi kadang masih terjadi force close (otomatis keluar), menggandakan peng inputan data. | Code program yang kurang optimal, jaringan perangkat yang kurang mumpuni. |  Terjadi sebuah bug sistem sekitar 1-2 kali dalam seminggu. |

---

## **3\. Perumusan Problem Statement Kontekstual**

Berdasarkan analisis di atas, rumuskan **Problem Statement** utama dalam 1–2 paragraf terstruktur.  
*Petunjuk*: Hindari mendefinisikan masalah sebagai *"Mitra belum memiliki aplikasi Python/komputer"*. Definisikan dari hambatan bisnis nyata mitra\!

> **Rumusan Problem Statement Kelompok**:  
> Cleanwave Laundry menghadapi kendala dalam pengelolaan operasional, terutama pada pemantauan stok perlengkapan, dan identifikasi jenis pakaian. Persediaan yang belum terpantau secara langsung menyebabkan pembelian stok sering dilakukan secara mendadak, sementara kesalahan identifikasi pakaian seperti selimut dan bed cover dilaporkan sekitar 1–2 kali per minggu.  
>   
> Kondisi tersebut semakin menjadi tantangan ketika volume cucian mencapai sekitar 150 kg per hari. Oleh karena itu, diperlukan perbaikan sistem operasional untuk meningkatkan koordinasi karyawan, ketepatan pengelolaan pesanan, serta kelancaran pelayanan kepada pelanggan.  
---

## **4\. Menetapkan Batasan Sistem (System Boundary / Scope Alignment)**

Untuk mencegah terjadinya pembengkakan fitur (*Scope Creep*) yang membahayakan penyelesaian proyek dalam 1 semester, tentukan secara tegas apa yang **Masuk Cakupan (*In-Scope*)** dan apa yang **Di Luar Cakupan (*Out-of-Scope*)**:

 ┌─────────────────────────────────────────────────────────────────────────┐  
│                    SYSTEM BOUNDARY (BATASAN SISTEM)                     │  
│                                                                         │  
│   \[ IN-SCOPE: Fitur yang Akan Dibangun \]                                │  
│   1\. Pembuatan SOP tahapan operasional laundry.       │  
│   2\. Pemantauan pesanan yang berpotensi terlambat.     │  
│   3\. Pembagian tugas dan peningkatan koordinasi pegawai.  
 \|   4\. Pembuatan aplikasi atau sistem baru.                        
│─────────────────────────────────────────────────────────────────────────│  
│                                                                         │  
│   \[ OUT-OF-SCOPE: Di Luar Cakupan Proyek \]                              │  
│   1\. Pengembangan pembayaran digital.                         │  
│   2\. Penambahan mesin atau peralatan laundry.          │  
│   3\. Pengelolaan keuangan secara menyeluruh.         │  
│   4\. Pengembangan layanan antar-jemput otomatis.      │  
└─────────────────────────────────────────────────────────────────────────┘

### **Tabel Penegasan Cakupan Proyek (*Scope Alignment Table*)**

| No | Modul / Fitur Sistem | Status Cakupan (*In-Scope / Out-of-Scope*) | Alasan Pertimbangan Kelayakan (O'Brien) |
| :---: | :---- | :---: | :---- |
| **1** | SOP operasional laundry  | **IN-SCOPE** | Mudah diterapkan dan sesuai kebutuhan operasional.  |
| **2** | Pemantauan pesanan terlambat | **IN-SCOPE** | Meningkatkan efektivitas pengawasan pekerjaan. |
| **3** | Pembagian tugas pegawai  | **IN-SCOPE** | Memperjelas tanggung jawab dan koordinasi.  |
| **4** | prototype pencatatan stok barang harian  | **IN-SCOPE** | Membuat rancangan awal sistem  penambahan pencatatan & pengelolaan stock harian. |
| **5** | Pembayaran digital  | **OUT-OF-SCOPE** | Tidak berkaitan langsung dengan masalah utama. |
| **6** | Penambahan mesin laundry | **OUT-OF-SCOPE** | diluar batasan kami dan memerlukan biaya tambahan. |
| **7** | Layanan antar-jemput otomatis | **OUT-OF-SCOPE** | Memerlukan pengembangan sistem dan operasional tambahan. |

---

## **5\. Target Metrik Keberhasilan Solusi (To-Be Targets)**

Tentukan target kuantitatif perbaikan yang ingin dicapai melalui solusi sistem informasi To-Be:

| Indikator Kinerja | Kondisi As-Is (Baseline) | Target To-Be (Expected) | Estimasi Persentase Peningkatan |
| :---- | :---: | :---: | :---: |
| **Keterlambatan pesanan** |  4–5 keluhan/bulan | **Maksimal 1–2 keluhan/bulan** |  **60%**  |
| **Koordinasi antarpegawai** | Informasi pekerjaan belum terstruktur | **90% proses terkoordinasi sesuai SOP**  | **90%**  |

---

## **6\. Refleksi & Lembar Pengesahan Phase Lead**

### **A. Pertanyaan Refleksi Tim**

1. *Bagaimana tim memastikan bahwa batasan proyek yang ditetapkan realistis untuk diselesaikan dalam 16 minggu?*  
   * **Jawab**: Kami memastikan proyek dapat diselesaikan dalam 16 minggu dengan memprioritaskan perbaikan SOP, koordinasi pemilik toko dengan merancang prototype & memberikan prototype fitur pencatatan stock barang secara harian.  
2. *Apakah pemilik usaha mitra telah menyetujui batasan sistem yang diusulkan oleh kelompok?*  
   * **Jawab**: YA, batasan sistem disusun berdasarkan hasil observasi dan wawancara dengan pemilik usaha. Persetujuan akhir tetap perlu dikonfirmasi kepada pemilik agar sesuai dengan kebutuhan dan kemampuan operasional CleanWave Laundry. 

### **B. Tanda Tangan Pengesahan Phase Lead 2**

`Disusun oleh Phase Lead 2 (Frame): [ Arbain Royyan Zein Alhadad - 2600016065 ]`  
`Tanggal Penyusunan: [ 16/10/2026 ]`

`Tanda Tangan Phase Lead 2: Disetujui`

`Diverifikasi oleh Dosen Pengampu / Coach:`  
`Tanggal: [ Tanggal ] | Status Checkpoint: [ APPROVED / REVISION NEEDED ]`  
`Catatan Dosen: __________________________________________________`  
