# RH Autocars Autonomous Ops

Sistem otomasi operasional showroom kendaraan bekas **RH Autocars Solo** berbasis **n8n (21 node)**, **Google Gemini AI**, **Google Sheets**, dan **Gmail**. Proyek ini mentransformasi pencatatan stok manual dan koordinasi kredit yang sebelumnya terpusat pada *owner* menjadi alur kerja otonom dengan penjagaan kualitas data (*Data Guard*) dan mekanisme eskalasi *Human-in-the-Loop*.

![Arsitektur To-Be](diagrams/to-be-architecture.png)

---

## Konteks Studi Kasus & Temuan Audit Awal

Pada operasional awal (*As-Is*), pengelolaan inventaris showroom masih bergantung pada spreadsheet manual dan komunikasi chat yang tersebar antara tim lapangan/salon, admin media sosial, *owner*, serta mitra bank/leasing. Hasil audit kuantitatif terhadap **32 rekaman inventaris awal** menemukan empat celah operasional utama:

| Indikator Temuan Audit | Persentase | Dampak Operasional |
| :--- | :---: | :--- |
| *Zombie listing* (`SOLD OUT` masih berstatus tayang) | **25,00%** | Calon pembeli menanyakan unit yang sudah terjual dan menurunkan kepercayaan iklan. |
| Unit `READY` belum berstatus iklan | **33,33%** | Unit siap jual tertahan tidak terpublikasi sehingga memperlambat *inventory turnover*. |
| Unit tanpa parameter harga katalog | **34,38%** | Admin/AI tidak memiliki acuan harga *cash* maupun kredit saat melayani prospek. |
| Unit terjual tanpa catatan harga terbentuk | **62,50%** | Hilangnya visibilitas realisasi margin penjualan aktual untuk evaluasi bisnis. |

> Diagram proses sebelum otomasi tersedia pada [`diagrams/as-is-process.png`](diagrams/as-is-process.png).

---

## Arsitektur Sistem (21 Node n8n + Google Gemini)

Workflow [`workflows/RH_Autocars_Autonomous_System.json`](workflows/RH_Autocars_Autonomous_System.json) terdiri atas **21 node** yang terbagi ke dalam dua sub-alur utama:

### 1. Jalur A — *Autonomous Inventory & Salon Sync* (dengan *Data Guard*)
Mengotomatiskan pembaruan status unit dari laporan teks bebas karyawan salon/lapangan:
1. **Input & Konteks Stok:** `Trigger - Laporan Salon & Penjualan` menerima laporan teks singkat, lalu `Sheets - Baca Master Stok` dan `Gabung Data Stok` memuat seluruh daftar inventaris aktif.
2. **Penalaran AI:** `AI - Inventory & Salon Parser` (didukung `Google Gemini Chat Model`) mencocokkan kendaraan berdasarkan `nopol`/merk/tahun/warna, memetakan `status_unit` baku (`BELUM SALON`, `PROSES SALON`, `READY`, `BOOKED`, `SOLD OUT`), menurunkan `status_iklan` (`TAYANG` / `TAKE DOWN`), serta menormalisasi harga.
3. **Data Guard (`IF - Validasi Unit & Harga`):** Hasil parsing (`Code - Parse JSON AI`) hanya boleh memperbarui `Sheets - Update Master Stok` (berdasarkan *primary key* `nopol`) apabila `is_valid = true` (unit ditemukan dan unit `READY` memiliki `harga_cash > 0` serta `harga_kredit > 0`). Jika gagal validasi, pembaruan ditahan dan `Gmail - Alert Validasi Gagal` dikirim ke *owner*.
4. **Sinkronisasi Iklan:** `IF - Perlu Notif Marketing?` mengirim instruksi **Upload Iklan Baru** (`READY`) atau **Take Down Iklan** (`SOLD OUT`) melalui `Gmail - Notif Tim Marketing`.

### 2. Jalur B — *Autonomous Lead Triage & B2B Credit Escalation* (dengan *Human-in-the-Loop*)
Mengotomatiskan respons prospek calon pembeli, simulasi kredit awal, pencatatan CRM, dan eskalasi prioritas:
1. **Input Prospek & Cek Stok:** `Trigger - Form Minat & Kredit` menangkap data prospek (nama, email, unit diminati, skema `Cash`/`Kredit`, DP, tenor), lalu `Sheets - Baca Stok (Jalur B)` dan `Gabung Data Stok (Jalur B)` membaca kondisi stok terkini.
2. **Penalaran & Kalkulasi AI:** `AI - Sales & Credit Advisor` (didukung `Google Gemini Chat Model1`) mengecek status unit, melakukan *Contextual Alternative Unit Matching* (1–2 unit `READY` terdekat jika incaran `SOLD OUT`/`BOOKED`/tidak ditemukan), menghitung estimasi angsuran bulanan (dengan aturan DP minimal 20% bila DP kredit < 15%), serta mengklasifikasikan `lead_score` (`HOT`, `WARM`, atau `COLD`).
3. **Logging & Respons Instan:** `Code - Parse JSON AI (Jalur B)` meneruskan output terstruktur ke `Sheets - Simpan Log CRM Prospek`, kemudian `Gmail - Respon Instan Pembeli` mengirimkan rincian simulasi/alternatif unit ke email calon pembeli.
4. **Human-in-the-Loop B2B Escalation:** `IF - Skor Prospek HOT?` menyaring prospek `HOT` dan memicu `Gmail - Alert Prospek HOT ke Owner` berisi *B2B Deal Brief* siap terus ke pihak bank/leasing rekanan.

