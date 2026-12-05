# TASK_CONTEXT — Budget Keluarga

## Tujuan
Webapp satu file (`www/index.html`) untuk planner keuangan keluarga. Pekerjaan terakhir: rombak UI ke gaya **minimalis editorial** dengan palet ASE pengguna, parallax satu layer, dan motion — **tanpa mengubah engine**.

## Aturan keras
- Jangan ubah ID/selector yang dipakai JS, handler, localStorage keys, schema Firestore/backup, atau rumus sisa.
- Jangan ubah struktur/transform `deckTrack`.
- Parallax hanya `.ambient` (dekoratif), faktor `0.12`, via `rAF`; mati saat reduced-motion/layar kecil.
- Angka KPI tidak pernah ditimpa `textContent` oleh MotionObserver; observer hanya menambah class visual.
- Uang pakai `Decimal`, pembulatan `ROUND_HALF_UP`. Format Indonesia hanya untuk tampilan.
- Jangan menimpa file sumber; tulis hasil ke file baru berstempel waktu bila ada ekspor.
- Tanpa framework, font eksternal, atau dependency baru.

## Rumus final (jangan dinegosiasi ulang)
- `penguranganTetap = Bensin 1.000.000 + Cicilan 1.000.000 + Rumah 1.500.000 + Mutasi Ke Tabungan 1.500.000 = 5.000.000`
- `sisa = pemasukan − pengurangan tetap − Pengeluaran Anak − variabel`
- `getSisaUntukAlokasi()` adalah dasar 8 alokasi (`3.323.000`), **bukan** sisa akhir.
- Fixture QA: pemasukan `8.900.000`, anak `577.000`, variabel `1.712.000` → sisa `1.611.000`.

