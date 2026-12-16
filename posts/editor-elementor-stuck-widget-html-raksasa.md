---
title: Editor Elementor stuck gara-gara satu widget HTML raksasa
description: Homepage gua stuck LOADING di Elementor, halaman lain normal. Biangnya satu widget HTML 49 ribu karakter yang isinya 9 section sekaligus.
date: 2026-12-16T10:21:00+07:00
tags: [wordpress, elementor]
cover: /img/editor-elementor-stuck.webp
coverAlt: Editor Elementor stuck LOADING
---

halaman blog gua kebuka normal di elementor. homepage sama projects stuck loading, ditunggu 2 menit juga ga gerak. gua kira elementornya rusak, ternyata isinya yang keberatan.

homepage gua total 142.757 karakter, 3,7 kali halaman terbesar berikutnya. satu widget html isinya main 49.201 karakter, 9 section dijejalin jadi satu blok. plus 18 script animasi ikut jalan di canvas editor. ya stuck lah.

gua beresin dua lapis. script animasi gua saring khusus di canvas editor, tampilan publik tetap animasi penuh. terus widget raksasanya gua pecah per section jadi 10 widget, yang terbesar tinggal 9.150 karakter. gabungannya identik persis sama aslinya, backup otomatis sebelum diubah.

html tempelan utuh itu emang cepet jadi, tapi mahal ngerawatnya. mending pecah per section dari awal. total dom-nya tetep sama sih, halaman berat ya tetep bisa lambat di editor. buat demo edit gua pakai halaman ringan aja.
