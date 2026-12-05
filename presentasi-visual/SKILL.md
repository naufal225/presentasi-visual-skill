---
name: presentasi-visual
description: Alur lengkap membuat PPT/presentasi HTML atau materi visual lain (poster, infografis, handout, lembar ringkasan) dari bahan mentah sampai siap tampil. Mengumpulkan bahan, riset dan cek fakta, lalu MENDISKUSIKAN dengan user style, warna, elemen visual, dan visual penjelas per konsep (misal diagram CPU, ilustrasi block/byte untuk file system) sebelum menulis rancangan per slide. Build memakai frontend-slides, sistem desain memakai design-system. Pakai saat user minta "buat ppt", "buat presentasi", "bikin slide", "materi presentasi", "poster/infografis materi", atau mengirim RPS/modul/catatan untuk dijadikan slide.
---

# Presentasi Visual

Skill orkestrator: bahan → riset → **diskusi visual dengan user** → rancangan per slide → sistem desain → build → verifikasi → kirim. Ikuti bahasa user (biasanya Indonesia) untuk slide, rancangan, dan pertanyaan.

## Aturan kerja (berlaku untuk model apa pun)

**Hemat token, hasil maksimal:**
- Baca berkas pendukung **hanya di fase yang membutuhkannya** (tabel di bawah). Jangan memuat semuanya di awal.
- Bahan besar (PDF, deck lama): baca daftar isi/halaman relevan dulu; ringkas ke catatan singkat lalu kerja dari catatan itu.
- Kode panjang (deck contoh, template): cari bagian dengan grep/pencarian teks, baca maksimal ~100 baris per bagian.
- Gabungkan pertanyaan ke user dalam satu giliran; jangan tanya hal yang sudah terjawab di bahan.
- Revisi dengan edit bagian, bukan menulis ulang seluruh file.

**Alat bersifat opsional, ganti dengan yang tersedia:**
- *Pertanyaan terstruktur*: pakai alat tanya pilihan ganda bila ada; kalau tidak, satu pesan dengan pertanyaan bernomor dan opsi a/b/c.
- *Melihat gambar*: bila model tidak bisa membaca gambar, pakai deskripsi teks di `examples/uud-1945/README.md` dan minta user mendeskripsikan gambar miliknya.
- *Browser/screenshot*: alat browser apa pun; kalau tidak ada, Chrome/Edge headless (`--screenshot`, `--print-to-pdf`); kalau tidak bisa juga, minta user membuka file dan melaporkan.
- *Skill pendamping* `frontend-slides` dan `design-system` biasanya ada di folder skill yang sama (`../frontend-slides/`, `../design-system/`). Bila tidak ada, pakai `references/build-fallback.md`.

**Mutu:** visual harus menjelaskan, bukan menghias · visual diputuskan bersama user · rancangan disetujui sebelum kode · fakta bersumber, yang belum terverifikasi ditandai · satu sistem desain untuk seluruh deck.

## Contoh acuan

`examples/uud-1945/README.md` menunjukkan seluruh perjalanan satu proyek nyata: PPT Canva kelompok lain (titik awal) → rancangan → draf v1 → hasil akhir. **Baca sekali di awal Fase 3** bila ini proyek pertama di sesi ini; sisanya (gambar, rancangan penuh, HTML) hanya dibuka bila perlu, sesuai panduan "Cara membaca hemat" di sana.

## Fase 0: Jenis keluaran

| Keluaran | Jalur |
| --- | --- |
| Presentasi (HTML 16:9, bisa ekspor PDF) | Fase 1–8 |
| Konversi .pptx lama | Ekstrak isi (`../frontend-slides/scripts/extract-pptx.py`), lalu Fase 2 |
| Perbaikan deck HTML yang ada | Baca strukturnya, jalankan Fase 3 hanya untuk slide yang diubah, lalu Fase 6–7 |
| Poster, infografis, handout A4, lembar ringkasan | Fase 1–5 sama; build sebagai halaman berukuran tetap, render PDF |

