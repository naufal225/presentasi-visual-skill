# Contoh kerja: "UUD 1945: Konstitusi yang Terus Hidup"

Tugas kelompok Pendidikan Pancasila (TI 1C, PNJ). 15 slide inti + referensi, penutup, latihan soal = 18 slide. Contoh ini menunjukkan jalannya skill dari bahan awal sampai hasil akhir. **Baca file ini saja dulu.** Gambar dan file lain dibuka hanya bila perlu (lihat "Cara membaca hemat" di bawah).

## Urutan berkas

| Tahap | Berkas | Isi | Ukuran baca |
| --- | --- | --- | --- |
| 1. Contoh awal | `01a/01b/01c-contoh-awal-*.jpg` | Lembar kontak 3 PPT Canva kelompok lain di kelas yang sama (halaman dengan nama/NIM disembunyikan) | 1 gambar per deck |
| 2. Rancangan | `02-rancangan.md` | Panduan desain global + rancangan per slide + lampiran fakta dan sumber | ~7 ribu token, baca per bagian |
| 3. Draf v1 | `03-draf-v1.jpg` | Build pertama, setia pada rancangan tapi datar | 1 gambar |
| 4. Hasil akhir | `04-final.jpg`, `04-final/index.html` | Deck final (frontend-slides) dan kodenya | gambar 1; HTML ~1.950 baris, jangan dibaca penuh |

## 1. Contoh awal: apa yang dipelajari dari PPT kelompok lain

Ketiganya dibuat di Canva, 12–19 slide. Polanya:

- **Kel. 1 (navy + abu, serif):** rapi dan konsisten, tapi isi berupa paragraf panjang di kotak; foto dekoratif tidak menjelaskan apa pun; dua slide hanya video.
- **Kel. 2 (merah marun):** banyak foto, beberapa diagram panah sederhana (slide 13). Teks kecil di atas foto, kontras rendah; judul hampir seragam sehingga tidak ada penanda bagian.
- **Kel. 3 (merah-putih):** 6 poin paragraf per slide, teks sangat kecil, satu judul dipakai di 3–5 slide berturut-turut. Ilustrasi stok tidak berhubungan dengan isi.

Kesimpulan yang dibawa ke rancangan:
1. Hindari merah-putih generik; pilih tema "dokumen negara" (navy, emas, putih tulang, merah bata hemat).
2. Tiap slide punya **satu visual yang menjelaskan** (timeline, piramida, diagram lembaga), bukan foto hiasan.
3. Batas teks jelas (50–90 kata, maksimal 5 poin), detail pindah ke speaker notes.
4. Ada penanda posisi bagian (01 Konstitusi / 02 Dinamika / 03 Amandemen) dan footer sumber di tiap slide.

## 2. Rancangan (`02-rancangan.md`)

Struktur yang patut ditiru:
- **Panduan desain global**: tabel palet hex + kegunaan, font dan ukuran minimum, aturan teks, pola layout (teks kiri 55–60%, visual kanan 40–45%), aturan visual (satu visual utama, ikon satu gaya, foto duotone navy, animasi hanya di tabel/timeline), tabel alur slide yang dipetakan ke bagian RPS.
- **Per slide**: Tujuan · Teks di slide · Layout dan visual · Speaker notes. Contoh visual penjelas yang ditulis cukup detail untuk digambar:
  - Slide 3: dua lingkaran, "Konstitusi" (tertulis + tidak tertulis) memuat "UUD" berwarna emas; contoh tidak tertulis di luar lingkaran kecil.
  - Slide 4: piramida hierarki peraturan, puncak emas.
  - Slide 5: timeline 4 blok, **lebar sama** (periode RIS hanya 8 bulan), durasi ditulis di blok, blok "berlaku sekarang" emas; tabel di bawahnya.
  - Slide 12: diagram lembaga sebelum (MPR di puncak) vs sesudah (sejajar).
  - Slide 13: prosedur Pasal 37 sebagai 4 langkah bertingkat, langkah terlarang (bentuk NKRI) merah.
