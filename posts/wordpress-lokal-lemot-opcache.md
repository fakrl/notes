---
title: WordPress lokal lemot? Cek OPcache dulu
description: wp-admin gua putih terus pas nyiapin proyek UAS di Laragon. Ternyata OPcache-nya mati, bukan laptop gua yang ga kuat.
date: 2026-12-16T10:20:00+07:00
tags: [wordpress, laragon, php]
cover: /img/wordpress-lokal-lemot-opcache.webp
coverAlt: WordPress lokal lemot, OPcache mati
---

kemarin gua nyiapin proyek uas wordpress di laragon. wp-admin putih terus, sekali klik nunggu belasan detik, kadang semenit. gua kira laptop gua yang udah ga kuat. ternyata bukan.

file statis kebuka 0,3 detik. yang lambat cuma request php. pas gua cek php.ini, opcache-nya mati. jadi tiap request, php ngompilasi ulang ribuan file wordpress + elementor + yoast dari nol. pantes worker apache nyangkut terus.

gua nyalain opcache, memory 256mb, realpath cache 4mb, thread apache gua turunin 64 ke 32. homepage yang tadinya 7,9 detik jadi 5,4, terus 2 detik pas cache-nya udah hangat. blog 2,3 detik, login 2,1.

pelajarannya simpel sih. ukur dulu mana yang lambat, baru tuning. jangan langsung nyalahin plugin atau laptop. oh iya backup config dulu sebelum ngutak-atik, gua simpen php.ini.bak biar bisa balikin kapan aja.
