# Katalog Visual Penjelas

Cara pakai: tentukan **jenis konsep** dulu, lalu pilih pola. Contoh di tiap pola hanya ilustrasi lintas bidang. Keputusan akhir selalu didiskusikan dengan user (Fase 3.3).

Aturan umum:
- Satu visual utama per slide. Visual lain pendukung.
- Label langsung di visual, bukan legenda terpisah, kecuali lebih dari 5 kategori.
- Warna punya arti tetap di seluruh deck (misal emas = yang berlaku sekarang, merah = masalah).
- Detail disesuaikan dengan kepadatan: speaker-led cukup bentuk dan label; reading-first tambahkan satu kalimat fungsi per bagian.
- Buat sebagai SVG/HTML agar tajam dan bisa dianimasikan bertahap.

## 1. Struktur / anatomi (bagian-bagian sesuatu)

**Pola:** diagram blok berlabel, potongan (cutaway), callout ke bagian foto.
- *CPU:* blok Control Unit, ALU, register, cache L1/L2/L3, bus ke RAM; tiap blok berlabel + 1 kalimat fungsi. Detail tinggi bila audiens teknis.
- *Sel tumbuhan:* potongan sel dengan callout ke organel.
- *Lembaga negara:* bagan blok lembaga dengan garis hubungan.

## 2. Proses / alur / siklus

**Pola:** langkah bernomor dengan panah, siklus melingkar, swimlane (siapa melakukan apa), animasi bertahap.
- *Fetch–decode–execute:* panah melingkar bernomor 1–3 di atas diagram CPU, muncul satu per satu.
- *Prosedur perubahan UUD (Pasal 37):* 4 langkah usul → sidang → kuorum → putusan, angka syarat ditonjolkan.
- *TCP handshake:* dua kolom (client/server) dengan panah SYN, SYN-ACK, ACK.

## 3. Ukuran, satuan, alamat (sesuatu yang abstrak dibuat konkret)

**Pola:** pita/grid unit bernomor, zoom-in dari unit besar ke unit kecil, perbandingan skala.
- *Mini file system:* pita block bernomor 0..N (tiap block 512 B atau 4 KB), satu block di-zoom jadi deretan byte berindeks; superblock, bitmap, inode table, data block diberi warna beda; inode menunjuk ke block data dengan panah.
- *Memori:* sel alamat heksadesimal berisi nilai; pointer sebagai panah.
- *Byte → KB → MB:* tangga skala dengan analogi (huruf → halaman → buku).

## 4. Hierarki / kedudukan

**Pola:** piramida, pohon, lapisan bertumpuk.
- *Hierarki peraturan perundang-undangan:* piramida, puncak diberi warna aksen.
- *Model OSI/TCP-IP:* lapisan bertumpuk, satu paket "turun" melewati tiap lapisan.
- *Struktur direktori:* pohon folder.

## 5. Urutan waktu / sejarah

**Pola:** timeline horizontal, blok periode, sebelum–sekarang.
- Lebar blok boleh sama bila periode sangat timpang; tulis durasinya di blok.
- Tandai periode yang berlaku sekarang dengan warna aksen.
- Foto kecil per titik waktu hanya bila slide tidak padat.

## 6. Perbandingan

**Pola:** dua kolom sebelum/sesudah, tabel dengan baris yang berubah ditandai, diagram Venn, matriks 2×2.
- *Sebelum vs sesudah amandemen:* dua kolom, perubahan ditandai warna.
- *Konstitusi vs UUD:* lingkaran besar dengan lingkaran kecil di dalamnya.
- *Stack vs queue:* dua wadah dengan animasi masuk/keluar.

## 7. Hubungan / sebab-akibat / sistem

**Pola:** peta konsep, diagram sebab-akibat (fishbone), node dan panah, alur data.
- *Alasan amandemen:* beberapa masalah (merah) → satu tujuan.
- *Arsitektur aplikasi:* client → API → database, panah berlabel protokol.

## 8. Data dan angka

**Pola:** angka besar tunggal, grafik batang/garis sederhana, proporsi (100 kotak), meter.
- Satu angka kunci per slide ditampilkan besar dengan konteks singkat.
- Untuk grafik, ikuti skill `dataviz` bila tersedia.

## 9. Definisi / istilah

**Pola:** kotak definisi dengan asal kata, contoh, dan non-contoh.
- *Konstitusi:* asal kata *constituer* = membentuk, arti luas vs sempit.

## 10. Kode / perintah / konfigurasi

**Pola:** blok kode dengan baris disorot dan anotasi di samping; input → output.
- Sorot baris yang sedang dijelaskan, maksimal 10–12 baris per slide.

## 11. Kasus / diskusi / opini

**Pola:** kartu kasus (situasi, pertanyaan), pro–kontra dua kolom, kutipan tokoh dengan sumber, polling.

## 12. Ringkasan / penutup

**Pola:** 3–5 poin kunci dengan ikon dari bagian masing-masing, ulang visual peta materi, jawaban pertanyaan pemancing di awal.

## Daftar cek usulan visual

Sebelum mengusulkan ke user, pastikan tiap usulan menjawab:
1. Apa yang audiens bisa pahami dari visual ini yang sulit dipahami dari teks?
2. Apakah ada label/angka yang wajib ada agar tidak salah tafsir?
3. Perlu dimunculkan bertahap atau sekaligus?
4. Muat di satu slide 1920×1080 dengan teks ≥ 20 px? Bila tidak, pecah.
