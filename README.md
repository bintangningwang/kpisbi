# Web manajerial SBI Group

Contoh (prototipe) web untuk mengelola SDM, operasional cabang, dan KPI SBI Group (Samasta Boga Indonesia).

Buka: https://bintangningwang.github.io/kpisbi/

> Semua nama karyawan dan angka di dalam kode ini adalah **data contoh karangan**, bukan data SBI Group.

## Masuk

Pilih salah satu akun contoh di halaman masuk. Kata sandinya `contoh123`.

**Login ini belum mengamankan data.** Pemeriksaannya berjalan di browser. Jangan masukkan kata sandi atau data karyawan asli.

## Menu

- **Dashboard**: isinya berbeda untuk super admin, direksi, HR, kepala cabang, dan karyawan
- **Persetujuan**: cuti, pindah unit kerja, SoW, KPI jabatan, dokumen, dan perbaikan alat
- **SDM**: ringkasan karyawan, data karyawan, dan pindah unit kerja
- **SoW**: tugas tiap jabatan, yang mengisi checklist cabang
- **Operasional Cabang**: checklist harian, kerusakan alat, dan komplain
- **KPI dan Kinerja**: KPI ditentukan manajemen dari SoW, karyawan mengisi realisasi, atasan memeriksa
- **Penilaian 360**: atasan, rekan, bawahan, dan diri sendiri
- **Dokumen**: daftar dokumen dan pengubah SOP menjadi tugas
- **Impor Excel**: 16 format yang bisa diunduh, diisi, lalu diimpor
- **Pengguna dan Role**: khusus super admin
- **Pengaturan**: cabang, alur persetujuan, dan riwayat perubahan

## Penyimpanan data

Belum ada. Semua perubahan hilang saat halaman dimuat ulang. Versi asli memerlukan database, login, dan pemeriksaan hak akses di server, misalnya PHP dan MySQL di hosting.

## Menjalankan di komputer

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Isi folder

| File | Isi |
| --- | --- |
| `index.html` | Seluruh tampilan, aturan, dan data contoh |
| `assets/logo-sbi-light.svg` | Logo SBI |
| `assets/exceljs.min.js` | ExcelJS 4.4.0 (MIT), pembuat dan pembaca file Excel |

File lain di `assets/` berasal dari website KPI versi sebelumnya dan tidak dipakai lagi. Versi itu masih ada di riwayat commit `600c74f`.
