# Sistem OPR PLC — SMK Sundar (Kemas Kini Header & Mata Pelajaran)

## Kandungan
- `index.html`: sistem OPR PLC penuh seperti asal, dengan perubahan header dan senarai mata pelajaran.
- `assets/header-sekolah.webp`: gambar sekolah yang diberikan, digunakan untuk header responsif.
- `assets/logo-placeholder.svg`: ikon sekolah **sementara** dan **bukan lencana rasmi** jika logo asal tiada.

## Perubahan
1. Aset lama `assets/header-opr-plc.png` tidak lagi digunakan. Header kini menggunakan `assets/header-sekolah.webp` dengan susun atur desktop dan telefon.
2. Enam mata pelajaran baharu ditambah tanpa pendua: Geografi, Pendidikan Moral, Kesusasteraan Melayu Komunikatif, Katering dan Penyajian, Asas Sains Komputer, Perniagaan.
3. Mata pelajaran asal dikekalkan (termasuk Bahasa Arab dan Muzik). Label PJPK dipanjangkan kepada `Pendidikan Jasmani dan Kesihatan (PJPK)` tetapi nilai rekod asal tidak diubah.
4. Sambungan Google Sheet dan Apps Script asal tidak diubah.

## Cara menerbitkan di GitHub Pages
1. Ekstrak ZIP.
2. Muat naik `index.html` dan **folder `assets`** (berserta kandungannya) ke root repo.
3. Jika ada lencana rasmi sekolah, tambahkan fail `assets/logo-sekolah.png` untuk menggantikan ikon sementara. Jangan tukar nama fail.
4. Dalam Settings → Pages, pilih Deploy from a branch dan folder root, kemudian simpan.

**Nota:** Capaian kepada rekod OPR, guru dan gambar masih bergantung pada URL Google Sheets/Apps Script, akses penerbitan dan tetapan kebenaran yang dikonfigurasikan sebelum ini. Penyambungan backend tidak diuji dari fail tempatan.
