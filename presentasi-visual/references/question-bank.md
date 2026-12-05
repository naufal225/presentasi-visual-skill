# Bank Pertanyaan

Pakai alat pertanyaan pilihan ganda bila tersedia (misal `AskUserQuestion` di Claude Code: maksimal 4 pertanyaan per panggilan, 2–4 opsi). Tanpa alat itu, kirim satu pesan berisi pertanyaan bernomor dengan opsi a/b/c dan "lainnya". Opsi yang direkomendasikan ditaruh pertama dengan label "(Disarankan)". Lewati pertanyaan yang jawabannya sudah jelas dari bahan.

## A. Konteks (Fase 1)

1. **Tujuan** — Untuk apa presentasi ini? Tugas kuliah/kelas · Seminar/sidang · Pitch/proposal · Internal/rapat
2. **Kepadatan** — Speaker-led (teks sedikit, dijelaskan lisan) · Reading-first (bisa dipakai belajar sendiri)
3. **Panjang** — 5–10 slide · 10–20 slide · 20+ slide
4. **Bahan** — Lengkap · Catatan kasar · Hanya topik

Tanyakan di teks biasa bila belum diketahui: nama kelompok/anggota/NIM, logo, durasi tampil, perangkat yang dipakai saat presentasi, butuh PDF/.pptx atau cukup HTML.

## B. Style dan warna (Fase 3.1)

1. **Referensi identitas** — Ada logo/template resmi yang wajib diikuti? Ada, saya kirim · Ada logo saja · Tidak ada, bebas
2. **Arah style** — 2–3 usulan Claude (nama + suasana + palet singkat di deskripsi). Pakai `preview` berisi blok warna ASCII dan pasangan font bila membantu.
3. **Tema** — Terang (latar krem/putih) · Gelap · Campuran (cover/penutup gelap, isi terang)
4. **Warna wajib/dilarang** — mis. "jangan merah-putih norak", "harus biru kampus". Tanyakan terbuka.
5. **Formalitas** — Resmi/akademik · Semi-formal · Santai/kreatif

## C. Elemen visual umum (Fase 3.2)

Gunakan `multiSelect: true` bila cocok.

1. **Jenis visual** — Foto asli/sejarah · Ikon satu gaya · Ilustrasi/diagram SVG · Grafik data
2. **Gaya ikon** — Outline tipis · Filled · Duotone · Tanpa ikon
3. **Animasi** — Minimal (fade hanya di tabel/timeline) · Bertahap untuk diagram proses · Ekspresif · Tanpa animasi
4. **Fitur interaktif** — Strip penanda bagian · Klik untuk buka jawaban/kunci · Mode edit di browser · Video tersemat

## D. Visual penjelas per konsep (Fase 3.3)

Tampilkan tabel usulan (slide · konsep · visual · alasan · detail) di pesan, lalu tanyakan:

1. **Persetujuan per kelompok slide** — Setuju semua · Setuju dengan catatan (tulis di Other) · Ganti beberapa
2. **Konsep tersulit** — Konsep mana yang paling sering membuat audiens bingung? (opsi: 3–4 konsep dari daftar) → visual paling detail, animasi bertahap, atau dipecah 2 slide
3. **Tingkat detail** — Skematik sederhana · Detail teknis dengan label lengkap · Campuran (detail hanya di konsep tersulit)
4. **Contoh nyata** — Tambahkan contoh konkret di visual? (angka nyata, kasus, studi kasus) Ya · Tidak · Hanya di speaker notes

Bila user memilih "ganti", tawarkan 2 alternatif dari `visual-explainers.md` dengan contoh singkat bentuknya.
