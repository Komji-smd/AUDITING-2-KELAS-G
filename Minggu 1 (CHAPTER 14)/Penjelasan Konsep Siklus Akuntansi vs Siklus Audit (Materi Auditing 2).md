# Analisis Komparatif: Siklus Akuntansi vs. Siklus Audit
### Kerangka Kerja Auditing 2 (Auditing & Assurance Services)

---

## 1. Inti Pesan Diagram (The Core Concept)

Gambar di atas mengilustrasikan **hubungan berkebalikan (arah arus terbalik)** antara proses penyusunan akuntansi dan proses pembuktian audit:

```
[SIKLUS AKUNTANSI]  : Dokumen  ──▶  Jurnal  ──▶  Buku Besar / Subledger  ──▶  Laporan Keuangan
                      (Proses Konstruktif / Sintesis: Dari bukti fisik ke angka agregat)

[SIKLUS AUDIT]      : Lap. Keuangan  ──▶  Buku Besar  ──▶  Subledger  ──▶  Jurnal  ──▶  Dokumen
                      (Proses Dekonstruktif / Analitis: Dari angka agregat diuji mundur ke bukti fisik)
```

Dalam mata kuliah **Auditing 2**, pemahaman ini merupakan pondasi utama dalam merancang:
1. **Jejak Audit (*Audit Trail*)**
2. **Arah Pengujian Audit (*Direction of Testing*)**
3. **Pengujian Asersi Manajemen (*Management Assertions*)**
4. **Pengujian Substantif atas Transaksi (STOT) & Uji Rincian Saldo (TODB)**

---

## 2. Bedah Alur: Siklus Akuntansi (Accounting Cycle)

### Karakteristik: *Forward / Top-Down Generation*
Akuntansi bekerja secara **konstruktif (membangun)**. Proses ini dimulai dari terjadinya peristiwa ekonomi riil di lapangan hingga terangkum dalam laporan keuangan:

1. **Dokumen Sumber (*Source Documents*):**
   * Transaksi fisik terjadi dan dicatat pada dokumen pendukung resmi, seperti faktur penjualan (*Sales Invoice*), surat jalan (*Bill of Lading*), bukti kas masuk (*Cash Receipt Prelisting*), dan pesanan pembelian (*Purchase Order*).
2. **Jurnal (*Journalizing*):**
   * Dokumen sumber diinput secara kronologis ke dalam jurnal khusus (misal: Jurnal Penjualan, Jurnal Penerimaan Kas) atau jurnal umum dengan mendebit dan mengkredit akun terkait.
