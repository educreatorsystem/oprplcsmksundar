# Sistem OPR PLC — Sekolah Menengah Kebangsaan Sundar

Pakej ini sedia diterbitkan melalui GitHub Pages.

## Cara menerbitkan

1. Ekstrak fail ZIP.
2. Muat naik `index.html`, `.nojekyll` dan folder `assets` ke bahagian utama repository GitHub. Fail `Code.gs` digunakan di Apps Script sahaja.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/(root)`, kemudian klik **Save**.
6. Tunggu sehingga pautan GitHub Pages dipaparkan.

Jangan ubah nama atau lokasi folder `assets` kerana header dan lencana sekolah menggunakan fail di dalam folder tersebut.

## Konfigurasi sistem

- Nama sekolah: **SEKOLAH MENENGAH KEBANGSAAN SUNDAR**
- Sheet ID: `15XwXniQJdz_qlVjZadf-g_6ycp8WFcCHSkTuiJIBCb0`
- Drive Folder ID: `1QyujaulrrtUiYh-Ja7qpYgnaw1MBEfhR`
- CSV rekod OPR: `gid=0`
- CSV nama guru: `gid=1130301879`
- URL Apps Script baharu telah dimasukkan ke dalam `index.html`.

> **Penting:** Semakan pada 30 Disember 2026 mendapati kedua-dua CSV boleh dicapai dan tajuk kolum sepadan, tetapi URL Apps Script masih memberikan nama sistem lama (Sistem OPR PLC SK Parit Merkom). Jangan simpan laporan sebenar sebelum menggantikan kod dan deploy versi baharu. Ujian simpan tidak dilakukan pada data sebenar.

Sistem menyemak nama sekolah, Sheet ID dan Drive ID backend sebelum operasi simpan, kemas kini atau padam yang pertama dalam setiap sesi. Ini mengelakkan penghantaran laporan kepada backend sekolah lama.

## Apps Script

Fail `Code.gs` yang lengkap disertakan. Untuk memastikan backend menggunakan konfigurasi sekolah ini:

1. Padam semua kod lama dalam projek Apps Script.
2. Salin seluruh kandungan fail `Code.gs`.
3. Jalankan fungsi `setupSistem` sekali dan benarkan akses.
4. Pilih **Deploy → Manage deployments → Edit**.
5. Pilih **New version**.
6. Tetapkan **Execute as: Me** dan **Who has access: Anyone**.
7. Klik **Deploy**.
8. Buka URL web app dan pastikan respons mengandungi nama sistem "Sistem OPR PLC SMK Sundar". Jika URL berubah, gantikan nilai API_URL dalam index.html sebelum publish GitHub.

## Pembetulan cetakan

Versi ini mengekalkan pembetulan gambar Print Preview: sistem menukar laluan gambar kepada URL mutlak, menunggu lencana dan gambar evidens selesai dimuatkan, serta memastikan gambar kekal kelihatan semasa cetakan atau simpanan PDF.

Pastikan guru yang menggunakan sistem mempunyai akses melihat gambar evidens dalam folder Google Drive sekolah. Gambar yang tidak mempunyai kebenaran akses tidak dapat dimuatkan oleh pelayar.

