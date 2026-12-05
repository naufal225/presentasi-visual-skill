# presentasi-visual (Claude Code skill)

Skill Claude Code untuk membuat presentasi HTML (16:9, bisa ekspor PDF) atau materi visual lain (poster, infografis, handout A4) dari bahan mentah: RPS, modul, catatan, atau PPT lama.

Alurnya: bahan → riset dan cek fakta → **diskusi visual dengan user** (style, warna, elemen visual, visual penjelas per konsep) → rancangan per slide → kunci sistem desain → build → verifikasi → kirim.

## Isi

```
presentasi-visual/
├── SKILL.md                          # alur utama (Fase 0–8)
├── references/
│   ├── question-bank.md              # pertanyaan siap pakai untuk diskusi dengan user
│   ├── visual-explainers.md          # katalog pola visual penjelas per jenis konsep
│   └── build-fallback.md             # aturan build minimum bila frontend-slides tidak ada
├── templates/
│   └── rancangan-template.md         # kerangka file rancangan per slide
└── examples/uud-1945/                # contoh proyek nyata, dari awal sampai akhir
    ├── README.md                     # studi kasus ringkas (titik masuk, baca ini dulu)
    ├── 01a/01b/01c-contoh-awal-*.jpg # PPT Canva kelompok lain sebagai titik awal
    ├── 02-rancangan.md               # rancangan per slide
    ├── 03-draf-v1.jpg                # build pertama
    ├── 04-final.jpg                  # hasil akhir
    └── 04-final/                     # kode deck akhir + aset berlisensi
```

## Lintas model dan hemat token

- Berkas dibaca bertahap: `SKILL.md` hanya memuat alur; referensi, contoh, dan kode dibuka di fase yang membutuhkannya.
- Contoh disajikan sebagai teks ringkas + lembar kontak (satu gambar per deck), bukan PDF utuh. Model tanpa kemampuan gambar tetap bisa memakai deskripsi teksnya.
- Tidak bergantung pada alat khusus: pertanyaan terstruktur, browser, dan skill pendamping punya jalur cadangan.

## Catatan privasi contoh

Halaman berisi nama/NIM di PPT kelompok lain disembunyikan di lembar kontak. Deck akhir (`04-final`) memuat nama dan NIM anggota Kelompok 5; hapus atau samarkan sebelum repo dibuat publik bila tidak diinginkan.

## Ketergantungan

Skill ini memanggil dua skill lain yang harus terpasang di `~/.claude/skills/`:

- `frontend-slides`: pratinjau style, build deck HTML, ekspor PDF, deploy
- `design-system`: ekstraksi warna/font dari referensi brand, dokumen design system dan brand book A4

## Pasang

Salin atau tautkan folder `presentasi-visual` ke `~/.claude/skills/`:

```bash
# macOS / Linux
ln -s "$(pwd)/presentasi-visual" ~/.claude/skills/presentasi-visual
```

```powershell
# Windows (junction, tanpa hak admin)
cmd /c mklink /J "$env:USERPROFILE\.claude\skills\presentasi-visual" "$PWD\presentasi-visual"
```

## Pakai

Di Claude Code ketik `/presentasi-visual`, atau minta langsung: "buatkan ppt tentang …" sambil melampirkan bahan.
