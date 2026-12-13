---
title: "Nano is for babies"
author: Ahmad
pubDatetime: 2026-12-12T04:06:31Z
slug: "vim-guide"
featured: false
draft: false
tags:
  - vim
  - vim-motion
  - vim-esensial
  - vim-shortcut
description: "Stop relying on arrow keys. Here are the essential Vim motions and shortcuts you need to understand to edit text at the speed of thought."
---

# Vim: text editor dari tahun 1991

Vim dibuat pada tahun 1991. Umurnya lebih tua dari banyak programmer yang sekarang memakainya, dan sampai hari ini masih dipakai di mana-mana. Kenapa worth it buat belajar Vim? Kenapa tidak pakai IDE seperti VS Code atau JetBrains, atau editor sederhana seperti Notepad dan nano?

Jawabannya ada empat:

- **Vim motion**: kamu berpindah dan mengedit teks cuma dari keyboard, tanpa mouse dan tanpa arrow keys.
- **Macro recording**: rekam serangkaian edit sekali, lalu putar ulang ratusan kali.
- **Terminal friendly**: buka server lewat SSH, edit file config langsung di terminal, tanpa GUI.
- **Ringan**: terbuka dalam sekejap, bahkan di laptop atau server yang spesifikasinya pas-pasan.

Artikel ini bukan daftar semua shortcut Vim. Isinya cuma yang paling esensial untuk pemula, dengan urutan yang masuk akal supaya kamu tidak kewalahan.

## Cara buka dan keluar Vim

Ini dulu, karena hampir semua pemula pernah terjebak di sini.

| Ketik             | Artinya                                  |
| ----------------- | ---------------------------------------- |
| `vim namafile`    | buka (atau buat) file bernama `namafile` |
| `Esc`, lalu `:q!` | keluar **tanpa** menyimpan               |
| `Esc`, lalu `:wq` | simpan, lalu keluar                      |

Kalau suatu saat kamu merasa terjebak, tenang: tekan `Esc` beberapa kali, ketik `:q!`, lalu `Enter`.

## 4 mode dalam Vim

Ini konsep yang paling membedakan Vim dari editor lain. Satu tombol bisa punya fungsi berbeda tergantung kamu sedang ada di mode apa.

### Normal mode

Mode default saat Vim dibuka. Di sini keyboard **bukan** untuk mengetik huruf, tapi untuk memberi perintah: berpindah kursor, menghapus, copy, paste, undo, dan sebagainya. Kamu akan menghabiskan sebagian besar waktu di mode ini.

### Insert mode

Mode untuk mengetik teks, seperti editor biasa. Masuk dengan `i`, keluar dengan `Esc`.

### Visual mode

Mode untuk memilih (block) karakter, kata, atau baris, lalu melakukan sesuatu terhadap pilihan itu.

### Command-line mode

Mode untuk perintah yang diawali `:`, seperti menyimpan file, keluar, search and replace, bahkan bisa dikombinasikan dengan regex.

> Aturan emasnya: kalau bingung sedang ada di mode apa, tekan `Esc` untuk kembali ke normal mode.

## Navigation (normal mode)

Lupakan arrow keys. Tangan kamu tetap di _home row_, jadi tidak perlu bolak-balik ke mouse atau tombol panah.

| Key | Fungsi   |
| --- | -------- |
| `h` | ke kiri  |
| `j` | ke bawah |
| `k` | ke atas  |
| `l` | ke kanan |

Awalnya terasa aneh, tapi setelah beberapa hari tanganmu akan hafal sendiri.

### Lompat per kata

Menekan `l` berkali-kali itu lambat. Lompat per kata jauh lebih cepat.

Huruf kecil (`w`, `b`, `e`) menganggap tanda baca sebagai pemisah kata, sedangkan huruf besar (`W`, `B`, `E`) hanya menganggap **spasi** sebagai pemisah.

| Key | Fungsi                                                   |
| --- | -------------------------------------------------------- |
| `w` | maju ke awal kata berikutnya (berhenti di tanda baca)    |
| `W` | maju ke awal kata berikutnya (hanya berhenti di spasi)   |
| `b` | mundur ke awal kata sebelumnya (berhenti di tanda baca)  |
| `B` | mundur ke awal kata sebelumnya (hanya berhenti di spasi) |
| `e` | maju ke akhir kata (berhenti di tanda baca)              |
| `E` | maju ke akhir kata (hanya berhenti di spasi)             |

Contoh: pada teks `user.name@mail.com`, menekan `w` berkali-kali akan berhenti di `user`, `.`, `name`, `@`, dan seterusnya. Sedangkan `W` langsung melompati seluruh `user.name@mail.com`.

### Lompat dalam file

