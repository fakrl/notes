---
title: Memecah form jadi beberapa bagian bisa menghapus data diam-diam
description: Satu form profil dipecah per bagian, dan menyimpan satu bagian malah menimpa bagian lain.
date: 2026-12-11
tags: [laravel, form, debugging]
draft: true
---

## Memecah form jadi beberapa bagian bisa menghapus data diam-diam

Gua dapet pelajaran penting soal desain controller waktu menangani form profil. Awalnya, form ini dipecah jadi beberapa bagian biar pengisiannya lebih teratur. Tapi, langkah ini justru memicu masalah yang nggak terduga: data profil bisa terhapus diam-diam tanpa disadari.

Penyebab utamanya ada di controller update profil yang lama. Controller lama itu dibangun dengan asumsi bahwa semua field form akan selalu dikirim secara lengkap setiap kali request simpan dijalankan. Waktu form masih utuh dalam satu tampilan, controller tersebut berjalan tanpa kendala.

Masalahnya, begitu form dipecah per bagian, payload yang dikirim tentu nggak lagi memuat semua field. Karena controller lama masih menganggap semua field selalu dikirim, menyimpan satu bagian akhirnya menimpa data di bagian yang lain. Efeknya, tautan tambahan langsung tertimpa dengan array kosong, dan nomor WA tertimpa dengan null. Selain masalah hilangnya data tautan tambahan dan nomor WA tersebut, username juga jadi wajib di semua bagian form. Sistem menganggap username harus selalu ada, meski bagian form yang sedang disimpan sama sekali bukan bagian username.

Untuk mengatasi masalah ini, perbaikan dilakukan pada desain controller dan pengujiannya. Sekarang, tiap bagian form punya method simpan sendiri. Controller nggak lagi dipaksa mengurus seluruh field sekaligus dalam satu fungsi yang sama. Di samping itu, dibuat juga test isolasi. Test isolasi ini memastikan bahwa proses menyimpan satu bagian benar-benar tidak mengubah data pada bagian lain.

Lewat kasus ini, gua belajar kalau perubahan form di sisi tampilan harus diikuti dengan penyesuaian arsitektur penyimpanan di backend. Memisahkan method simpan untuk tiap bagian serta memvalidasinya lewat test isolasi terbukti ampuh mencegah data hilang diam-diam.