- **Lampiran**: catatan fakta (perbedaan antar sumber, klaim yang belum terverifikasi), slide tambahan (referensi, latihan soal), daftar sumber dengan kegunaannya.

Yang belum ada di proyek ini dan sekarang diwajibkan skill: diskusi visual eksplisit dengan user (Fase 3). Di proyek ini visual langsung ditulis di rancangan tanpa sesi diskusi terpisah, sehingga koreksi baru datang setelah draf jadi.

## 3. Draf v1 (`03-draf-v1.jpg`)

Build langsung dari rancangan. Struktur dan isi sudah benar, tapi:
- Tipografi dan komposisi datar, banyak ruang kosong di bawah.
- Visual penjelas masih kotak dan tabel polos; tidak ada ilustrasi.
- Tidak ada navigasi bagian yang menonjol, tidak ada interaksi.
- Data kelompok masih placeholder (`Kelompok [isi]`).

Pelajaran: rancangan yang baik menghasilkan isi yang benar, tetapi **langkah style (pratinjau + sistem desain) yang membuat hasilnya bernilai**. Jangan berhenti di draf yang hanya menyalin rancangan.

## 4. Hasil akhir (`04-final.jpg`, `04-final/`)

Dibangun ulang dengan frontend-slides di gaya yang sama, lalu dipoles:
- **Sistem desain**: token `:root` (navy `#14213D`, emas `#C9A227`, kertas `#F7F3E8`, bata `#B23A48`, tinta `#2B2B2B`); Playfair Display untuk judul, Pinyon Script untuk kata pengantar judul, Source Serif 4 untuk isi, Libre Franklin untuk label.
- **Chrome otomatis**: strip atas berisi identitas kelas, pil bagian aktif, nomor slide; footer sumber dari `data-src` tiap slide.
- **Ilustrasi SVG** satu gaya (timbangan, palu, gedung, gulungan, gembok) yang dipakai ulang lewat `<template>`.
- **Visual penjelas jadi interaktif**: baris tabel dan timeline muncul per klik (`.step`), palu berayun setelah semua langkah tampil.
- **Fitur belajar**: slide latihan soal dengan kunci yang bisa dibuka dan tombol lompat ke slide materi.
- **Mode edit** di browser (tekan E), tersimpan di `localStorage`. Bug yang pernah muncul: editan slide lain hilang setelah halaman dibuka ulang (perbaikan ada di commit terakhir). Uji ini saat verifikasi.
- **Print CSS** menampilkan semua langkah dalam keadaan akhir sehingga ekspor PDF lengkap.
- Revisi terakhir dari user: isi nama dan NIM di cover, tambah slide penutup "Sekian, Terima Kasih", rapikan kesimpulan.

### Peta kode `04-final/index.html` (baca per bagian dengan grep/offset)

| Baris kira-kira | Bagian |
| --- | --- |
| 16 | THEME TOKENS |
| 51 | FIXED 16:9 STAGE |
| 198 | SLIDE CHROME (strip bagian, nomor, footer sumber) |
| 263 | REVEAL ANIMATIONS (`.r`, `.step`) |
| 287 | ILUSTRASI SVG dari `<template>` |
| 366 | SHARED COMPONENTS |
| 431–762 | CSS per slide (SLIDE 1 … SLIDE 17) |
| 801 | PRINT |
| 1648 | SLIDE PRESENTATION CONTROLLER |
| 1845 | INLINE EDITOR |

Cari dengan pola `/* === <NAMA BAGIAN>` untuk melompat. Jangan menyalin isi slide ke deck lain, ambil polanya saja.

## Cara membaca hemat

1. File ini cukup untuk memahami arah. Berhenti di sini kalau tugasnya mirip.
2. Butuh contoh tulisan rancangan → baca bagian "Panduan desain global" dan 1–2 slide dari `02-rancangan.md`, bukan seluruh file.
3. Butuh rasa visual → buka `04-final.jpg` (dan `03-draf-v1.jpg` bila ingin melihat beda draf vs final). Model tanpa kemampuan gambar: lewati, deskripsi di atas sudah cukup.
4. Butuh pola kode tertentu → grep bagian di tabel peta kode, baca maksimal ~100 baris.