| Key        | Fungsi                                       |
| ---------- | -------------------------------------------- |
| `gg`       | ke baris paling atas                         |
| `G`        | ke baris paling bawah                        |
| `{`        | lompat ke paragraf (baris kosong) sebelumnya |
| `}`        | lompat ke paragraf (baris kosong) berikutnya |
| `Ctrl + d` | scroll setengah halaman ke bawah             |
| `Ctrl + u` | scroll setengah halaman ke atas              |

## Masuk ke insert mode

Sekarang kamu bisa berpindah-pindah, saatnya mengetik. Jangan cuma pakai `i`, ada beberapa cara masuk insert mode tergantung posisi yang kamu mau:

| Key   | Fungsi                                |
| ----- | ------------------------------------- |
| `i`   | insert sebelum kursor                 |
| `a`   | insert setelah kursor                 |
| `I`   | insert di awal baris                  |
| `A`   | insert di akhir baris                 |
| `o`   | buat baris baru di bawah, lalu insert |
| `O`   | buat baris baru di atas, lalu insert  |
| `Esc` | kembali ke normal mode                |

Setelah masuk insert mode, kamu bisa mengetik apa pun seperti biasa. Kalau `Esc` terasa jauh, banyak orang me-remap `Caps Lock` jadi `Esc`, atau memakai `Ctrl + [` sebagai alternatif.

## Count: angka + perintah

Ini konsep yang bikin Vim terasa cepat. Hampir semua perintah bisa diberi **angka di depannya**, dan angka ini namanya **count**. Fungsinya mengulang perintah sebanyak angka tersebut.

Ketik angkanya langsung diikuti perintahnya, **tanpa spasi**:

| Ketik | Artinya          |
| ----- | ---------------- |
| `j`   | turun 1 baris    |
| `10j` | turun 10 baris   |
| `5k`  | naik 5 baris     |
| `3w`  | maju 3 kata      |
| `5x`  | hapus 5 karakter |
| `3dd` | hapus 3 baris    |
| `2p`  | paste 2 kali     |

Jadi daripada menekan `j` sepuluh kali, cukup `10j`. Polanya:

`[count]` + `perintah`

Count juga bisa digabung dengan **operator + motion** (dibahas di bagian berikutnya). Contoh: `d3w` artinya delete (`d`) sebanyak 3 kata (`3w`), hasilnya sama dengan `3dw`.

> **Tips:** sambil membaca bagian-bagian di bawah, biasakan menambahkan angka di depan setiap perintah.

## Edit text (normal mode)

Di Vim, perintah edit itu seperti kalimat: **operator + motion**. Misalnya `d` (delete) + `w` (word) = hapus satu kata.

### Istilah dasar

Vim punya istilah sendiri yang sedikit berbeda dari editor lain. Kenali dulu supaya tabel di bawah tidak membingungkan:

| Istilah Vim | Istilah umum                 | Key      |
| ----------- | ---------------------------- | -------- |
| **yank**    | copy                         | `y`      |
| **delete**  | cut                          | `d`, `x` |
| **put**     | paste                        | `p`, `P` |
| **change**  | hapus lalu langsung mengetik | `c`      |
| **visual**  | seleksi / block teks         | `v`, `V` |

Yang paling sering bikin bingung: **delete di Vim itu sebenarnya cut**. Teks yang kamu hapus tidak hilang begitu saja, tapi disimpan dulu, lalu bisa kamu paste dengan `p`.

### Perintah edit

| Key        | Fungsi                                         |
| ---------- | ---------------------------------------------- |
| `x`        | hapus satu karakter                            |
| `dd`       | hapus (cut) satu baris                         |
| `dw`       | hapus satu kata                                |
| `yy`       | copy (yank) satu baris                         |
| `yw`       | copy satu kata                                 |
| `p`        | paste setelah kursor                           |
| `P`        | paste sebelum kursor                           |
| `u`        | undo                                           |
| `Ctrl + r` | redo                                           |
| `.`        | ulangi perintah terakhir                       |
| `r`        | ganti satu karakter                            |
| `cw`       | ganti satu kata (hapus lalu masuk insert mode) |
| `cc`       | ganti satu baris                               |

Contoh memindahkan baris: tekan `dd` untuk menghapus satu baris, pindah ke baris lain dengan `j` atau `k`, lalu tekan `p`. Baris tadi muncul di sana.

**Latihan:** coba `3dd`, `d3w`, dan `2yy` dengan teks apa saja, lalu tekan `u` kalau salah.

## Register: tempat penyimpanan teks

Pada contoh pemindahan baris tadi, ke mana teks pergi setelah `dd` dan sebelum `p`? Jawabannya: ke **register**.

Setiap kali kamu melakukan yank, delete, atau change (termasuk lewat visual mode), teksnya disimpan di register. Anggap saja register itu seperti clipboard, tapi jumlahnya banyak dan masing-masing punya nama.

