# Portal Simulasi Skedul Pembayaran Tagihan Vendor — PT Paesa Pasindo Engineering

Aplikasi web berbasis mobile-first (*responsive*) untuk karyawan dan mitra/vendor **PT Paesa Pasindo Engineering** dalam mensimulasikan jadwal pencairan pembayaran tagihan, mengecek kepatuhan batas *cut-off* mingguan tim Account Payable (AP), menghitung estimasi pemotongan pajak (PPN & PPh), memeriksa kelengkapan dokumen fisik, serta terhubung langsung ke WhatsApp PIC Finance & AP.

---

## 📋 Ringkasan Kebijakan & Skedul Pembayaran

Pembayaran tagihan rekanan dilaksanakan **2 (dua) kali dalam seminggu**, yaitu setiap hari **SELASA** dan **KAMIS** (pukul 14.00 – 17.00 WIB).

### 1. Layanan Reguler (*2 – 3 Days Services*)
| Batch Pencairan | Batas *Cut-Off* Penerimaan Berkas (Dokumen Lengkap) | Jadwal Pencairan Dana |
| :--- | :--- | :--- |
| **Batch Selasa** | **Senin pukul 10.00 WIB** | **Selasa** (14.00 – 17.00 WIB) |
| **Batch Kamis** | **Rabu pukul 10.00 WIB** | **Kamis** (14.00 – 17.00 WIB) |

> **Catatan:** Berkas yang masuk melewati batas *cut-off* akan otomatis masuk ke siklus *cut-off* berikutnya. Untuk kontrak dengan *Term of Payment* (TOP 14 / 30 / 45 / 60 hari), pencairan dilakukan pada hari pembayaran (**Selasa** atau **Kamis**) terdekat pada atau setelah tanggal jatuh tempo.

### 2. Urgent Payment (*Same Day Services — T&C Apply*)
* **Batas *Cut-Off* Penerimaan Dokumen AP Team:** Maksimal **Pukul 15.00 WIB** pada hari kerja.
* **Jadwal Pencairan Dana:** **Hari yang sama (*Same Day Service*)** pukul 15.30 – 17.00 WIB (memerlukan persetujuan/disposisi khusus sesuai syarat dan ketentuan berlaku). Jika melewati pukul 15.00 WIB atau pada hari libur, akan diproses pada hari kerja berikutnya.

### 3. Tutup Buku & e-Bupot
* **Tutup Buku Bulanan:** Pengajuan mulai tanggal **25** ke atas berpotensi masuk periode pembukuan bulan berikutnya.
* **e-Bupot Unifikasi PPh:** Dikirimkan ke email terdaftar vendor maksimal **tanggal 15 bulan berikutnya**.

---

## 💰 Pengaturan Pajak (PPN & PPh)

Aplikasi mendukung perhitungan otomatis atas **DPP (Dasar Pengenaan Pajak)** dan status **PPN 11% (e-Faktur DJP)**:

* **PPh Pasal 23 (2%):** Jasa & Sewa Alat *(tarif 4% jika tidak memiliki NPWP)*.
* **PPh Final Pasal 4 ayat (2) Jasa Konstruksi (PP No. 9/2022):**
  * **1,75%** — Penyedia jasa dengan kualifikasi usaha kecil (atau memiliki SBU/SKK).
  * **2,65%** — Penyedia jasa dengan kualifikasi usaha menengah atau besar (selain kualifikasi kecil).
  * **4,00%** — Penyedia jasa konstruksi yang **tidak memiliki kualifikasi usaha / tidak punya SBU**.
* **PPh Final Pasal 4 ayat (2) Sewa Tanah & Bangunan:** **10%**.
* **PPh Pasal 21 Tenaga Ahli Pribadi:** **2,5%**.
* **Non-PPh (0%):** Pengadaan barang murni.

---

## 📞 Kontak Verifikasi & Helpdesk (Terhubung Langsung ke WhatsApp)

| Peran | Nama PIC | Nomor WhatsApp | Cakupan Verifikasi |
| :--- | :--- | :--- | :--- |
| **PIC AP Material** | **Ditta** | `+62 821-3640-9901` | Verifikasi tagihan pengadaan material, sparepart, BBM, pasir, batu, dan logistik fisik. |
| **PIC AP Non Material** | **Widya** | `+62 856-8600-870` | Verifikasi tagihan jasa, sewa alat berat/kendaraan, kontraktor, konsultan, dan pekerjaan non-material. |
| **PIC Finance** | **Nining** | `+62 813-8185-0330` | Konfirmasi jadwal transfer pembayaran, rekening bank rekanan, dan kliring dana. |

