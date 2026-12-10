# Praktikum Coding & Materi Teknis

## Prinsip modul praktikum

- Satu tujuan praktikum per lembar kerja.
- Ada **persiapan** (konsep singkat), **langkah**, **uji coba**, **refleksi**.
- Sertakan versi "tanpa komputer" bila lab terbatas.
- Kode contoh harus diuji; jelaskan keluaran yang diharapkan.

## Scratch (Kelas X, pemula)

Urutan aman:

1. Gerak dan tampilan (event, motion, looks).
2. Variabel dan input (ask/answer).
3. Percabangan (if-else) lewat kuis sederhana.
4. Perulangan (repeat, forever) lewat animasi.
5. Proyek mini: kuis interaktif atau cerita bercabang.

Contoh proyek: kuis matematika dengan skor dan umpan balik.

## Python dasar (Kelas X)

| Pertemuan | Materi | Latihan |
|---|---|---|
| 1 | `print`, variabel, tipe data | profil singkat |
| 2 | input, konversi tipe | kalkulator sederhana |
| 3 | percabangan | penentu nilai huruf |
| 4 | perulangan | tabel perkalian |
| 5 | gabungan | tebak angka |

## Python lanjut (Kelas XI–XII)

| Materi | Contoh |
|---|---|
| Fungsi | `hitung_rata_rata(nilai)` |
| List & dict | rekap nilai siswa dengan dict |
| Stack/queue | validasi tanda kurung, antrean loket |
| Berkas | baca/tulis CSV sederhana |
| Pengujian | `assert` pada fungsi |
| Modularisasi | pisah `main.py`, `utils.py` |

Contoh fungsi:

```python
def rata_rata(nilai):
    if not nilai:
        return 0
    return sum(nilai) / len(nilai)

assert rata_rata([80, 90, 100]) == 90
```

## SQL (Kelas XI–XII)

Urutan:

1. Konsep tabel, baris, kolom, kunci.
2. `CREATE TABLE`, `INSERT`.
3. `SELECT`, `WHERE`, `ORDER BY`.
4. `UPDATE`, `DELETE`.
5. `JOIN` dua tabel.
6. `GROUP BY` + agregat.

Contoh skema:

```sql
CREATE TABLE siswa (id INTEGER PRIMARY KEY, nama TEXT, kelas TEXT);
CREATE TABLE nilai (id INTEGER PRIMARY KEY, siswa_id INTEGER, mapel TEXT, skor INTEGER);
```

Contoh query:

```sql
SELECT s.nama, AVG(n.skor) AS rata
FROM siswa s JOIN nilai n ON s.id = n.siswa_id
GROUP BY s.nama
ORDER BY rata DESC;
```

## Spreadsheet (Kelas X)

- `SUM`, `AVERAGE`, `COUNTIF`, `SUMIF`.
- `IF`, `AND`, `OR`.
- `VLOOKUP`/`XLOOKUP`.
- Validasi data dan conditional formatting.
- Pivot table dan grafik.

## Jaringan (Kelas X–XI)

- Topologi dan perangkat (router, switch, access point).
- Alamat IP, subnet mask dasar, gateway, DNS.
- Praktik: `ping`, `ipconfig`/`ip addr`, `tracert`/`traceroute`.
- Keamanan: kata sandi kuat, autentikasi dua faktor, phishing.
- Alternatif tanpa lab: Cisco Packet Tracer atau simulator daring.

## Etika kode & kolaborasi

- Nama variabel bermakna.
- Komentar secukupnya, bukan menghias.
- Jangan menyalin kode tanpa memahami dan tanpa atribusi.
- Gunakan Git dasar pada proyek Kelas XII (opsional).
