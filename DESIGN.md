# DESIGN.md — Editorial Finance Console v2

## Arah visual
Minimalis, padat, dan tenang seperti konsol keuangan editorial. Tidak ada keyboard visual, blob, glow, atau dekorasi yang bersaing dengan angka. Satu sistem warna, satu hierarki, satu layer parallax.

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
```

## Layout
- Mobile-first. Grid 1 kolom di ≤720px, 3 kolom di ≥1100px.
- Top nav dipakai di tablet/desktop; bottom nav 8 menu dipakai di HP.
- Target sentuh minimal 44px pada ≤1024px; bottom nav 48px + safe-area.
- Kartu, tabel, input, dan deck **tidak** ikut parallax.

## Motion
- Reveal: `IntersectionObserver` menambah `.is-visible`; konten tidak pernah tersembunyi permanen.
- Value pop: `MutationObserver` menambah `[data-value-pop]`; tidak menimpa `textContent`.
- Parallax: `.ambient` saja, `translate3d(0, --py, 0)`, `py = scrollY * -0.12`, di-`rAF`.
- `prefers-reduced-motion: reduce` → `motion-ready` tidak dipasang, parallax `none`, reveal langsung tampil.

## Kontras
- Putih di `#042A2B`: aman.
- `#042A2B` di `#5EB1BF` / `#CDEDF6` / `#EF7B45`: aman.
- Hindari teks putih di teal, mist, dan orange.

## Halaman Pengeluaran
- Style: **Kerja Padat** — tabel lebih utama daripada kartu, aksi utama konsisten di kiri.
- Desktop (≥901px): form tambah di kiri, daftar + filter + total di kanan, dipisah garis 1px.
- Tablet/HP (≤900px): form di atas, daftar di bawah; form 2 kolom di tablet dan 1 kolom di HP.
- Quick-add/contoh `＋ Kuota 250rb` … `＋ Sekolah 500rb` **dihapus**, termasuk handler matinya. Tidak ada preset pengganti.
- Daftar pengeluaran adalah kartu besar bermist-teal (`--accent-soft` = `#CDEDF6`), border teal (`--accent-2` = `#5EB1BF`), header ink (`--accent` = `#042A2B`) dengan teks putih. Tabel tetap putih agar angka mudah dipindai.
- Impor struk tetap penuh lebar di bawah kedua panel.

## QA minimum
375 / 768 / 1280 px, tanpa overflow horizontal; reduced-motion aktif; console error = 0; regresi rumus sisa 26/26 PASS.