* **Divisi:** Finance, Accounting & Tax Division — **PT Paesa Pasindo Engineering**
* **Email Resmi:** `Accounting_Tax@paesa.co.id`
* **Loket Penyerahan Berkas:** Graha PAESA Lantai 8, Jl. TB Simatupang No. 18, Cilandak, Jakarta Selatan 12430.

---

## ✨ Fitur Utama Aplikasi

1. **Kalkulator Simulasi Tagihan Interaktif:**
   * Switch layanan **Reguler (2–3 Hari / Batch 2x Seminggu)** vs **Urgent Payment (Same Day)**.
   * *Quick preset chips* waktu penyerahan (*Hari Ini*, *Senin < 10:00*, *Rabu < 10:00*, *Urgent < 15:00*).
   * Pilihan TOP (*2–3 Hari Kerja Langsung Batch*, *TOP 14*, *30*, *45*, *60 Hari*).
   * Rincian kalkulasi DPP, PPN 11%, Bruto, Potongan PPh, dan **Net Transfer ke Rekening Vendor**.
   * *Timeline Stepper* 5 tahapan proses tagihan hingga pencairan.
2. **Checklist Mandiri Kesiapan Berkas (6 Syarat Wajib):**
   * Kwitansi/Invoice bermaterai Rp10.000,-, e-Faktur DJP (*Approval Sukses*), Salinan PO/SPK, BAST/Surat Jalan asli, Verifikasi Rekening Bank (Anti-Fraud), dan Cover Sheet Tanda Terima.
3. **Tab Kebijakan & Pusat FAQ Vendor:**
   * Ringkasan SOP skedul *cut-off*, kategori FAQ yang dapat dicari (*Skedul & Cut-off*, *Pemotongan Pajak*, *Pembayaran Parsial & Retensi*, *Ketidaksesuaian Dokumen*).
4. **Kirim Ringkasan ke WhatsApp PIC & Riwayat Lokal:**
   * Bagikan hasil simulasi langsung ke WhatsApp Mbak Ditta, Mbak Widya, atau Mbak Nining, serta simpan riwayat simulasi di perangkat (*localStorage*).
5. **Akses Lintas Perangkat (HP & Laptop):**
   * Mendukung fitur *Share Link / QR Code* agar mudah dibuka lewat browser HP karyawan maupun vendor.

---

## 🛠️ Teknologi & Struktur Proyek

* **Framework:** React 19 + TypeScript + Vite 8
* **Styling:** Tailwind CSS v4
* **Ikon:** Lucide React

```text
src/
├── App.tsx                       # Root aplikasi, routing tab, dan manajemen state simulasi
├── data/
│   ├── contacts.ts               # Data kontak PIC AP & Finance beserta helper link WhatsApp
│   └── defaultConfig.ts          # Konfigurasi identitas perusahaan, surat edaran, & checklist
├── types/
│   ├── index.ts                  # Tipe konfigurasi dokumen surat edaran & lampiran
│   └── simulator.ts              # Tipe input, hasil simulasi, milestone, dan kebijakan
├── utils/
│   └── calculator.ts             # Mesin kalkulasi jadwal cut-off, TOP, pajak, & format WhatsApp
└── components/
    ├── BottomTabBar.tsx          # Navigasi bawah untuk perangkat mobile
    ├── ChecklistModal.tsx        # Modal checklist mandiri kesiapan berkas
    ├── FinanceContactModal.tsx   # Modal daftar kontak PIC dengan tombol langsung WhatsApp
    ├── MobileTopBar.tsx          # Header aplikasi responsif
    ├── PolicyFaqSection.tsx      # Bagian FAQ interaktif beserta pencarian & filter topik
    ├── ReadMeSopView.tsx         # Modul Read Me SOP penanganan kendala pembayaran
    ├── ScheduleRuleBanner.tsx    # Banner ringkasan aturan cut-off & skedul Selasa/Kamis
    ├── ShareAppModal.tsx         # Modal bagikan tautan akses browser HP/laptop
    ├── SimulationForm.tsx        # Formulir input kalkulator simulasi
    ├── SimulationHistoryDrawer.tsx # Laci riwayat simulasi tersimpan
    └── SimulationResultCard.tsx  # Kartu hasil estimasi transfer, timeline, & rincian pajak
```

---

## 🚀 Cara Menjalankan Secara Lokal

1. Instal dependensi:
   ```bash
   npm install
   ```
2. Jalankan server pengembangan (port `3000`):
   ```bash
   npm run dev
   ```
3. Pemeriksaan tipe TypeScript & *build* produksi:
   ```bash
   npm run lint
   npm run build
   ```
