# DESIGN.md — Editorial Finance Console v2 + SweetTape Layer

## Arah visual
Minimalis, padat, dan tenang seperti konsol keuangan editorial. Tidak ada keyboard visual, blob, glow, atau dekorasi yang bersaing dengan angka. Satu sistem warna, satu hierarki, satu layer parallax.
Layer **SweetTape** (v3) dimasukkan sebagai dekorasi tipis: arc mask, display condensed, grain kertas, chip bertitik, tombol titik-titik. Tidak mengubah engine, rumus, ID, atau handler.

## Palet (sumber: `palette.ase`)
| Peran | Hex | Catatan |
|---|---|---|
| Ink / primary | `#042A2B` | Teks putih aman di atas ini |
| Accent 2 / teal | `#5EB1BF` | Pakai teks `#042A2B`, **jangan** putih |
| Soft / mist | `#CDEDF6` | Permukaan ringan, teks `#042A2B` |
| Highlight | `#EF7B45` | Pakai teks `#042A2B` |
| Danger | `#D84727` | Teks putih aman; untuk error/over budget |

Pendukung netral: `#F6FBFC`, `#F4F8F9`, `#BFDCE3`, `#FBE6DF`, `#FCE9DF`, `#4A6668`, `#0A3E40`, `#FFFFFF`.

## Token
```css
--dur-1: 120ms;   /* feedback */
--dur-2: 200ms;   /* hover/active */
--dur-3: 360ms;   /* reveal/value pop */
--ease-out: cubic-bezier(.22,1,.36,1);
--font-display:"Arial Narrow","Helvetica Neue Condensed","Roboto Condensed","Inter Tight",system-ui,sans-serif;
--curve-depth:clamp(20px,5vw,60px);
```

## Layout
- Mobile-first. Grid 1 kolom di ≤720px, 3 kolom di ≥1100px.
- Top nav dipakai di tablet/desktop; bottom nav 8 menu dipakai di HP.
- **Navigasi mengambang:** `.nav-wrap` sticky di atas (desktop/tablet), `.bottom-nav` fixed di bawah (≤720px). Jangan menimpa keduanya dengan `position:relative`; jangan pasang `overflow-x:hidden` di `body`/`html` karena itu membuat body jadi scroll container dan mematikan sticky. Pakai `overflow-x:clip` (dengan `hidden` sebagai fallback).
- `.wrap` wajib punya padding bawah ≥ tinggi bottom nav + safe-area (96px) supaya konten terakhir tidak tertutup menu.
- Target sentuh minimal 44px pada perangkat sentuh (`pointer:coarse`/`any-pointer:coarse`) dan layar ≤900px; bottom nav 48px + safe-area; tombol aksi baris (`.btn-icon` edit/hapus) 44px di ≤720px.
- Kartu, tabel, input, dan deck **tidak** ikut parallax.

## Motion
- Reveal: `IntersectionObserver` menambah `.is-visible`; konten tidak pernah tersembunyi permanen.
- Value pop: `MutationObserver` menambah `[data-value-pop]`; tidak menimpa `textContent`.
- Parallax: `.ambient` saja, `translate3d(0, --py, 0)`, `py = scrollY * -0.12`, di-`rAF`.
- `prefers-reduced-motion: reduce` → `motion-ready` tidak dipasang, parallax `none`, reveal langsung tampil.

## Dekorasi SweetTape (baru, v3)
- Arc mask (SVG inline, `--arc-curve`) di puncak panel gelap (`.sisa-card`, `#kartuJam`).
- Display condensed kapital untuk `.page-title h2` dan `.card-head h2` (`--font-display`).
- Grain kertas via feTurbulence inline di `.ambient::after`.
- Chip (`.badge`, `.tag`) dengan titik-titik leader di kiri.
- `.btn-accent` mendapat cincin titik-titik saat hover.
- Kartu mendapat lift spring saat hover (hover-capable saja).
- Running text/marquee: **tidak dipakai**.

