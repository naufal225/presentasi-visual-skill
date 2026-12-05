---
name: presentasi-visual
description: Alur lengkap membuat PPT/presentasi HTML atau materi visual lain (poster, infografis, handout, lembar ringkasan) dari bahan mentah sampai siap tampil. Mengumpulkan bahan, riset dan cek fakta, lalu MENDISKUSIKAN dengan user style, warna, elemen visual, dan visual penjelas per konsep (misal diagram CPU, ilustrasi block/byte untuk file system) sebelum menulis rancangan per slide. Rancangan diwujudkan dengan /frontend-slides dan sistem desain dikunci dengan /design-system. Pakai saat user minta "buat ppt", "buat presentasi", "bikin slide", "materi presentasi", "poster/infografis materi", atau mengirim RPS/modul/catatan untuk dijadikan slide.
---

# Presentasi Visual

Skill orkestrator. Isinya urutan kerja yang terbukti jalan (bahan → riset → rancangan per slide → desain → build → cek → kirim), ditambah satu fase wajib: **diskusi visual dengan user**. Pembangunan slide memakai skill `frontend-slides`, penguncian identitas visual memakai skill `design-system`.

Bahasa default: ikuti bahasa user (biasanya Indonesia). Semua teks di slide, rancangan, dan pertanyaan memakai bahasa itu.

## Prinsip

1. **Visual harus menjelaskan, bukan menghias.** Tiap konsep inti punya satu visual penjelas yang membuat audiens paham lebih cepat daripada membaca teks. Dekorasi boleh, tapi sekunder.
2. **Visual ditentukan bersama user.** Claude mengusulkan, user memutuskan. Contoh di `references/visual-explainers.md` hanya titik awal, bukan keputusan.
3. **Rancangan dulu, kode belakangan.** Tidak ada HTML sebelum rancangan per slide disetujui.
4. **Fakta dicek.** Angka, tanggal, pasal, nama, dan kutipan diberi sumber. Yang belum terverifikasi ditandai, bukan disamarkan.
5. **Satu sistem desain.** Warna, font, ikon, dan pola layout dikunci sekali (token CSS) lalu dipakai konsisten.

## Fase 0: Tentukan jenis keluaran

Tanyakan atau simpulkan dari permintaan:

| Keluaran | Jalur |
| --- | --- |
| Presentasi/PPT (HTML 16:9, bisa ekspor PDF) | Fase 1–8 lengkap, build dengan `frontend-slides` |
| Konversi .pptx lama menjadi lebih visual | Ekstrak dulu (`frontend-slides` Phase 4), lalu masuk Fase 2 |
| Perbaikan deck HTML yang sudah ada | `frontend-slides` Mode C, tetap jalankan Fase 3 untuk slide yang diubah |
| Materi visual lain: poster, infografis, handout A4, lembar ringkasan | Fase 1–4 sama, Fase 5–6 memakai format halaman (A4/poster) seperti `design-system` Output 2, render PDF dengan Edge/Chrome headless |

## Fase 1: Kumpulkan bahan dan konteks

Baca semua yang user berikan sebelum bertanya: RPS/silabus, modul, PDF, catatan teman, PPT kelompok lain, gambar, logo. Untuk PDF besar, baca daftar isi dan bagian yang relevan saja.

Lalu tanyakan sekaligus (satu panggilan `AskUserQuestion`, maksimal 4 pertanyaan; sisanya di pesan yang sama). Daftar lengkap ada di `references/question-bank.md` bagian A:

- Tujuan dan audiens (kuliah/kelas, sidang, pitch, internal, seminar)
- Durasi dan jumlah slide kira-kira
- Kepadatan: **speaker-led** (sedikit teks, dibawakan lisan) atau **reading-first** (bisa dipakai belajar sendiri)
- Identitas wajib: nama kelompok/anggota/NIM, logo institusi, mata kuliah, dosen
- Batasan teknis: dipresentasikan dari laptop siapa, perlu offline, perlu PDF, perlu file .pptx asli

Kalau ada contoh PPT sebelumnya (milik kelompok lain atau dosen), lihat dan catat: apa yang bagus, apa yang harus dihindari. Sampaikan ringkas ke user.

## Fase 2: Riset dan cek fakta

- Petakan bahan ke struktur yang diminta (misal urutan bagian RPS).
- Cari sumber pendukung bila bahan kurang atau ada klaim yang meragukan. Utamakan sumber resmi/akademik.
- Buat catatan fakta: klaim yang berbeda antar sumber, yang belum terverifikasi, dan tambahan dari Claude yang tidak ada di bahan user. Ini masuk lampiran rancangan.
- Kumpulkan aset gambar dengan lisensi jelas (Wikimedia Commons, situs resmi). Simpan di `assets/` dan tulis `assets/CREDITS.txt` (nama file, deskripsi, URL, lisensi).

