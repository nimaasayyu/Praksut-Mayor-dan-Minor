# Plotting KKH

Aplikasi satu file HTML untuk memplot Kerangka Kontrol Horizontal, titik detail, dan garis kontur.

## Fitur
- Input koordinat: ketik, tempel dari spreadsheet, atau unggah Excel/CSV
- Tahapan gambar: layout, grid bantu, plot titik, final, sambung
- Kontur mayor (biru) dan minor (merah), lengkap dengan tutorial gambar manual
- Ekspor gambar/PDF, HTML interaktif, CSV, dan proyek JSON

## Cara pakai
Buka `index.html` di browser. Perlu internet untuk memuat pustaka Excel dari cdnjs.

Panduan: [penggunaan](docs/PANDUAN.md) dan [gambar kontur manual](docs/KONTUR-MANUAL.md).

## Publikasi dengan GitHub Pages
1. Buat repositori baru, lalu unggah seluruh isi folder ini.
2. Buka **Settings → Pages**.
3. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.

## Keterbatasan di luar Claude
- Impor dari foto/screenshot tidak berfungsi.
- Sinkronisasi antarperangkat tidak aktif; data hanya tersimpan di browser.

## Struktur
```
index.html     aplikasi
contoh/        data contoh (CSV)
docs/          panduan
.github/       template laporan bug
```

## Lisensi
MIT, lihat [LICENSE](LICENSE).
