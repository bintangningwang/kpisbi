# Sistem KPI SBI Group

Website untuk memantau KPI brand, cabang, divisi, karyawan, dan mitra SBI Group (Samasta Boga Indonesia).

> Semua angka, nama karyawan, dan nama mitra di dalam kode ini adalah **data contoh karangan**, bukan data SBI Group.

## Fitur

- Ringkasan kinerja: angka kunci, tren 12 bulan, skor brand, dan prioritas perbaikan
- Target dan realisasi per bulan, termasuk per cabang
- KPI pribadi: karyawan mengusulkan, atasan menyetujui dan memeriksa
- Penilaian karyawan dan masukan 360 derajat
- Rapor mitra konstruksi, supply, dan jasa lain
- Rencana perbaikan, laporan, dan tutup buku bulanan
- Dokumen PDF A4 dengan kolom tanda tangan
- Mode Siang dan Malam

## Menjalankan

Tidak perlu instalasi atau proses build. Jalankan server lokal dari folder ini:

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`. Jangan buka `index.html` langsung dengan klik ganda, karena logo di PDF bisa tidak muncul.

## Penyimpanan data

| Tempat dibuka | Data contoh | Data asli |
| --- | --- | --- |
| Claude (artifact) | Bisa | Bisa, disimpan di database artifact |
| Server lokal atau hosting lain | Bisa, hilang saat halaman dimuat ulang | Belum tersambung |

Untuk dipakai di hosting sendiri, website ini masih memerlukan database, login pengguna, dan pembatasan akses per peran di sisi server. Pilihan "Tampilan untuk" hanya menyederhanakan menu dan bukan pengaman data.

## Isi folder

| File | Isi |
| --- | --- |
| `index.html` | Seluruh tampilan, rumus, dan data contoh |
| `assets/logo-sbi.svg`, `assets/logo-sbi-light.svg` | Logo SBI |
| `assets/instrument-sans.woff2` | Font Instrument Sans (SIL Open Font License) |
| `assets/jspdf.umd.min.js` | jsPDF 4.2.1 (MIT), pembuat PDF |
| `assets/jspdf.plugin.autotable.min.js` | jsPDF-AutoTable 5.0.9 (MIT), tabel PDF |