3. **Buku Besar (*General Ledger*) & Buku Pembantu (*Sub-Ledger*):**
   * Angka dari jurnal diposting secara berkala ke:
     * **Buku Besar (*General Ledger*):** Akun pengendali utama (misalnya: Akun Piutang Usaha #1100).
     * **Buku Pembantu (*Subsidiary Ledger*):** Rincian saldo per entitas/debitur (misalnya: Piutang PT Maju, Piutang PT Sejahtera).
4. **Laporan Keuangan (*Financial Statements*):**
   * Saldo buku besar diikhtisarkan dalam neraca saldo (*Trial Balance*), disesuaikan (*adjusting entries*), dan disajikan sebagai Laporan Posisi Keuangan (Neraca), Laporan Laba Rugi, dan Laporan Arus Kas.

---

## 3. Bedah Alur: Siklus Audit (Audit Cycle)

### Karakteristik: *Backward / Bottom-Up Verification*
Auditor eksternal menerima produk akhir berupa **Laporan Keuangan** yang dinyatakan oleh manajemen (*management assertions*). Tugas auditor adalah menguji kewajaran angka tersebut dengan menelusuri balik jejak transaksi (*audit trail*) ke dokumen bukti aslinya.

1. **Laporan Keuangan (*Financial Statement Figures*):**
   * Auditor memulai dari saldo akhir akun yang tercantum di neraca atau laba rugi (misal: Saldo Piutang Usaha per 31 Desember sebesar Rp 10.000.000.000).
2. **Buku Besar (*General Ledger*):**
   * Auditor memeriksa apakah saldo neraca sama persis dengan angka akhir pada akun pengendali buku besar (*lead schedule / trial balance agreement*).
3. **Buku Pembantu (*Sub-Ledger*):**
   * Auditor meminta daftar saldo rinci per debitur (*A/R Aging Schedule*) dan melakukan rekonsiliasi matematis:
     $$\sum \text{Sub-Ledger} = \text{Saldo Buku Besar Pengendali}$$
4. **Jurnal (*Journals*):**
   * Dari daftar rincian subledger, auditor memilih sampel transaksi individual tertentu dan menelusuri ke buku jurnal tempat transaksi tersebut dibukukan.
5. **Dokumen Pendukung (*Underlying Documents / Evidence*):**
   * Auditor memeriksa bukti fisik asli (kontrak, *purchase order*, *bill of lading*, faktur bermaterai/bertandatangan, bukti transfer bank) untuk membuktikan apakah transaksi tersebut valid, nyata terjadi, dan perhitungannya tepat.

---

## 4. Relevansi Kritis dalam Auditing 2: Arah Pengujian (*Direction of Testing*)

Dalam buku audit acuan utama (seperti *Alvin A. Arens, Randal J. Elder, Mark S. Beasley*), perbedaan arah ini menentukan **asersi apa yang sedang diuji oleh auditor**:

```
                  ┌────────────────────────────────────────────────────────┐
                  │                 ARAH PENGUJIAN AUDIT                   │
                  └────────────────────────────────────────────────────────┘

    [DOKUMEN SUMBER] ──────────────────────────────────────────▶ [LAPORAN KEUANGAN]
    (Surat Jalan / Faktur)                                       (Jurnal & Buku Besar)
                     ▲                                                    │
                     │          PENGUJIAN KELENGKAPAN                     │
                     │              (COMPLETENESS)                        │
                     └────────────────────────────────────────────────────┘
                     *Prosedur: TRACING (Menelusuri Maju)*
                     *Tujuan: Memastikan tidak ada transaksi yang TIDAK DICATAT (Understatement)*


    [DOKUMEN SUMBER] ◀────────────────────────────────────────── [LAPORAN KEUANGAN]
    (Surat Jalan / Faktur)                                       (Jurnal & Buku Besar)
                     │                                                    ▲
                     │          PENGUJIAN KETERJADIAN / KEBERADAAN        │
                     │                (OCCURRENCE / EXISTENCE)            │
                     └────────────────────────────────────────────────────┘
                     *Prosedur: VOUCHING (Menelusuri Mundur)*
                     *Tujuan: Memastikan transaksi BUKAN FIKTIF / DICATAT BERLEBIH (Overstatement)*
```

### Penjelasan Tabel Asersi:

| Aspek Pengujian | Pengujian Mundur (*Vouching*) | Pengujian Maju (*Tracing*) |
| :--- | :--- | :--- |
| **Arah Alur** | Laporan Keuangan $\rightarrow$ Jurnal $\rightarrow$ Dokumen | Dokumen $\rightarrow$ Jurnal $\rightarrow$ Laporan Keuangan |
| **Representasi Gambar** | **Siklus Audit** pada gambar | **Siklus Akuntansi** pada gambar |
| **Asersi Utama** | **Keberadaan / Keterjadian (*Existence / Occurrence*)** | **Kelengkapan (*Completeness*)** |
| **Risiko Salah Saji** | *Overstatement* (Pencatatan fiktif / laba semu) | *Understatement* (Transaksi disembunyikan / tidak dicatat) |
| **Contoh Kasus Audit 2** | Memilih sampel saldo piutang di buku besar, memeriksa apakah barang benar-benar dikirimkan (*Bill of Lading* asli ada). | Mengambil sampel dokumen pengiriman (*Bill of Lading*), memastikan semuanya telah terbit faktur dan masuk ke jurnal penjualan. |

---

## 5. Hubungan dengan Metodologi Pengujian Audit (Audit Testing Mix)

Dalam Auditing 2, siklus audit pada gambar tersebut diterapkan melalui beberapa tahapan pengujian metodologis:

1. **Uji Pengendalian (*Test of Controls - TOC*):**
   * Menguji apakah sistem pengendalian internal perusahaan berjalan efektif saat mengonversi dokumen menjadi jurnal dan mempostingnya ke buku besar (misal: verifikasi otorisasi kredit sebelum faktur dicetak).
2. **Uji Substantif atas Transaksi (*Substantive Test of Transactions - STOT*):**
   * Menguji akurasi moneter saat transaksi individual bergerak dari dokumen ke jurnal (misal: menghitung ulang tarif harga $\times$ kuantitas pada faktur).
3. **Uji Rincian Saldo (*Test of Details of Balances - TODB*):**
   * Fokus langsung pada langkah awal siklus audit: menguji angka saldo akhir pada Laporan Keuangan/Buku Besar ke konfirmasi pihak ketiga (misalnya: konfirmasi piutang langsung ke debitur).
4. **Prosedur Analitis Substantif (*Substantive Analytical Procedures - SAP*):**
   * Membandingkan angka akun di Laporan Keuangan tahun berjalan dengan tahun sebelumnya, anggaran, atau rasio industri sebelum auditor memutuskan akun mana yang memerlukan penelusuran dokumen secara mendalam.

---

## 6. Kesimpulan

Gambar tersebut merangkum esensi tugas auditor dalam mata kuliah **Auditing 2**: 

> Akuntan bertugas merangkum bukti-bukti transaksi menjadi laporan keuangan yang terstruktur (**Sintesis / Maju**), sedangkan Auditor bertugas membongkar kembali laporan keuangan tersebut lapis demi lapis hingga ke bukti fisiknya yang paling mendasar untuk memperoleh bukti audit yang cukup dan tepat (**Analisis / Mundur / *Vouching***).