Alurnya:

1. Pilih teks (lewat visual mode `v` / `V`, atau lewat motion seperti `yw`)
2. Jalankan `y` (yank), `d` (delete), atau `c` (change)
3. Teks masuk ke register
4. Keluarkan dengan `p` (put)

### Cara memilih register

Register dipanggil dengan tanda kutip ganda `"` diikuti nama register, **sebelum** perintahnya:

`"` + `nama register` + `perintah`

| Ketik  | Artinya                                                                   |
| ------ | ------------------------------------------------------------------------- |
| `"ayy` | yank satu baris, simpan ke register `a`                                   |
| `"ap`  | paste isi register `a`                                                    |
| `"add` | delete satu baris, simpan ke register `a`                                 |
| `"Ayy` | yank satu baris, **tambahkan** ke isi register `a` (huruf besar = append) |

### Jenis-jenis register

| Register    | Isi / fungsi                                                                                                                    |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `""`        | **Unnamed register.** Default. Menyimpan hasil yank/delete terakhir. Inilah yang dipakai `p` kalau kamu tidak menyebut register |
| `"0`        | Menyimpan hasil **yank terakhir saja**. Tidak tertimpa oleh delete                                                              |
| `"1` - `"9` | Riwayat delete terakhir (delete satu baris atau lebih)                                                                          |
| `"-`        | Delete kecil (kurang dari satu baris), misalnya hasil `x` atau `dw`                                                             |
| `"a` - `"z` | Register bernama, bebas kamu pakai sendiri                                                                                      |
| `"+`        | Clipboard sistem (untuk copy-paste dari/ke aplikasi lain)                                                                       |
| `"_`        | **Black hole.** Apa pun yang dikirim ke sini langsung hilang, tidak disimpan                                                    |

Lihat semua isi register dengan mengetik `:registers` (atau `:reg`).

### Masalah klasik: yank tertimpa delete

Kamu yank satu kata, lalu menghapus kata lain untuk diganti. Saat `p`, yang muncul malah kata yang baru dihapus, bukan yang kamu yank. Itu terjadi karena `d` menimpa unnamed register.

Ada dua solusi:

- Paste dari register yank: `"0p`
- Hapus tanpa menyimpan: `"_dw` (delete lewat black hole), jadi yank kamu tetap aman

### Copy-paste dari/ke luar Vim

Secara default, `y` hanya menyalin ke register Vim, bukan ke clipboard sistem. Untuk berinteraksi dengan aplikasi lain:

| Ketik | Artinya                     |
| ----- | --------------------------- |
| `"+y` | yank ke clipboard sistem    |
| `"+p` | paste dari clipboard sistem |

Kalau tidak jalan, Vim kamu mungkin tidak dikompilasi dengan dukungan clipboard. Cek dengan `vim --version | grep clipboard` dan cari `+clipboard`. Di Neovim, tambahkan `set clipboard=unnamedplus` di config supaya `y` dan `p` langsung memakai clipboard sistem.

### Visual mode dan register

Visual mode hanyalah cara memilih teks. Setelah memilih, `y`, `d`, atau `c` bekerja seperti biasa dan hasilnya masuk ke register.

Ada satu jebakan: kalau kamu memilih teks dengan visual mode lalu menekan `p`, teks yang terpilih akan **diganti** dengan isi register. Teks yang tergantikan itu sendiri masuk ke unnamed register, jadi isinya berubah. Kalau mau paste berkali-kali ke beberapa pilihan, pakai `"0p` atau simpan dulu ke register bernama.

> Untuk pemula, yang benar-benar perlu dihafal cuma `"0p`, `"+y`, `"+p`, dan `"_d`. Sisanya cukup dibaca sebagai referensi.

## Text objects: ini yang bikin Vim terasa sakti

Text object dibentuk dari **operator + `i`/`a` + objek**:

- `i` = _inner_, hanya isinya
- `a` = _around_, isi **beserta** pembungkusnya (kutip, kurung, dll)

| Key   | Fungsi                                                   |
| ----- | -------------------------------------------------------- |
| `ciw` | ganti kata di bawah kursor                               |
| `di"` | hapus isi di dalam tanda kutip                           |
| `da"` | hapus tanda kutip beserta isinya                         |
| `ci(` | ganti isi di dalam kurung                                |
| `yi{` | copy isi di dalam kurung kurawal `{}` (misal isi fungsi) |
| `vi{` | pilih (visual) isi di dalam kurung kurawal `{}`          |
| `yap` | copy satu paragraf                                       |

Contoh: kursor ada di tengah `"halo dunia"`, tekan `ci"`. Isi kutipnya terhapus dan kamu langsung masuk insert mode, siap mengetik yang baru. Tanpa memilih, tanpa menghapus manual.