## Kontras
- Putih di `#042A2B`: aman.
- `#042A2B` di `#5EB1BF` / `#CDEDF6` / `#EF7B45`: aman.
- Hindari teks putih di teal, mist, dan orange.

## Halaman Pemasukan (v4 — kompak)
- **3 kartu tetap = 3 kolom sejajar** di desktop (default `.grid3`), 1 kolom di ≤900px. Jangan dipaksa 2 kolom: dengan 3 kartu, 2 kolom membuat kartu "Pemasukan" melar setinggi kartu "Tetap" dan kartu "Pengeluaran Anak" jadi yatim di baris kedua.
- Kompresi hanya ritme: card padding/radius 12/14, row gap 6, total-row 8, input & tombol 36px di desktop.
- Blok **Pemasukan Tambahan** harus berada di dalam `.card` (bukan konten telanjang di atas background). Judul + form + tabel + total = satu kartu penuh lebar.
- Target sentuh ≥44px dipulihkan pada perangkat sentuh (`pointer:coarse`/`any-pointer:coarse`) dan ≤900px (`.money`, `.qty`, `.txt`, `select`, `.btn`) — jangan diturunkan oleh aturan kompak. Mouse di desktop tetap 36px agar padat.

## Halaman Pengeluaran
- Style: **Kerja Padat** — tabel lebih utama daripada kartu, aksi utama konsisten di kiri.
- Desktop (≥901px): **kartu input** (`.card.var-input-card`, kop `.card-head` + `.var-form`) di kiri, **kartu daftar** (`.var-list-pane`, mist-teal) di kanan. Keduanya kartu terpisah — jangan dibungkus satu `.card` lagi.
- Tablet/HP (≤900px): kartu input di atas, kartu daftar di bawah; form 2 kolom di tablet dan 1 kolom di HP.
- Quick-add/contoh `＋ Kuota 250rb` … `＋ Sekolah 500rb` **dihapus**, termasuk handler matinya. Tidak ada preset pengganti.
- Daftar pengeluaran adalah kartu besar bermist-teal (`--accent-soft` = `#CDEDF6`), border teal (`--accent-2` = `#5EB1BF`), header ink (`--accent` = `#042A2B`) dengan teks putih. Tabel tetap putih agar angka mudah dipindai.
- `.var-list-pane` padding 12px **wajib** diimbangi `.var-pane-head` margin `-12px -12px 12px`; kalau tidak, pita header menjorok keluar sudut kartu.
- Impor struk punya **kartunya sendiri** (`.card` penuh lebar, latar `#F6FBFC`, border teal) di bawah kedua kartu; tidak lagi dipisah `<hr class="sep">` di dalam kartu daftar.
- **Mobile (≤640px): tabel daftar berubah jadi kartu baris.** Header tabel disembunyikan dan tiap `<td>` diberi label `::before` (Nama/Kategori/Harga/Periode/Keterangan/Aksi lewat `nth-child`, jadi jangan ubah urutan kolom). Tidak boleh ada `min-width:580px` yang memaksa geser horizontal. Baris kosong tetap punya petunjuk (`.var-table tbody:empty::after`).
- Pemasukan Tambahan memakai pola kartu baris yang sama (`#tmbTable`) di ≤640px.

## Penamaan kategori
- Pos alokasi pertama bernama **Belanja Kebutuhan** (dulu "Belanja Dapur & Masak"). Nama lama tetap ada di `KATEGORI_LAMA_MAP` dan dinormalkan oleh `normalisasiKategori()` — jangan hapus pemetaan itu, karena data lama ada di localStorage, backup, dan Firestore.
- Singkatan tampilan (legend donut, deck, export) memakai "Kebutuhan".

## QA minimum
375 / 768 / 1280 px, tanpa overflow horizontal; reduced-motion aktif; console error = 0; regresi rumus sisa 26/26 PASS.