## Negara saat ini
- `APP_BUILD = 2026-12-05-c`.
- UI v2: `VISUAL SYSTEM v2 — "Editorial Finance Console"`.
- UI v3 (SweetTape): `VISUAL SYSTEM v3` — arc mask, `--font-display` condensed, grain feTurbulence, chip leader titik-titik, `.btn-accent` cincin titik-titik. Running text/marquee: **TIDAK dipakai**.
- UI v4 (kompak): `VISUAL SYSTEM v4` — kompresi ritme/spacing/ukuran control untuk `#page-pemasukan` & `#page-pengeluaran` (card padding 12, row margin 6, money 140px/min-h 36, btn min-h 36, var-form gap 6) + touch target 44px via `@media(pointer:coarse), (any-pointer:coarse), (max-width:900px)`. CSS-only; tidak menyentuh ID/handler/rumus/inline style.
- Fix v4 (build `b`): grid Pemasukan **tidak** dipaksa 2 kolom lagi (3 kartu tetap 3 kolom, ≤900px 1 kolom); blok **Pemasukan Tambahan** dibungkus `.card` (sebelumnya telanjang, sumber tampilan "berantakan"); `.var-pane-head` margin diselaraskan dengan padding pane 12px (`-12px -12px 12px`).
- QA v4-fix: 1280/768/375 → `overflowX = 0`, 0 overlap antar blok, 1 kolom ≤900px, target sentuh 0 yang <44px di 768/375.
- **v5 (build `2026-12-05-a`): menu kembali mengambang + mobile tidak terpotong.** Penyebab menu "tidak floating": aturan layer v4 menimpa `.nav-wrap`/`.bottom-nav` jadi `position:relative`; `body{overflow-x:hidden}` juga mematikan `position:sticky`. Perbaikan: aturan itu dibatasi ke `.header/.wrap/#periodeBanner/#periodeModal`, `html,body` pakai `overflow-x:clip`, `.wrap` padding bawah 96px. Tabel Pengeluaran & Pemasukan Tambahan (≤640px) jadi kartu baris berlabel, tanpa `min-width:580px`/geser horizontal; keadaan kosong tetap punya teks. `.btn-icon` 44px di ≤720px.
- **v5 rename (build `2026-12-05-b`): kategori alokasi "Belanja Dapur & Masak" → "Belanja Kebutuhan".** Semua dropdown (tambah/edit/filter/tujuan tabungan), label halaman Alokasi, legend donut, deck, laporan, dan export ikut berubah; ID internal (`alDapur`, `slDapur`, key snapshot `dapur`) **tidak** diubah. Migrasi: `KATEGORI_LAMA_MAP` memetakan `Belanja Dapur & Masak`, `Belanja Dapur`, `Belanja Bulanan` → `Belanja Kebutuhan` (kategori maupun `tujuan` tabungan), dipakai saat load dan setelah apply auto-sync (`normalisasiKategori`). Uji: data lama 100rb+50rb → terpakai 150rb, tabungan 20rb, luar alokasi 0; tambah/edit/hapus dengan kategori baru tetap jalan.
- **v6 (build `2026-12-05-c`): kartu khusus untuk input Pengeluaran.** `#page-pengeluaran` dipecah jadi tiga kartu: (1) `.card.var-input-card` = kop `.card-head` "Tambah pengeluaran" + `#varForm`; (2) `.var-list-pane` (mist-teal, header ink) = filter + `#varTable` + rekap + total; (3) `.card` penuh lebar = Import Struk (latar `#F6FBFC`, border teal). `<hr class="sep">` dihapus. ID/selector JS, handler, rumus, dan schema **tidak** berubah; hanya HTML wrapper + `.var-list-pane{overflow:hidden}`. Desktop: kartu input 340px di kiri, daftar di kanan; ≤900px menumpuk; form 2 kolom di tablet, 1 kolom di HP. QA 1280/768/375: `docW = vw`, 0 elemen keluar viewport di halaman Pengeluaran, pita header daftar rata 1px, target sentuh <44px = 0; tambah/edit/hapus tetap jalan.
- QA v5 (375 × 812, vw 360): semua 8 halaman `bad past-viewport = 0` (kecuali tabel laporan-alokasi yang memang di dalam `div[style*="overflow:auto"]` dan deck carousel — keduanya scroll/geser by design); baris Pengeluaran dengan teks panjang tetap muat (row 276px, `right` 318 < 360); sticky nav `afterTop = 0`; bottom nav fixed 61px, jarak konten terakhir ke menu 47px; target sentuh <44px = 0 termasuk `.btn-icon` (44×44). Tambah/edit/hapus Pengeluaran & Pemasukan Tambahan tetap berfungsi (dialog konfirmasi hapus muncul).
- Palet dari `C:\Users\Administrator\Downloads\palette.ase` sudah dipetakan ke seluruh CSS/inline/style hasil render JS.
- Baseline engine/report ada di commit `e0efc0b` dan sudah ter-push.
- File uji penting:
  - `C:\Users\Administrator\AppData\Local\Temp\opencode\test_M_sisa_baru.js` → 26 PASS.
  - `C:\Users\Administrator\AppData\Local\Temp\opencode\syntax-check-current.js` → 6 PASS, 0 FAIL.
- Failure lama yang masih dikenal: `test_B_cicilan.js` (4), `test_C1_periode.js` (1), `test_D_arsip.js` (error harness), `test_E_rekap_dashboard.js` (error harness), `test_F_revisi.js` (4), `test_func.js`/`test_syntax.js` (error harness lama). Jangan anggap itu regresi UI.

## Cara lanjut
1. Jalankan server statis: `python -m http.server 8765 --bind 127.0.0.1 --directory www`.
2. Buka `http://127.0.0.1:8765/index.html` (Root Pages produksi: `https://ghanz-stack.github.io/BUDGETRUMAH/`).
3. Cek 375/768/1280 + `prefers-reduced-motion: reduce`.
4. Jalankan test suite di `%TEMP%\opencode`, lalu commit/push.
5. Verifikasi GitHub by SHA: `https://api.github.com/repos/ghanz-stack/BUDGETRUMAH/contents/www/index.html?ref=<sha>`.
6. Sinkronkan `G:\WG\budget\Budget Keluarga.html` setelah deploy final.

## Kontak penting kode
`getSisaTotal`, `getSisaBersihNow`, `getSisaUntukAlokasi`, `calc`, `buildSnapshot`, `buildSnapshotFromBackup`, `importArchiveFile`, `renderDeck`; ID `#sisa`, `#sisaBersih`, `#hSisa`, `#dashRekapSisa`, `#totalFixed`, `#dashTransferBulananCard`, `#refSisaBersih`, `deckTrack`, `slDapur`…`slART`, `alDapur`…`alART`.
