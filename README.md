# Skill Agent Guru Informatika SMA

**Asisten AI untuk guru Informatika SMA — dari modul ajar, praktikum coding, soal HOTS, sampai deskripsi e-Rapor.**

`skill-agent-guru-informatika-sma` adalah skill reusable untuk **OpenCode, Claude Code, Codex, dan agent AI lain yang membaca `SKILL.md` + folder `references`**. Skill ini dirancang khusus untuk jenjang **SMA (Sekolah Menengah Atas)**, bukan SMK, dan mencakup Kelas X (Fase E) serta Kelas XI–XII (Fase F).

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Skill format](https://img.shields.io/badge/Skill-SKILL.md-blue.svg)](#struktur-repo)
[![Jenjang](https://img.shields.io/badge/Jenjang-SMA-orange.svg)](#peta-materi)
[![Versi](https://img.shields.io/badge/Versi-1.1.0-purple.svg)](CHANGELOG.md)

---

## Kenapa skill ini?

Guru Informatika SMA mengajar tiga tingkat sekaligus dengan beban administrasi yang berat: modul ajar, LKPD, kisi-kisi, soal HOTS, rubrik, deskripsi e-Rapor, kegiatan kokurikuler (Projek Penguatan Profil Lulusan), pembinaan OSN, dan pengelolaan lab. Skill ini membantu menyusun semuanya dengan cepat, konsisten, dan sesuai kerangka Kurikulum Merdeka.

Yang membedakannya:

- **Spesifik SMA** — tidak mencampur materi kejuruan SMK.
- **Tiga tingkat** — Fase E (Kelas X) dan Fase F (Kelas XI–XII).
- **Praktis** — template siap copy-paste ke Word/Google Docs.
- **Jujur soal kebijakan** — nomor regulasi yang belum pasti ditandai `[PERLU VERIFIKASI]`, tidak dikarang.
- **Bisa diperbarui** — ada protokol self-update dan changelog.
- **Aman** — tidak meminta data pribadi siswa; semua contoh nilai fiktif.

---

## Fitur

### Perangkat pembelajaran
- Modul ajar lengkap (informasi umum, komponen inti, lampiran).
- ATP dan TP terukur.
- LKPD, bahan bacaan, glosarium, rubrik.

### Praktikum & coding
- Scratch dan Python (dasar–lanjut).
- SQL: `SELECT`, `JOIN`, `GROUP BY`.
- Spreadsheet: rumus, validasi, pivot, grafik.
- Jaringan dasar dan simulasi.

### Asesmen
- KKTP, kisi-kisi, kartu soal.
- Soal HOTS dengan stimulus dan pembahasan.
- Rubrik skala 4 dan analisis butir sederhana.

### e-Rapor Kemendikdasmen
- Rumusan deskripsi capaian yang positif, spesifik, dan berbasis bukti.
- Template rekap nilai generik.
- Panduan alur pengisian (dengan catatan verifikasi versi).

### Kokurikuler dan OSN
- Rancangan kegiatan kokurikuler/Projek Penguatan Profil Lulusan: tujuan, aktivitas, asesmen.
- Pemetaan delapan dimensi Profil Lulusan dan rubrik sesuai fase.
- Tema SMA yang berlaku, contoh proyek Informatika, dan alokasi waktu referensi.
- Rutinitas pembinaan OSN/Bebras.

### Lab dan diferensiasi
- SOP lab, tata tertib, troubleshooting ringan.
- Remedial dan pengayaan.
- Alternatif saat lab/internet terbatas.

---

## Istilah terbaru: P5 menjadi kegiatan kokurikuler

**P5 sudah digantikan.** Nama resmi yang dipakai sekarang adalah **kegiatan kokurikuler** untuk mencapai **delapan dimensi Profil Lulusan**; projeknya disebut **Projek Penguatan Profil Lulusan**. Istilah P5 (Projek Penguatan Profil Pelajar Pancasila) dipertahankan di skill ini hanya sebagai istilah lama agar guru tidak bingung saat membaca dokumen lama.

Delapan dimensi Profil Lulusan: keimanan dan ketakwaan terhadap Tuhan YME, kewargaan, penalaran kritis, kreativitas, kolaborasi, kemandirian, kesehatan, dan komunikasi.

Tema untuk SMA/MA: Gaya Hidup Berkelanjutan, Kearifan Lokal, Bhinneka Tunggal Ika, Bangunlah Jiwa dan Raganya, Suara Demokrasi, Rekayasa dan Teknologi, serta Kewirausahaan. **Kebekerjaan hanya untuk SMK.**

Sumber resmi:

- [Panduan Kokurikuler PAUD, Dikdas, dan Menengah (BSKAP, 2025)](https://repositori.kemendikdasmen.go.id/33287/)
- [Mengenal Projek Penguatan Profil Lulusan](https://pusatinformasi.rumahpendidikan.kemendikdasmen.go.id/hc/id/articles/52478129813913-Mengenal-Projek-Penguatan-Profil-Lulusan)
- [Komponen Kegiatan Kokurikuler](https://pusatinformasi.rumahpendidikan.kemendikdasmen.go.id/hc/id/articles/52478141443993-Komponen-Kegiatan-Kokurikuler)
- [Tema Projek Berdasarkan Jenjang](https://pusatinformasi.rumahpendidikan.kemendikdasmen.go.id/hc/id/articles/52478140758425-Tema-Projek-Berdasarkan-Jenjang)

---

## Instalasi cepat

### Prasyarat
- Git
- Salah satu agent: OpenCode, Claude Code, atau Codex
- Linux, macOS, atau WSL

### 1. Clone repo

```bash
git clone https://github.com/natedekaka/skill-agent-guru-informatika-sma.git
cd skill-agent-guru-informatika-sma
```

### 2. Pasang skill

```bash
chmod +x install.sh
./install.sh
```

Default: symlink ke:

```text
~/.agents/skills/skill-agent-guru-informatika-sma
```

Installer **tidak menimpa atau menghapus** file/folder/symlink yang sudah ada.

### 3. Reload dan pakai

**OpenCode:**

```text
/reload
```

atau mulai sesi baru. Lalu ketik contoh:

```text
@skill-agent-guru-informatika-sma
Buat modul ajar Informatika SMA Kelas X tentang berpikir komputasional,
model Problem-Based Learning, alokasi 2 pertemuan, lengkap dengan LKPD dan rubrik.
```

**Claude Code / Codex / agent lain:** mulai sesi baru atau reload skills. Jika harness belum membaca direktori skills otomatis, arahkan agent ke `SKILL.md`.

---

## Instalasi ke semua agent

```bash
./install.sh --all
```

Menambahkan symlink (bila target belum ada) ke:

```text
~/.agents/skills/skill-agent-guru-informatika-sma
~/.claude/skills/skill-agent-guru-informatika-sma
~/.codex/skills/skill-agent-guru-informatika-sma
~/.config/opencode/skills/skill-agent-guru-informatika-sma
```

### Custom target

```bash
SKILL_INSTALL_DIR="$PWD/.opencode/skills/skill-agent-guru-informatika-sma" ./install.sh
```

```bash
SKILL_INSTALL_DIR="$HOME/.claude/skills/skill-agent-guru-informatika-sma" ./install.sh
```

### Manual (tanpa installer)

```bash
mkdir -p ~/.agents/skills/skill-agent-guru-informatika-sma
cp SKILL.md ~/.agents/skills/skill-agent-guru-informatika-sma/
cp -R references ~/.agents/skills/skill-agent-guru-informatika-sma/
```

### Memperbarui

```bash
cd skill-agent-guru-informatika-sma
git pull
./install.sh
```

Karena memakai symlink, perubahan repo biasanya langsung terlihat setelah reload. Jika memasang dengan copy, salin ulang.

### Mencopot

Hapus **symlink**-nya saja, bukan repo:

```bash
rm ~/.agents/skills/skill-agent-guru-informatika-sma
```

Pastikan target memang symlink milik repo ini sebelum menghapus.

---

## Contoh prompt

### Modul ajar

```text
@skill-agent-guru-informatika-sma Buat modul ajar Kelas XI (Fase F) tentang fungsi
dan modularisasi Python. Model PjBL, 3 pertemuan × 2 JP, siswa sudah paham list.
Sertakan LKPD, rubrik, dan soal formatif.
```

### Soal HOTS

```text
@skill-agent-guru-informatika-sma Buat 10 soal pilihan ganda HOTS tentang SQL JOIN
untuk Kelas XI, dengan stimulus tabel, kunci, pembahasan, dan kisi-kisi C4–C6.
```

### Deskripsi e-Rapor

```text
@skill-agent-guru-informatika-sma Susun deskripsi capaian e-Rapor untuk siswa dengan
nilai kuat di analisis data dan lemah di jaringan. Gunakan inisial saja, bahasa baku,
1–3 kalimat.
```

### Kegiatan kokurikuler

```text
@skill-agent-guru-informatika-sma Rancang kegiatan kokurikuler (Projek Penguatan Profil
Lulusan; dahulu P5) tema Rekayasa dan Teknologi: website profil UMKM sekitar sekolah.
5 pekan, kelas X, tim 4 orang. Petakan dimensi Profil Lulusan, susun tujuan–aktivitas–
asesmen, dan sertakan rubrik.
```

### Pembaruan skill

```text
@skill-agent-guru-informatika-sma Update skill ini dengan ketentuan e-Rapor tahun
ajaran terbaru. Tandai bagian yang belum bisa diverifikasi dan catat di CHANGELOG.
```

---

## Peta materi

### Fase E — Kelas X (wajib)
Berpikir Komputasional · TIK · Sistem Komputer · Jaringan Komputer dan Internet · Analisis Data · Algoritma dan Pemrograman · Dampak Sosial Informatika · Praktik Lintas Bidang.

### Fase F — Kelas XI–XII (pilihan)
Pendalaman BK, TIK, SK, JKI, AD (termasuk pengantar AI), AP (struktur data, fungsi), DSI (UU ITE, UU PDP, etika AI), dan PLB (proyek perangkat lunak/web + portofolio).

---

## Struktur repo

```text
skill-agent-guru-informatika-sma/
├── SKILL.md                        # instruksi utama skill
├── references/
│   ├── kurikulum-sma.md            # fase, elemen, CP, ATP, istilah
│   ├── modul-ajar.md               # anatomi modul, model pembelajaran, diferensiasi
│   ├── asesmen-hots.md             # KKTP, kisi-kisi, soal HOTS, rubrik
│   ├── e-rapor.md                  # deskripsi capaian, alur e-Rapor, etika data
│   ├── praktikum-coding.md         # Scratch, Python, SQL, spreadsheet, jaringan
│   ├── kokurikuler-osn.md          # kegiatan kokurikuler/Projek Penguatan Profil Lulusan, OSN/Bebras
│   ├── lab-dan-remedial.md         # SOP lab, troubleshooting, remedial, pengayaan
│   ├── kebijakan-terkini.md        # watchlist kebijakan + sumber resmi
│   ├── output-template.md          # template siap pakai
│   └── self-update.md              # prosedur pembaruan skill
├── install.sh                      # installer symlink aman
├── CHANGELOG.md                    # riwayat versi
├── README.md                       # panduan ini
├── LICENSE                         # MIT
└── .gitignore
```

---

## Batas dan verifikasi

Skill ini membantu menyusun **draf profesional**, bukan dokumen resmi final.

- Nomor regulasi dan versi e-Rapor dapat berubah; selalu cek sumber resmi.
- Istilah P5 sudah digantikan oleh kegiatan kokurikuler; jangan memakai P5 sebagai nama resmi terbaru.
- Kebijakan yang belum terverifikasi ditandai `[PERLU VERIFIKASI]`.
- Guru tetap wajib meninjau, menyesuaikan dengan sekolah, dan memvalidasi ke pengawas/dinas.
- Soal dan materi yang dihasilkan perlu diperiksa kebenaran teknisnya sebelum dipakai.
- Jangan gunakan untuk memalsukan dokumen, data siswa, atau nilai.

Sumber resmi utama: [kemdikdasmen.go.id](https://www.kemdikdasmen.go.id), [Pusat Informasi Rumah Pendidikan](https://pusatinformasi.rumahpendidikan.kemendikdasmen.go.id), [Repositori Kemendikdasmen](https://repositori.kemendikdasmen.go.id), [kurikulum.kemdikbud.go.id](https://kurikulum.kemdikbud.go.id), [erapor.kemdikbud.go.id](https://erapor.kemdikbud.go.id).

---

## Kontribusi

Pull request kecil dan terfokus. Sertakan:

- alasan perubahan;
- sumber resmi bila menyentuh kebijakan;
- contoh sebelum/sesudah bila mengubah template.

Jangan commit data siswa, kredensial, atau dokumen berhak cipta.

---

## Lisensi

[MIT](LICENSE). Copyright © 2026 [natedekaka](https://github.com/natedekaka).