> **Catatan:** kalau kamu memakai Neovim dengan plugin treesitter-textobjects, ada juga `yaf` (copy satu fungsi utuh), `vaf` (pilih satu fungsi utuh), dan `yac` (copy satu class). Ini bukan bawaan Vim, jadi tidak akan jalan di instalasi default.

## Visual mode

| Key | Fungsi             |
| --- | ------------------ |
| `v` | pilih per karakter |
| `V` | pilih per baris    |

Gerakkan kursor dengan `hjkl`, `w`, `b`, dan motion lainnya untuk memperluas pilihan. Setelah memilih, tekan `d` untuk hapus, `y` untuk copy, `c` untuk ganti, atau `>` untuk indent.

## Search

| Key     | Fungsi                              |
| ------- | ----------------------------------- |
| `/kata` | cari `kata` ke bawah                |
| `?kata` | cari `kata` ke atas                 |
| `n`     | hasil berikutnya                    |
| `N`     | hasil sebelumnya                    |
| `*`     | cari kata yang sedang ada di kursor |

Setelah mengetik `/kata` lalu `Enter`, tekan `n` berulang kali untuk berpindah antar hasil.

## Command-line mode

Masuk dengan menekan `:` di normal mode.

| Command           | Fungsi                                         |
| ----------------- | ---------------------------------------------- |
| `:w`              | simpan file                                    |
| `:q`              | keluar                                         |
| `:wq` atau `ZZ`   | simpan lalu keluar                             |
| `:q!`             | keluar tanpa menyimpan                         |
| `:e namafile`     | buka file                                      |
| `:%s/lama/baru/g` | ganti semua "lama" jadi "baru" di seluruh file |
| `:set number`     | tampilkan nomor baris                          |

## Macro recording

Fitur ini salah satu alasan utama orang bertahan di Vim.

1. Tekan `qa` untuk mulai merekam ke register `a`
2. Lakukan serangkaian edit
3. Tekan `q` untuk berhenti merekam
4. Tekan `@a` untuk memutar ulang, atau `10@a` untuk mengulang 10 kali

Cocok untuk pekerjaan repetitif, misalnya mengubah format 100 baris sekaligus.

Nyambung dengan bagian register: hasil rekaman macro disimpan di register `a`. Jadi macro itu sebenarnya teks biasa di register, dan itulah kenapa bisa diputar dengan `@a`.

## 10 shortcut yang wajib hafal dulu

Kalau semua tabel di atas terasa banyak, mulai dari sepuluh ini saja:

| Key           | Fungsi                        |
| ------------- | ----------------------------- |
| `hjkl`        | berpindah kursor              |
| `w` / `b`     | maju / mundur per kata        |
| `i` / `Esc`   | masuk insert / kembali normal |
| `dd`          | hapus satu baris              |
| `yy` / `p`    | copy satu baris / paste       |
| `u`           | undo                          |
| `ciw`         | ganti kata di bawah kursor    |
| `/kata` / `n` | cari / hasil berikutnya       |
| `:wq` / `:q!` | simpan keluar / keluar paksa  |

## Latihan 7 hari

Lebih efektif latihan sedikit tapi rutin daripada langsung menghafal semuanya.

| Hari | Fokus                                                 |
| ---- | ----------------------------------------------------- |
| 1-2  | `hjkl`, `i`, `Esc`, `:wq`. Jangan sentuh arrow keys   |
| 3    | `w`, `b`, `e`, `gg`, `G`                              |
| 4    | `dd`, `yy`, `p`, `u`, `Ctrl + r`                      |
| 5    | Count (`5j`, `3dd`, `d3w`) dan `.`                    |
| 6    | `ciw`, `ci"`, `ci(`                                   |
| 7    | Search (`/`, `n`, `*`) dan rekam satu macro sederhana |

Register dan sisanya bisa menyusul setelah semua ini terasa natural.

## Penutup

Awalnya memang terasa lambat dan canggung. Tapi setelah muscle memory terbentuk, kamu bakal merasa mengedit teks di editor lain itu "kurang lengkap". Mulai dari yang kecil: pakai `hjkl`, `w`, `b`, `dd`, dan `ciw` selama seminggu. Sisanya akan menyusul.

Belajar Vim tetap berguna, karena konsep modal editing dan motion-nya juga tersedia di banyak tempat lain: ekstensi Vim di VS Code, plugin IdeaVim di JetBrains, bahkan di shell dan browser. Setelah terbiasa, kamu bisa pindah ke Neovim. Kalau ingin menjadikannya editor utama, langsung saja pakai distro siap pakai seperti AstroNvim, LazyVim, NvChad, atau yang lain.

Selamat mencoba, dan semoga kamu tidak pernah lagi mencari-cari cara keluar dari Vim.