## Fase 3: Diskusi visual dengan user (WAJIB, jangan dilewati)

Tiga keputusan, diambil berurutan. Selalu beri usulan konkret beserta alasan, lalu biarkan user memilih atau mengubah.

### 3.1 Style dan warna

1. Cek apakah ada referensi identitas: logo kampus/perusahaan, template resmi, situs brand, PPT acuan dosen.
   - **Ada referensi** → jalankan alur `design-system` (baca `~/.claude/skills/design-system/SKILL.md`): ekstrak warna, font, logo dari referensi, konfirmasi hasil ekstraksi ke user. Jangan mengarang warna brand.
   - **Tidak ada** → usulkan 2–3 arah style yang cocok dengan topik dan audiens. Tiap arah: nama, suasana, palet 4–5 warna (hex + kegunaan), pasangan font, satu ciri grafis. Contoh: topik kenegaraan → "dokumen negara" (navy, emas, putih tulang, merah bata hemat); topik komputer → "blueprint teknis" (biru tinta, grid, mono font).
2. Tanyakan dengan `AskUserQuestion` (lihat `references/question-bank.md` bagian B): arah style, tema terang/gelap, warna yang wajib atau dilarang, tingkat formalitas.
3. Setelah user memilih, buat **3 pratinjau slide judul** mengikuti `frontend-slides` Phase 2 (simpan di `.frontend-slides/slide-previews/`, buka di browser), memakai palet yang sudah disepakati. User memilih satu atau minta campuran.

### 3.2 Elemen visual umum

Tanyakan (bagian C di bank pertanyaan) dan sepakati aturan global:

- Jenis visual yang boleh: foto (asli/sejarah/stok), ikon (outline/filled, satu gaya), ilustrasi SVG, diagram, grafik data, video
- Perlakuan foto: duotone/overlay agar teks terbaca, hitam-putih, bingkai
- Animasi: tidak ada / fade per poin hanya di slide tabel dan timeline / lebih ekspresif
- Navigasi: strip penanda posisi bagian, nomor slide, footer sumber
- Interaksi (deck HTML): klik untuk membuka jawaban, lompat antar slide, mode edit

### 3.3 Visual penjelas per konsep (inti skill ini)

1. Daftar konsep inti dari bahan (biasanya 1 konsep utama per slide isi).
2. Untuk tiap konsep, cocokkan dengan pola di `references/visual-explainers.md` dan usulkan **satu visual penjelas utama** + alasannya + seberapa detail. Contoh bentuk usulan:

   | Slide | Konsep | Usulan visual penjelas | Kenapa membantu | Detail |
   | --- | --- | --- | --- | --- |
   | 4 | Cara kerja CPU | Diagram blok CPU: CU, ALU, register, cache, bus ke RAM, dengan panah siklus fetch-decode-execute bernomor | Audiens melihat alur data, bukan hanya nama komponen | Tinggi: label tiap blok + 1 kalimat fungsi |
   | 7 | Mini file system | Pita block bernomor (tiap block 512 byte), satu block di-zoom jadi deretan byte; inode menunjuk ke block | Ukuran dan alamat jadi konkret | Sedang |
   | 9 | Sejarah 4 konstitusi | Timeline horizontal 4 blok warna, lebar sama, durasi ditulis di blok | Urutan dan durasi terlihat sekaligus | Rendah |

3. Tanyakan ke user per kelompok slide (jangan satu per satu kalau banyak): setuju / ganti bentuk / tambah detail / kurangi. Tanyakan juga: konsep mana yang paling sering membuat audiens bingung? Konsep itu mendapat visual paling detail, bisa dipecah jadi animasi bertahap atau 2 slide.
4. Catat keputusan final. Ini yang dipakai di rancangan.

Jangan memutuskan sendiri visual penjelas tanpa konfirmasi, kecuali user eksplisit berkata "terserah kamu". Dalam kasus itu tetap tulis pilihanmu di rancangan supaya bisa dikoreksi.

## Fase 4: Tulis rancangan per slide

Buat file `Rancangan <Judul> (<N> Slide).md` di folder proyek dengan template `templates/rancangan-template.md`:

- **Panduan desain global**: palet (tabel hex + kegunaan), font dan ukuran, aturan teks (kata per slide, maksimal poin), layout dasar, aturan visual dari Fase 3.2, alur slide (tabel no, judul, bagian).
- **Per slide**: Tujuan · Teks di slide · Layout dan visual · **Visual penjelas** (hasil Fase 3.3, cukup detail untuk digambar: komponen, label, warna, arah panah, urutan munculnya) · Speaker notes.
- **Lampiran**: catatan fakta, slide tambahan (referensi, latihan soal, tanya jawab cadangan), daftar sumber.

Aturan teks default (ubah sesuai kepadatan): speaker-led 15–40 kata dan maksimal 3 poin; reading-first 50–90 kata dan maksimal 5 poin; tidak ada teks isi di bawah 18 pt (sekitar 24 px pada stage 1920×1080).

Tunjukkan rancangan ke user dan minta persetujuan. Revisi dulu sampai setuju.

## Fase 5: Kunci sistem desain

Sebelum build, terjemahkan keputusan Fase 3 menjadi token:

- Variabel CSS `:root` (warna, font, radius, ketebalan garis, bayangan).
- Komponen yang dipakai ulang: kartu poin, strip penanda bagian, kotak definisi, tabel, label diagram, callout, footer sumber.
- Bila user ingin dokumen identitas (misal untuk dipakai kelompok lain atau deck berikutnya), jalankan output `design-system`: `design/design-system.html` dan `design/brand-book-a4.pdf` berisi palet, tipografi, komponen, dan gaya ikon deck ini. Tawarkan, jangan paksa.

## Fase 6: Build

**Presentasi** → ikuti `frontend-slides` Phase 3. Baca `~/.claude/skills/frontend-slides/html-template.md`, `viewport-base.css` (sertakan penuh), dan `animation-patterns.md`. Bila style dari bold template, baca hanya `design.md` template terpilih. Tambahan dari skill ini:

- Tiap `<section class="slide">` diberi `data-title` dan `data-src` (sumber, tampil di footer).
- Visual penjelas dibuat sebagai **SVG inline atau HTML/CSS**, bukan gambar raster, agar tajam dan bisa diedit. Label diagram tetap ≥ 20 px.
- Animasi bertahap (`.reveal` dengan delay atau klik) dipakai untuk diagram proses yang perlu dijelaskan langkah demi langkah.
- Mode edit inline disertakan; simpan editan per slide di `localStorage` dan pastikan editan slide lain tidak hilang saat dibuka ulang.
- Gambar dari `assets/` dengan path relatif.

**Materi visual lain** → satu file HTML berukuran halaman (A4 `@page { size: A4; margin: 0 }` atau ukuran poster), token yang sama, lalu render PDF dengan Edge/Chrome headless seperti di `design-system`.

## Fase 7: Verifikasi

Buka di browser (Chrome DevTools MCP atau Claude in Chrome) dan cek tiap slide:

- Screenshot di 1280×720 dan satu viewport ponsel: tidak ada teks keluar kartu, panel bertumpuk, atau scroll.
- Visual penjelas sesuai rancangan: label lengkap, panah benar, warna sesuai legenda.
- Fakta di slide cocok dengan rancangan dan sumber.
- Tidak ada teks internal (nama template, "preview", catatan proses) di slide.
- Kontras teks di atas foto cukup.

Perbaiki lalu ulangi sampai bersih. Laporkan apa yang dicek dan apa yang tidak bisa dicek.

## Fase 8: Kirim

1. Hapus `.frontend-slides/slide-previews/`.
2. Ringkas: lokasi file, jumlah slide, style, navigasi (panah/spasi, tekan E untuk edit), cara mengubah warna lewat `:root`.
3. Tawarkan: ekspor PDF (`bash ~/.claude/skills/frontend-slides/scripts/export-pdf.sh <file>`), deploy (GitHub Pages bila folder sudah repo git, atau `scripts/deploy.sh` ke Vercel), dan dokumen design system. Commit/push hanya bila user minta.
4. Ingatkan poin di catatan fakta yang masih perlu dicek user sebelum tampil.

## Berkas pendukung

| Berkas | Isi | Kapan dibaca |
| --- | --- | --- |
| `references/question-bank.md` | Pertanyaan siap pakai untuk Fase 1 dan 3 | Fase 1, 3 |
| `references/visual-explainers.md` | Katalog pola visual penjelas per jenis konsep, dengan contoh lintas bidang | Fase 3.3, 6 |
| `templates/rancangan-template.md` | Kerangka file rancangan | Fase 4 |
| `~/.claude/skills/frontend-slides/SKILL.md` | Style preview, build, ekspor, deploy | Fase 3.1, 6, 8 |
| `~/.claude/skills/design-system/SKILL.md` | Ekstraksi brand dan dokumen design system/brand book | Fase 3.1, 5 |