---

## Ringkasan 4 Skenario Pengujian End-to-End (`S1`–`S4`)

| Kode | Skenario Pengujian | Jalur & Mekanisme | Hasil Verifikasi |
| :---: | :--- | :--- | :--- |
| **S1** | Pembaruan laporan unit selesai salon (`READY`) atau terjual (`SOLD OUT`) dengan harga valid | **Jalur A** (`Data Guard` Lolos) | **Lulus** — Baris `master_stok` terbarui akurat via `nopol`; email instruksi `TAYANG` / `TAKE DOWN` terkirim ke tim marketing. |
| **S2** | Laporan tidak valid (nopol tidak ditemukan atau status `READY` dengan harga `0`/kosong) | **Jalur A** (`Data Guard` Menahan) | **Lulus** — Penulisan ke Google Sheets diblokir oleh node `IF`; email *Data Guard Alert* terkirim ke admin/*owner*. |
| **S3** | Prospek serius pada unit `READY` (skema `Cash` atau `Kredit` dengan DP $\ge 15\%$) | **Jalur B** (`HOT` + *Human-in-the-Loop*) | **Lulus** — Skor `HOT` tercatat di log CRM, simulasi awal terkirim ke pembeli, dan *B2B Deal Brief* dieskalasi ke *owner*. |
| **S4** | Prospek menanyakan unit `SOLD OUT` / pertanyaan umum tanpa detail anggaran | **Jalur B** (`WARM` / `COLD` + Alternatif) | **Lulus** — AI merekomendasikan alternatif unit `READY` terdekat, mencatat log CRM, membalas pembeli, tanpa memicu alert B2B *owner*. |

---

## Struktur Repositori & Skema Data

```text
rh-autocars-autonomous-ops/
├── .gitignore
├── README.md
├── diagrams/
│   ├── as-is-process.png
│   └── to-be-architecture.png
├── schemas/
│   ├── log_crm_prospek_sample.csv
│   └── master_stok_sample.csv
└── workflows/
    └── RH_Autocars_Autonomous_System.json
```

File di folder [`schemas/`](schemas/) berisi data fiktif bebas data rahasia mitra sebagai referensi struktur kolom:
- [`schemas/master_stok_sample.csv`](schemas/master_stok_sample.csv) — contoh 13 kolom inventaris showroom (plat nomor dummy `AD 1234 XX`, dst.).
- [`schemas/log_crm_prospek_sample.csv`](schemas/log_crm_prospek_sample.csv) — contoh 12 kolom log prospek CRM yang mencakup skenario `HOT`, `WARM`, dan `COLD`.

---

## Panduan Instalasi & Import di n8n

1. **Siapkan Google Spreadsheet:**
   - Buat Google Sheet baru dengan dua tab: `master_stok` dan `log_crm_prospek` (gunakan struktur kolom pada folder `schemas/` sebagai acuan).
   - Salin Spreadsheet ID dari URL (`https://docs.google.com/spreadsheets/d/<SPREADSHEET_ID>/edit`).
2. **Import Workflow ke n8n:**
   - Buka dashboard n8n Anda, lalu pilih **Workflows → Import from File**.
   - Pilih file [`workflows/RH_Autocars_Autonomous_System.json`](workflows/RH_Autocars_Autonomous_System.json).
3. **Hubungkan Kredensial:**
   - Karena seluruh ID kredensial internal telah dibersihkan, n8n akan meminta Anda menghubungkan kredensial baru pada node terkait:
     - **Google Sheets** (`Google Sheets OAuth2 API`)
     - **Gmail** (`Gmail OAuth2`)
     - **Google Gemini** (`Google Gemini(PaLM) Api account`)
4. **Konfigurasi Spreadsheet ID & Alamat Email:**
   - Ganti placeholder `YOUR_GOOGLE_SHEET_ID` pada keempat node Google Sheets (`Sheets - Baca Master Stok`, `Sheets - Update Master Stok`, `Sheets - Baca Stok (Jalur B)`, dan `Sheets - Simpan Log CRM Prospek`) dengan ID Google Sheet Anda.
   - Ganti alamat email demo (`marketing-demo@example.com` dan `owner-demo@example.com`) pada node Gmail sesuai penerima operasional Anda.
5. **Aktifkan Workflow:**
   - Uji kedua *Form Trigger* menggunakan fitur *Execute Workflow* / *Test Form*, lalu aktifkan toggle **Active** saat siap digunakan.