## Fase 1: Bahan dan konteks

Baca bahan yang diberikan (RPS, modul, PDF, catatan, PPT lama, logo, gambar). Lalu tanyakan sekaligus yang belum jelas (`references/question-bank.md` bagian A): tujuan dan audiens, durasi/jumlah slide, kepadatan (**speaker-led** atau **reading-first**), identitas wajib (kelompok, anggota, NIM, logo, mata kuliah), batasan teknis (perangkat tampil, offline, perlu PDF/.pptx).

Bila ada PPT contoh (kelompok lain/dosen), lihat sekilas dan tulis 3–4 poin: yang ditiru, yang dihindari. Contoh analisis seperti ini ada di bagian 1 `examples/uud-1945/README.md`.

## Fase 2: Riset dan cek fakta

- Petakan bahan ke struktur wajib (misal bagian RPS).
- Cari sumber bila bahan kurang atau meragukan; utamakan sumber resmi/akademik.
- Catat: perbedaan antar sumber, klaim belum terverifikasi, tambahan yang tidak ada di bahan user.
- Aset gambar berlisensi jelas → `assets/` + `assets/CREDITS.txt` (file, deskripsi, URL, lisensi).

## Fase 3: Diskusi visual dengan user (WAJIB)

Selalu beri usulan konkret + alasan, user yang memutuskan. Pertanyaan siap pakai: `references/question-bank.md` bagian B–D.

**3.1 Style dan warna**
- Ada referensi identitas (logo, template resmi, situs brand)? → ekstrak warna/font/logo mengikuti `../design-system/SKILL.md` (bagian Workflow langkah 1–3 saja), konfirmasi ke user. Jangan mengarang warna brand.
- Tidak ada → usulkan 2–3 arah style: nama, suasana, palet 4–5 hex + kegunaan, pasangan font, satu ciri grafis. Contoh: kenegaraan → "dokumen negara"; komputer → "blueprint teknis".
- Tanyakan: arah style, terang/gelap, warna wajib/dilarang, formalitas.
- Lalu buat 3 pratinjau slide judul (prosedur Phase 2 `../frontend-slides/SKILL.md`) dengan palet yang disepakati; user memilih atau minta campuran. Untuk hemat: pratinjau cukup satu slide, tanpa isi lain.

**3.2 Elemen visual umum** — jenis visual (foto, ikon satu gaya, ilustrasi SVG, grafik, video), perlakuan foto, tingkat animasi, navigasi (strip bagian, nomor, footer sumber), interaksi (buka jawaban, lompat slide, mode edit).

**3.3 Visual penjelas per konsep** (inti skill)
1. Daftar konsep inti (biasanya satu per slide isi).
2. Cocokkan dengan pola di `references/visual-explainers.md`, usulkan **satu visual utama** per konsep dalam tabel:

   | Slide | Konsep | Usulan visual | Kenapa membantu | Detail |
   | --- | --- | --- | --- | --- |
   | 4 | Cara kerja CPU | Diagram blok CU, ALU, register, cache, bus ke RAM + panah fetch→decode→execute bernomor | Alur data terlihat, bukan hanya nama komponen | Tinggi |
   | 7 | Mini file system | Pita block bernomor (512 B), satu block di-zoom jadi byte; inode menunjuk ke block | Ukuran dan alamat jadi konkret | Sedang |

3. Minta persetujuan per kelompok slide, dan tanyakan konsep mana yang paling membingungkan audiens → visual paling detail, muncul bertahap, atau dipecah 2 slide.
4. Catat keputusan final untuk rancangan. Jika user bilang "terserah", tetap tulis pilihanmu di rancangan agar bisa dikoreksi.

## Fase 4: Rancangan per slide

