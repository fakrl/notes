---
title: Memecah form jadi beberapa bagian bisa menghapus data diam-diam
description: Satu form profil dipecah per bagian, dan menyimpan satu bagian malah menimpa bagian lain.
date: 2026-12-19
tags: [laravel, form, debugging]
draft: true
---

## Memecah form jadi beberapa bagian bisa menghapus data diam-diam

Gua mau cerita soal pelajaran desain controller waktu memecah form update profil. Awalnya, form ini ada dalam satu kesatuan, lalu dipecah jadi beberapa bagian terpisah. Tujuannya sederhana, tapi ternyata perubahan ini memicu masalah yang cukup fatal.

Penyebab utamanya ada di backend: controller update profil yang lama menganggap semua field selalu dikirim setiap kali request masuk. Selama form masih utuh, asumsi ini tidak menimbulkan masalah karena seluruh field memang dikirim bersamaan.

Masalah baru kelihatan setelah form resmi dipecah per bagian. Begitu mencoba menyimpan satu bagian saja, controller tetap memproses semua field yang tidak ada di request tersebut. Akibatnya, menyimpan satu bagian malah menimpa tautan tambahan dengan array kosong dan nomor WA dengan null. Data yang sebelumnya sudah ada hilang diam-diam hanya karena user menyimpan bagian yang berbeda.

Selain data yang tertimpa, validasinya juga ikut bermasalah. Karena controller lama menganggap semua field harus selalu ada, username juga jadi wajib di semua bagian form, termasuk di bagian yang sebenarnya tidak menampilkan field username sama sekali.

## Cara perbaikan

Untuk membereskan masalah ini, alur penyimpanan data harus dirombak agar tidak lagi bergantung pada asumsi lama:

1. Tiap bagian dibuatkan method simpan sendiri di controller. Dengan begitu, request dari satu bagian hanya memproses data yang relevan untuk bagian tersebut dan tidak mengutak-atik field lain.
2. Dibuat test isolasi yang memastikan menyimpan satu bagian tidak mengubah bagian lain. 

Lewat test isolasi ini, gua bisa memastikan kalau tautan tambahan, nomor WA, dan data lainnya tetap aman saat user memperbarui bagian profil tertentu. Memecah tampilan form di frontend memang wajib dibarengi dengan pemisahan method simpan di controller biar tidak ada data yang terhapus tanpa disadari.
