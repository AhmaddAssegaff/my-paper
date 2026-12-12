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

# vim text editor tahun 1991

Text editor vim di buat pada tahun 1991, kenapa worth it buat belajar vim ?, kenapa gak pakai IDE seperti vscode dan jetbrains
atau Text editor lain seperti notepad dan lain-lain ?, jawabannya simple : **vim motion, macro recording, terminal friendly dan pastinya ringan.**

## 4 Mode dalam vim

### normal Mode

Mode normal itu berfungsi ketika kita ingin navigasi basicly seperti kalian sedang menggerakan kursor

### insert Mode

Mode insert itu berfungsi ketika kita ingin mengetik atau mau nulis basicly seperti mode "fokus" ketika ada sebuah tempat untuk di inputkan

### visual Mode

Mode visual itu berfungsi ketika kita ingin block sebuah karakter, atau kata, kalimat dll

### Command-Line Mode

Mode Command-line berfungsi ketika kita Untuk menyimpan file, keluar dari editor,
melakukan pencarian/penggantian (search and replace) bahkan bisa di kombinasikan dengan regex.

## Istilah dasar di Vim

Vim punya istilah sendiri yang sedikit berbeda dari editor lain. Kenali dulu supaya tabel di bawah tidak membingungkan:

| Istilah Vim | Istilah umum                 | Key      |
| ----------- | ---------------------------- | -------- |
| **yank**    | copy                         | `y`      |
| **delete**  | cut                          | `d`, `x` |
| **put**     | paste                        | `p`, `P` |
| **change**  | hapus lalu langsung mengetik | `c`      |
| **visual**  | seleksi / block teks         | `v`, `V` |

Yang paling sering bikin bingung: **delete di Vim itu sebenarnya cut**. Teks yang kamu hapus tidak hilang begitu saja,
tapi disimpan dulu, lalu bisa kamu paste dengan `p`.

## Register: "tempat penyimpanan" teks

Setiap kali kamu melakukan yank, delete, atau change (termasuk lewat visual mode), teksnya disimpan di sebuah tempat yang namanya **register**.
Anggap saja register itu seperti clipboard, tapi jumlahnya banyak dan masing-masing punya nama.

Alurnya:

1. Pilih teks (bisa lewat visual mode `v` / `V`, atau lewat motion seperti `yw`)
2. Jalankan `y` (yank), `d` (delete), atau `c` (change)
3. Teks masuk ke register
4. Keluarkan dengan `p` (put)

Contoh sederhana: tekan `dd` untuk menghapus satu baris, pindah ke baris lain, lalu tekan `p`. Baris tadi muncul di sana.
Itu artinya kamu baru saja memindahkan baris lewat register.

### Cara memilih register

Register dipanggil dengan tanda kutip ganda `"` diikuti nama register, **sebelum** perintahnya:

`"` + `nama register` + `perintah`

| Ketik  | Artinya                                                                   |
| ------ | ------------------------------------------------------------------------- |
| `"ayy` | yank satu baris, simpan ke register `a`                                   |
| `"ap`  | paste isi register `a`                                                    |
| `"add` | delete satu baris, simpan ke register `a`                                 |
| `"Ayy` | yank satu baris, **tambahkan** ke isi register `a` (huruf besar = append) |

## Rumus dasar:

Sebelum hafalan shortcut, ada satu konsep yang perlu kamu tahu dulu. Hampir semua perintah di Vim bisa diberi **angka di depannya**,
dan angka ini namanya **count**. Fungsinya mengulang perintah sebanyak angka tersebut.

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

Jadi daripada menekan `j` sepuluh kali, cukup `10j`. Begitu juga untuk perintah lain yang kamu pelajari di bawah.

Count juga bisa dipakai bersama **operator + motion** (nanti dibahas di bagian Edit text). Polanya:

`[count]` + `operator` + `motion`

Contoh: `d3w` artinya delete (`d`) sebanyak 3 kata (`3w`). Hasilnya sama dengan `3dw`.

> **Tips:** sambil membaca tabel di bawah, coba tambahkan angka di depan setiap perintah. Kebiasaan ini yang bikin Vim terasa cepat.