Tulis `Rancangan <Judul> (<N> Slide).md` dengan `templates/rancangan-template.md`: panduan desain global (palet, font, aturan teks, layout, aturan visual, arti warna, alur slide) · per slide (Tujuan, Teks, Layout dan visual, **Visual penjelas**, Speaker notes) · lampiran (catatan fakta, slide tambahan, sumber).

Batas teks: speaker-led 15–40 kata, ≤3 poin; reading-first 50–90 kata, ≤5 poin; teks isi tidak di bawah 18 pt (≈24 px di stage 1920×1080). Minta persetujuan user, revisi sampai setuju.

## Fase 5: Kunci sistem desain

Terjemahkan keputusan Fase 3 menjadi token `:root` (warna, font, radius, garis, bayangan) dan komponen ulang (kartu poin, strip bagian, kotak definisi, tabel, label diagram, callout, footer sumber). Tawarkan dokumen design system/brand book A4 (`../design-system/SKILL.md`, Output 1–2) bila user ingin dipakai ulang; jangan dibuat tanpa diminta.

## Fase 6: Build

**Presentasi:** ikuti Phase 3 `../frontend-slides/SKILL.md` (baca `html-template.md`, `viewport-base.css` penuh, `animation-patterns.md` seperlunya; untuk bold template hanya `design.md` template terpilih). Tambahan wajib:
- `<section class="slide" data-title=".." data-src="..">`; sumber tampil di footer.
- Visual penjelas sebagai SVG inline/HTML-CSS, label ≥ 20 px; ilustrasi berulang dijadikan `<template>` yang dipakai ulang.
- Diagram proses/tabel/timeline muncul bertahap (`.step` per klik); print CSS menampilkan semua langkah.
- Mode edit inline, simpan per slide di `localStorage`; editan slide lain tidak boleh hilang setelah dibuka ulang.
- Gambar lokal pakai path relatif.

Hindari jebakan draf v1 di contoh: deck yang hanya menyalin rancangan ke kotak polos. Terapkan sistem desain penuh sejak build pertama.

**Materi lain:** satu HTML berukuran halaman (`@page { size: A4; margin: 0 }` atau ukuran poster), token yang sama, render PDF dengan Chrome/Edge headless.

## Fase 7: Verifikasi

Render tiap slide (screenshot 1280×720 + satu viewport ponsel, atau print-to-PDF lalu lihat halamannya). Cek: tidak ada overflow/tumpang tindih/scroll · visual penjelas sesuai rancangan (label, panah, warna) · fakta cocok dengan sumber · tidak ada teks internal (nama template, "preview") · kontras teks di atas foto · mode edit dan langkah bertahap berfungsi. Perbaiki lalu ulangi. Laporkan apa yang dicek dan yang tidak bisa dicek.

## Fase 8: Kirim

Hapus folder pratinjau. Ringkas: lokasi file, jumlah slide, style, navigasi (panah/spasi, E untuk edit), cara ganti warna di `:root`. Tawarkan ekspor PDF (`../frontend-slides/scripts/export-pdf.sh` atau print-to-PDF headless), deploy (GitHub Pages bila folder sudah repo, atau `../frontend-slides/scripts/deploy.sh`), dan dokumen design system. Commit/push hanya bila diminta. Sebutkan poin catatan fakta yang masih perlu dicek user.

## Berkas pendukung

| Berkas | Kapan dibaca |
| --- | --- |
| `references/question-bank.md` | Fase 1 dan 3 |
| `references/visual-explainers.md` | Fase 3.3 (dan Fase 6 bila butuh detail pola) |
| `templates/rancangan-template.md` | Fase 4 |
| `references/build-fallback.md` | Fase 6, hanya bila `frontend-slides` tidak tersedia |
| `examples/uud-1945/README.md` | Sekali di awal Fase 3; berkas lain di folder itu hanya sesuai kebutuhan |
| `../frontend-slides/SKILL.md` | Fase 3.1 (pratinjau), 6, 8 |
| `../design-system/SKILL.md` | Fase 3.1 (ekstraksi brand), 5 |
