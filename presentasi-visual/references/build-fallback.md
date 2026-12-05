# Build tanpa frontend-slides (cadangan)

Pakai hanya bila skill `frontend-slides` tidak tersedia. Contoh implementasi lengkap: `examples/uud-1945/04-final/index.html` (baca per bagian, lihat peta kode di `examples/uud-1945/README.md`).

## Kerangka wajib

- Satu file HTML, CSS dan JS inline, font dari Google Fonts (bukan font sistem).
- Stage tetap 1920×1080 diskalakan utuh ke viewport (`transform: scale()`), boleh letterbox. Jangan reflow konten untuk ponsel.
- Slide: `<section class="slide">`. Ganti slide dengan kelas `.active` yang mengatur `visibility`, `opacity`, `pointer-events`; jangan pakai `display:none/block`.
- Navigasi: panah kiri/kanan, spasi, klik, swipe; `#n` di URL membuka slide ke-n.
- `@media (prefers-reduced-motion: reduce)` mematikan animasi.
- `@media print`: satu slide per halaman, semua `.step` dan animasi dalam keadaan akhir.

```css
html,body{margin:0;height:100%;overflow:hidden;background:var(--stage-bg)}
.viewport{position:fixed;inset:0;display:grid;place-items:center}
.stage{width:1920px;height:1080px;position:relative;transform-origin:center}
.slide{position:absolute;inset:0;visibility:hidden;opacity:0;pointer-events:none;transition:opacity .4s}
.slide.active{visibility:visible;opacity:1;pointer-events:auto}
.step{opacity:0;transform:translateY(14px);transition:.5s}
.step.on{opacity:1;transform:none}
```

```js
const stage=document.querySelector('.stage');
const fit=()=>stage.style.transform=`scale(${Math.min(innerWidth/1920,innerHeight/1080)})`;
addEventListener('resize',fit);fit();
// next(): buka .step berikutnya di slide aktif dulu; bila habis, pindah slide.
```

## Komponen yang hampir selalu dipakai

- Strip atas: identitas, pil bagian aktif (dari `data-sec`), nomor slide.
- Footer sumber dari `data-src`.
- Ilustrasi berulang di `<template id="t-nama">`, disalin JS ke elemen `[data-illus="nama"]`.
- Mode edit: tombol tersembunyi + tombol `E`; `contenteditable` pada teks; simpan `{indeksSlide: html}` di `localStorage`, gabungkan dengan data lama (jangan timpa seluruh objek).

## Ukuran

Judul 64–96 px, isi 28–36 px, label diagram ≥ 20 px, caption/sumber 18–20 px. Margin dalam slide ≥ 100 px.
