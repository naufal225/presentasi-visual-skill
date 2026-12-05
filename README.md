# presentasi-visual (Claude Code skill)

Skill Claude Code untuk membuat presentasi HTML (16:9, bisa ekspor PDF) atau materi visual lain (poster, infografis, handout A4) dari bahan mentah: RPS, modul, catatan, atau PPT lama.

Alurnya: bahan → riset dan cek fakta → **diskusi visual dengan user** (style, warna, elemen visual, visual penjelas per konsep) → rancangan per slide → kunci sistem desain → build → verifikasi → kirim.

## Isi

```
presentasi-visual/
├── SKILL.md                          # alur utama (Fase 0–8)
├── references/
│   ├── question-bank.md              # pertanyaan siap pakai untuk diskusi dengan user
│   └── visual-explainers.md          # katalog pola visual penjelas per jenis konsep
└── templates/
    └── rancangan-template.md         # kerangka file rancangan per slide
```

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
