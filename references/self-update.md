# Protokol Pembaruan Mandiri

## Kapan memperbarui

- Ada regulasi atau edaran baru Kemendikdasmen/dinas.
- Ada versi baru e-Rapor atau format impor berubah.
- Ada perubahan struktur kurikulum atau CP.
- Guru memberi umpan balik bahwa materi kurang tepat.
- Ada teknologi baru relevan (mis. kebijakan penggunaan AI generatif di sekolah).

## Prosedur

```text
1. Kumpulkan sumber resmi (tautan + tanggal akses).
2. Tentukan berkas yang terdampak.
3. Ubah isi; tandai bagian lama sebagai "digantikan oleh".
4. Perbarui "Terakhir diverifikasi" pada berkas.
5. Catat di CHANGELOG.md: versi, tanggal, ringkasan, sumber.
6. Naikkan versi:
   - patch: perbaikan salah ketik/tautan
   - minor: tambahan materi/kebijakan
   - major: perubahan struktur besar
7. Minta guru meninjau hasil sebelum dipakai resmi.
```

## Format entri CHANGELOG

```markdown
## [1.1.0] — 2026-12-11
### Ditambahkan
- ...
### Diubah
- ...
### Sumber
- ...
```

## Aturan kejujuran

- Jangan menulis "terbaru" tanpa tanggal verifikasi.
- Jangan menghapus jejak kebijakan lama yang masih dipakai sekolah.
- Jangan mengklaim telah memverifikasi daring bila tidak.
- Bila sumber bertentangan, tulis keduanya dan minta konfirmasi pengawas.

## Perintah pemicu

Contoh kalimat guru:

- "Update skill ini dengan aturan e-Rapor tahun ajaran 2026/2027."
- "Tambahkan bagian etika penggunaan AI generatif untuk siswa SMA."
- "Revisi bagian kokurikuler (dahulu P5) sesuai panduan terbaru; tandai yang belum pasti."

Agen wajib merespons dengan: berkas yang diubah, ringkasan perubahan, sumber, dan status verifikasi.
