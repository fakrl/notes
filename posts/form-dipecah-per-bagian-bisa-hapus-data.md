---
title: Memecah form jadi beberapa bagian bisa menghapus data diam-diam
description: Satu form profil dipecah per bagian, dan menyimpan satu bagian malah menimpa bagian lain.
date: 2027-01-02
tags: [laravel, form, debugging]
draft: true
---

## Memecah form jadi beberapa bagian bisa menghapus data diam-diam

Gua mau berbagi sedikit pelajaran soal desain controller waktu memecah form. Kejadian ini bermula dari controller update profil lama. Sejak awal dibuat, controller tersebut punya asumsi bahwa semua field akan selalu dikirim secara lengkap setiap kali ada proses penyimpanan.

Awalnya tidak ada kendala yang terlihat, sampai akhirnya form profil tersebut dipecah per bagian. Begitu form dipecah, masalah justru muncul diam-diam tanpa disadari. 

Karena controller lama tetap menganggap seluruh field selalu dikirim, menyimpan satu bagian form malah menimpa data yang ada di bagian lain. Masalah yang terjadi cukup fatal:
- Menyimpan satu bagian form langsung menimpa tautan tambahan dengan array kosong.
- Nomor WA ikut tertimpa menjadi null karena field tersebut memang tidak ada di bagian yang sedang disimpan.
- Username juga mendadak jadi wajib di semua bagian form, padahal pengguna cuma ingin memperbarui bagian tertentu saja.

Data yang terhapus atau tertimpa secara diam-diam seperti ini jelas berbahaya. Desain controller yang mengandalkan asumsi bahwa seluruh payload selalu lengkap ternyata sangat rapuh ketika alur tampilan form dipecah.

## Perbaikan pada controller

Supaya masalah ini selesai dan tidak terulang lagi, ada dua langkah perbaikan yang gua terapkan:

Pertama, tiap bagian form sekarang punya method simpan sendiri. Logika penyimpanannya dipisah secara spesifik sesuai dengan bagian yang memang sedang diproses, jadi controller tidak lagi mengutak-atik field dari bagian lain.

Kedua, gua membuat test isolasi. Keberadaan test isolasi ini penting untuk memastikan secara pasti bahwa proses menyimpan satu bagian benar-benar tidak mengubah atau merusak data di bagian lain.

Pelajaran utamanya, ketika memecah form di sisi tampilan, controller juga harus dirombak agar tidak lagi berasumsi menerima semua field sekaligus. Memisahkan method simpan untuk tiap bagian dan melindunginya dengan test isolasi adalah cara yang aman supaya data pengguna tidak hilang diam-diam.