## Navigation (normal mode)

| Key | Fungsi   |
| --- | -------- |
| `h` | ke kiri  |
| `j` | ke bawah |
| `k` | ke atas  |
| `l` | ke kanan |

### Lompat per kata

Huruf kecil dan huruf besar punya perbedaan. Huruf kecil (`w`, `b`, `e`) menganggap tanda baca sebagai pemisah kata,
sedangkan huruf besar (`W`, `B`, `E`) hanya menganggap **spasi** sebagai pemisah.

| Key | Fungsi                                                   |
| --- | -------------------------------------------------------- |
| `w` | maju ke awal kata berikutnya (berhenti di tanda baca)    |
| `W` | maju ke awal kata berikutnya (hanya berhenti di spasi)   |
| `b` | mundur ke awal kata sebelumnya (berhenti di tanda baca)  |
| `B` | mundur ke awal kata sebelumnya (hanya berhenti di spasi) |
| `e` | maju ke akhir kata (berhenti di tanda baca)              |
| `E` | maju ke akhir kata (hanya berhenti di spasi)             |

Contoh: pada teks `user.name@mail.com`, tekan `w` berkali-kali akan berhenti di `user`, `.`, `name`, `@`,
dan seterusnya. Sedangkan `W` langsung lompat melewati seluruh `user.name@mail.com`.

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

| Key   | Fungsi                                |
| ----- | ------------------------------------- |
| `i`   | insert sebelum kursor                 |
| `a`   | insert setelah kursor                 |
| `I`   | insert di awal baris                  |
| `A`   | insert di akhir baris                 |
| `o`   | buat baris baru di bawah, lalu insert |
| `O`   | buat baris baru di atas, lalu insert  |
| `Esc` | kembali ke normal mode                |

Setelah masuk ke dalam mode insert maka kamu bisa mengetik apapun yang kamu mau.

## Edit text (normal mode)

Di Vim, perintah edit itu seperti kalimat: **operator + motion**. Misalnya `d` (delete) + `w` (word) = hapus satu kata.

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

### Pakai angka (count)

Tambahkan angka di depan perintah untuk mengulanginya:

- `3dd` hapus 3 baris
- `5j` turun 5 baris
- `2w` maju 2 kata
- `d3w` hapus 3 kata

### Text objects (ini yang bikin Vim terasa sakti)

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

Contoh: kursor ada di tengah `"halo dunia"`, tekan `ci"`, isi kutipnya terhapus dan kamu langsung bisa mengetik yang baru.

> **Catatan:** kalau kamu pakai Neovim dengan plugin treesitter-textobjects,
> ada juga `yaf` (copy satu fungsi utuh) dan `vaf` (pilih satu fungsi utuh). `yac` (copy satu class),
> Ini bukan bawaan Vim, jadi tidak akan jalan di instalasi default.

## Visual mode

| Key | Fungsi             |
| --- | ------------------ |
| `v` | pilih per karakter |
| `V` | pilih per baris    |

Setelah memilih, tekan `d` untuk hapus, `y` untuk copy, atau `>` untuk indent.

## Search

| Key     | Fungsi                              |
| ------- | ----------------------------------- |
| `/kata` | cari `kata` ke bawah                |
| `?kata` | cari `kata` ke atas                 |
| `n`     | hasil berikutnya                    |
| `N`     | hasil sebelumnya                    |
| `*`     | cari kata yang sedang ada di kursor |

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

## Penutup

Awalnya memang terasa lambat dan canggung. Tapi setelah muscle memory terbentuk,
kamu bakal merasa mengedit teks di editor lain itu "kurang lengkap".
Mulai dari yang kecil: pakai `hjkl`, `w`, `b`, `dd`, dan `cif` selama seminggu. Sisanya akan menyusul,
Belajar vim masih di perlukan pasti akan berguna, ketika sudah terbiasa dengan vim bisa pindah menggunakan neovim jika ingin menjadikan vim
sebagai text editor utama, langsung saja menggunakan distro seperti AstroNvim, lazyVim, NvChad, atau yang lain.
