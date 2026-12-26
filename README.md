# Web manajerial SBI Group

Contoh (prototipe) web untuk mengelola SDM, operasional cabang, dan KPI SBI Group (Samasta Boga Indonesia).

Buka: https://bintangningwang.github.io/kpisbi/

> Semua nama karyawan dan angka di dalam kode ini adalah **data contoh karangan**, bukan data SBI Group.

## Masuk

Pilih salah satu akun contoh di halaman masuk. Kata sandinya `contoh123`.

**Login ini belum mengamankan data.** Pemeriksaannya berjalan di browser. Jangan masukkan kata sandi atau data karyawan asli.

## Menu

- **Dashboard**: isinya berbeda untuk super admin, direksi, HR, kepala cabang, dan karyawan
- **Persetujuan**: cuti, tukar shift, pindah unit kerja, SoW, KPI jabatan, dokumen, dan perbaikan alat
- **SDM**: ringkasan, data karyawan (tambah, ubah, catat keluar), kehadiran, dan pindah unit kerja
- **SoW**: tugas, hasil yang diharapkan, dan batas wewenang tiap jabatan. Tugas harian mengisi checklist cabang
- **Operasional Cabang**: checklist harian beserta catatannya, dan kerusakan alat
- **KPI dan Kinerja**: KPI ditentukan manajemen dari SoW, karyawan mengisi realisasi, atasan memeriksa
- **Penilaian 360**: tampil hanya saat super admin membuka periodenya, disarankan tiap 6 bulan. Asal nilai hanya terlihat oleh direksi dan HR
- **Dokumen**: unggah dan unduh file, serta pengubah SOP menjadi tugas
- **Impor Excel**: 16 format yang bisa diunduh, diisi, lalu diimpor
- **Pengguna dan Role**: khusus super admin
- **Pengaturan**: tambah, ubah, dan hapus cabang, periode penilaian 360, serta riwayat perubahan

Rapor, laporan KPI, KPI jabatan, SoW, laporan harian cabang, data karyawan, surat pindah, lembar persetujuan, dan rekap 360 bisa diunduh sebagai PDF.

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
| `versi.txt` | Nomor versi terbaru. Samakan dengan `VERSI` di `index.html` setiap kali memperbarui |
| `assets/logo-sbi-light.svg`, `assets/logo-sbi.svg` | Logo SBI untuk layar dan PDF |
| `assets/exceljs.min.js` | ExcelJS 4.4.0 (MIT), pembuat dan pembaca file Excel |
| `assets/jspdf.umd.min.js`, `assets/jspdf.plugin.autotable.min.js` | jsPDF 4.2.1 dan jsPDF-AutoTable 5.0.9 (MIT), pembuat PDF |

`assets/instrument-sans.woff2` berasal dari website KPI sebelumnya dan tidak dipakai lagi. Versi itu masih ada di riwayat commit `600c74f`.
