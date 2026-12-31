# Sistem KAFA — Madrasah Tarbiah Islamiah Merbau Kudung

Sistem ini ada dua bahagian:

| Bahagian | Fail | Tempat |
|---|---|---|
| Laman web | semua fail kecuali `apps-script/` | GitHub Pages |
| Pelayan & pangkalan data | `apps-script/Code.gs` | Google Apps Script + Google Sheet |

Gunakan akaun Google **kafamadrasahtarbiah@gmail.com** supaya data dan e-mel milik madrasah.

## Langkah 1 — Pelayan (Google)
1. Buka https://sheets.google.com dan cipta Sheet kosong, contohnya "KAFA MTIMK - Data".
2. Pilih **Extensions → Apps Script**.
3. Padam kod sedia ada, tampal seluruh isi `apps-script/Code.gs`, tekan **Save**.
4. **Project Settings → Time zone**: pilih `(GMT+08:00) Kuala Lumpur`.
5. Di bahagian atas editor, pilih fungsi **setup**, tekan **Run**, kemudian benarkan akses.
6. Buka **Execution log**. Catat **kata laluan sementara** bagi ID `admin`. Ia hanya dipaparkan sekali.
7. Tekan **Deploy → New deployment → Web app**:
   - Execute as: **Me**
   - Who has access: **Anyone**
8. Salin URL yang berakhir dengan `/exec`.

## Langkah 2 — Sambungkan laman kepada pelayan
Dalam `index.html`, cari `const API_URL = '';` dan letakkan URL tadi di antara tanda petik.
Di GitHub: buka `index.html` → ikon pensel → Ctrl+F `API_URL` (jika editor GitHub tidak membuka fail besar, muat turun, sunting dengan Notepad, kemudian muat naik semula).

## Langkah 3 — GitHub Pages (URL web)
1. Muat naik semua fail ke repositori GitHub.
2. **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save.**
3. Selepas beberapa minit, URL dipaparkan: `https://<nama-pengguna>.github.io/<nama-repositori>/`

GitHub Pages percuma memerlukan repositori **public**. Fail dalam repositori tidak mengandungi kata laluan atau data murid; data kekal dalam Google Sheet.

## Langkah 4 — Kali pertama log masuk
1. Log masuk sebagai `admin`, kemudian tukar kata laluan.
2. **Tetapan → Tetapan Madrasah**: isi alamat, Guru Besar, nombor pendaftaran dan bank.
3. **Tetapan → Pengguna**: tambah guru dan ibu bapa.
4. **Tetapan → Kelas KAFA**: tambah kelas, tetapkan guru kelas dan murid.
5. **Kewangan → Yuran**: semak harga (butang *Edit yuran*), kemudian *Jana Yuran Tahunan* dan pilih tahun.
6. **Pentaksiran → Perkembangan → Tetapan PCHI**: pilih subjek berkaitan.
7. **Guru → Cuti Guru → Edit kuota**: tetapkan CRK dan MC setiap guru.
8. **Jawatankuasa**: isi nama dan jawatan.
9. **Pentaksiran → Peperiksaan → Tetapan Gred**: semak huruf gred dan markah minimum.

## Apabila kod pelayan diubah
**Deploy → Manage deployments → Edit → Version: New version.** URL kekal sama.
