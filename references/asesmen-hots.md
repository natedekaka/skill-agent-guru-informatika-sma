# Asesmen, KKTP, Kisi-kisi, dan Soal HOTS

## KKTP (Kriteria Ketercapaian Tujuan Pembelajaran)

Tentukan sebelum menulis soal. Tiga pendekatan yang lazim:

1. **Deskripsi kriteria** — daftar kriteria + ceklis tercapai/belum.
2. **Rubrik** — skala 1–4 dengan deskriptor.
3. **Interval nilai** — rentang nilai minimum untuk "tercapai".

Contoh deskripsi kriteria (TP: menulis program dengan percabangan):

| Kriteria | Tercapai | Belum |
|---|---|---|
| Sintaks `if/elif/else` benar | semua kasus uji lolos | ada error sintaks |
| Logika sesuai kasus | keluaran benar | keluaran salah |
| Keterbacaan | nama variabel jelas, ada komentar | sulit dibaca |

## Kisi-kisi

Format tabel:

| No | TP | Materi | Indikator | Level | Bentuk | Nomor soal |
|---|---|---|---|---|---|---|
| 1 | TP-2 | percabangan | menentukan keluaran program | C3 | PG | 1–5 |
| 2 | TP-3 | perulangan | memperbaiki algoritma | C4 | PG | 6–8 |
| 3 | TP-4 | fungsi | merancang solusi | C6 | esai | 9 |

Proporsi yang aman untuk sumatif: **C1–C2 20–30%, C3–C4 40–50%, C5–C6 20–30%**.

## Ciri soal HOTS

- Memakai **stimulus**: kasus, data, potongan kode, grafik, atau skenario.
- Menuntut **analisis/evaluasi/kreasi**, bukan mengingat definisi.
- Distraktor mewakili kesalahan berpikir umum.
- Kunci tidak bisa ditebak dari pola pilihan.

Contoh stimulus singkat:

```python
total = 0
for i in range(1, 5):
    if i % 2 == 0:
        total += i
print(total)
```

Pertanyaan C4: "Jika perulangan diubah menjadi `range(1, 6)`, keluaran menjadi …" (jawab: 6).

## Kaidah penulisan soal

### Pilihan ganda

- 5 opsi A–E, homogen panjangnya.
- Satu kunci, tidak ada "semua benar".
- Hindari jebakan bahasa ("kecuali", "selalu") tanpa alasan.
- Pembahasan menjelaskan mengapa distraktor salah.

### Esai

- Gunakan kata kerja terukur ("jelaskan", "bandingkan", "rancang", "evaluasi").
- Beri bobot per butir dan rubrik.
- Batasi jawaban yang diharapkan agar penilaian konsisten.

### Soal berbasis proyek/praktik

- Sertakan lembar observasi dan rubrik produk.
- Nilai proses (perencanaan, kolaborasi) dan produk (fungsi, estetika, dokumentasi).

## Rubrik skala 4

| Skala | Makna | Deskriptor umum |
|---|---|---|
| 4 | Sangat baik | benar, lengkap, rapi, mandiri |
| 3 | Baik | benar, sedikit kekurangan |
| 2 | Cukup | sebagian benar, perlu bantuan |
| 1 | Perlu bimbingan | banyak kesalahan, bergantung bantuan |

## Analisis butir sederhana

```text
Tingkat kesukaran = jumlah benar / jumlah siswa
Daya beda = (benar kelompok atas − benar kelompok bawah) / jumlah kelompok
```

Butir dengan tingkat kesukaran 0,3–0,7 dan daya beda ≥ 0,3 umumnya layak dipakai.
Ganti butir yang terlalu mudah/sulit pada ujian berikutnya.

## Etika asesmen

- Jangan membocorkan soal sumatif.
- Jangan membandingkan siswa secara terbuka.
- Beri kesempatan remedial bagi yang belum mencapai KKTP.
- Jangan memakai nilai sebagai hukuman.
