---
title: Memecah form jadi beberapa bagian bisa menghapus data diam-diam
description: Satu form profil dipecah per bagian, dan menyimpan satu bagian malah menimpa bagian lain.
date: 2026-12-22
tags: [laravel, form, debugging]
draft: true
---

## Memecah Form Jadi Beberapa Bagian Bisa Menghapus Data Diam-Diam

Waktu memecah form jadi beberapa bagian, gua dapat sebuah pelajaran penting soal desain controller. Masalahnya kelihatan sepele di awal, tapi ternyata efek sampingnya bisa sampai menghapus data secara diam-diam.

Awal mulanya ada pada controller update profil lama. Controller ini dirancang dengan anggapan bahwa semua field selalu dikirim setiap kali ada pengiriman data. Desain seperti ini mungkin awalnya berjalan biasa saja. Namun, masalah fatal langsung muncul setelah form profil tersebut dipecah per bagian.

Ketika form sudah dipecah dan user menyimpan salah satu bagian saja, field dari bagian lain tentu tidak ikut terkirim. Karena controller lama menganggap semua field selalu dikirim, data yang absen itu malah diproses secara keliru. Efeknya, menyimpan satu bagian justru menimpa tautan tambahan dengan array kosong dan menimpa nomor WA dengan null. Data tautan dan kontak yang sebelumnya ada malah hilang tanpa disadari. Selain itu, urusan validasi juga kena imbasnya karena username jadi wajib di semua bagian, padahal bagian yang sedang disimpan belum tentu bagian username.

Untuk membereskan masalah tersebut, ada dua langkah perbaikan yang gua lakukan:

Pertama, tiap bagian sekarang punya method simpan sendiri di controller. Dengan memisahkan method ini, controller tidak lagi memaksa semua field harus ada dalam satu kali simpan, dan tiap bagian hanya mengurus datanya masing-masing.

Kedua, gua menyiapkan test isolasi. Keberadaan test isolasi ini penting banget untuk memastikan secara pasti bahwa menyimpan satu bagian tidak akan mengubah data di bagian lain.

Pelajaran dari kasus ini cukup jelas buat gua: saat form dipecah menjadi beberapa bagian, controller lama yang menganggap semua field selalu dikirim tidak boleh dibiarkan begitu saja. Logika penyimpanannya harus disesuaikan agar data yang tidak sedang diedit tidak terhapus diam-diam.
