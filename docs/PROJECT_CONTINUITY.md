# 🧭 Project continuity — cam_receipt

Dokumen status untuk sesi berikutnya. Terakhir diperbarui: **22 Desember 2026**.
Status document for the next session. Last updated: **22 December 2026**.

- **Repo:** <https://github.com/h4f1nd/cam_receipt>
- **Situs:** <https://h4f1nd.github.io/cam_receipt/>
- **Panduan:** [`../ricoh_gx100/`](../ricoh_gx100/) · [`../fujifilm_xm1/`](../fujifilm_xm1/)

---

## 1. Tujuan / Purpose

`cam_receipt` adalah buku resep setingan kamera dwibahasa (ID/EN) tanpa JavaScript. Setiap kamera punya satu folder berisi panduan HTML mandiri, README resep, dan gambar. Halaman depan adalah katalog yang menyatukan semuanya.

`cam_receipt` is a zero-JS bilingual (ID/EN) camera recipe book. Each camera has one folder with a self-contained HTML guide, a recipe README, and images. The root page is a catalogue that ties them together.

**Visi / Vision:** nilai setingan yang benar-benar bisa dimasukkan ke kamera standar, ditulis eksplisit, dengan rujukan halaman manual resmi — bukan teori atau fitur yang tidak ada.

**Pengecualian berlabel / Labelled exception:** [`XM1_FILMSIM_UNLOCK.md`](XM1_FILMSIM_UNLOCK.md) adalah laporan riset firmware modifikasi eksperimental untuk X-M1. Itu **bukan** resep dan tidak mengubah janji bahwa 28 resep di situs ini bisa dimasukkan ke kamera stok.
[`XM1_FILMSIM_UNLOCK.md`](XM1_FILMSIM_UNLOCK.md) is an experimental modified-firmware research report for the X-M1. It is **not** a recipe and does not change the promise that the site's 28 recipes work on stock cameras.

**Gaya visual / Visual style:** stiker/scrapbook — kertas krem berbintik, kartu bergaris tebal dengan bayangan keras, chip dan stempel. Semua halaman memakai satu lembar gaya bersama `styles.css`.

---

## 2. Arsitektur / Architecture

```text
cam_receipt/
├── index.html                # Katalog + panduan umum (ID/EN)
├── 404.html                  # Halaman 404 kustom (body.err)
├── styles.css                # Sistem desain stiker/scrapbook (dipakai semua halaman)
├── fonts/                    # 2 woff2 + 2 lisensi SIL OFL (Fredoka, Nunito)
├── docs/                     # Dokumen ini, CARA_UPDATE, template README
├── ricoh_gx100/              # Panduan + README + images
└── fujifilm_xm1/             # Panduan + README + images
```

- **Tanpa build step.** Edit → simpan → push. GitHub Pages menyajikan dari root (`.nojekyll`).
- **Tanpa JavaScript.** Tema, bahasa, navigasi, checklist, lookup Kelvin/WB, filter simulasi, kuis, dan pilihan `IMG SET` memakai CSS + formulir + anchor.
- **Satu stylesheet bersama.** `index.html`, `404.html`, dan kedua panduan memuat `styles.css` (panduan memakai `../styles.css`, 404 memakai `/cam_receipt/styles.css`); tidak ada blok `<style>` inline.
- **Bahasa:** setiap bagian punya dua ID, `id-…` (Indonesia, default) dan `en-…` (English). `body:has(:target[id^="en-"])` menampilkan halaman EN. Butuh `:has()` (Chrome 105+, Firefox 121+, Safari 15.4+).
- **Font lokal:** `fonts/fredoka-latin.woff2` (display, `font-weight: 500 700`, `font-display: swap`) dan `fonts/nunito-latin.woff2` (body, `font-weight: 500 800`, `font-display: optional`), dimuat lewat `@font-face` + `preload`; tidak ada permintaan ke Google Fonts.
- **Anchor:** `--anchor: 94px` (tinggi chip TOC lengket + kompensasi). Tidak ada `scroll-behavior: smooth` global supaya pendaratan anchor langsung dan deterministik.
- **Gambar relatif**, `loading="lazy"` (kecuali hero), lebar/tinggi eksplisit, tanpa base64 di HTML.

---

## 3. Keputusan yang harus dipertahankan / Invariants

1. **Nol JavaScript** — jangan menambah script, framework, atau build tool. Widget hanya checkbox/radio + `:has()`.
2. **Hash-prefix bahasa** (`id-`/`en-`) — jangan kembali ke `:target` tunggal atau tombol form.
3. **Satu sistem desain stiker/scrapbook** — token warna di `styles.css`: latar `#F6ECE0` + dua lapis titik radial 28 px; kartu `#FBF6EF`; `--mid #ECDAC4`, `--brown #DFC3A3`, `--brown-2 #EAD7C0`, `--deep #B89470`; tinta `#1F1B18` / `#5B4F45`; merah `#D13B32` / `#A82A23` / `#FDE8E6`; mustard `#E5B25D`; sage `#5C8A6D`; mint `#E3EFE7`; kertas catatan `#FDF4DF`. Border 2,5 px / 2 px, bayangan keras, radius `1.5rem` / `1rem`. Display **Fredoka**, body **Nunito**, mono font sistem. Jangan kembalikan palet gelap atau font lama (Instrument Serif / Plus Jakarta Sans / Google Sans Code).
4. **X-M1 stok hanya punya 5 simulasi film:** PROVIA, VELVIA, ASTIA, MONOCHROME, SEPIA. Look Leica, Ricoh GR, dan Classic Chrome adalah **tiruan** dan harus diberi label. Laporan eksperimental [`XM1_FILMSIM_UNLOCK.md`](XM1_FILMSIM_UNLOCK.md) mendokumentasikan dua mode tersembunyi (PRO Neg. Std/Hi) di luar panduan stok; jangan menghitungnya sebagai resep atau fitur kamera stok.
5. **X-M1 tidak punya entri Kelvin** atau slider suhu warna. WB = 8 preset (AUTO, CUSTOM, FINE, SHADE, FL-1, FL-2, FL-3, INCANDESCENT); fine-tune R/B dibuka lewat selector kanan (►) → pilih preset → `MENU/OK`; shift disimpan per preset. Di kamera stok tidak ada Classic Chrome/Pro Neg/Acros/Eterna/Grain/Clarity/filter B&W; PRO Neg. hanya dibahas di laporan firmware eksperimental.
6. **GX100 tidak punya entri Kelvin, slider Kelvin, atau kotak shift R/B.** WB = AUTO, OUTDOORS, CLOUDY, INCANDESCENT LAMP, FLUORESCENT LAMP, MANUAL SETTINGS (M) sekali-tekan. Angka Kelvin di panduan adalah pendekatan fotografis, bukan angka manual.
7. **X-M1 DR–ISO:** DR200% wajib ISO ≥ 400; DR400% wajib ISO ≥ 800. Nilai tone/color/sharp/NR selalu `−2 … +2`.
8. **Jumlah resep:** GX100 12 resep (tabel), X-M1 16 resep (kartu); katalog menyebut 28 resep dan 12/16 per kamera.
9. **Widget kuis:** 4 soal, radio `{lang}-xq{q}{a|b|c}`, jawaban benar X-M1 & GX100 `b, b, c, a`; skor hanya tampil setelah keempat soal dijawab. Kelas opsi `right` / `wrong`.
10. **Gambar jujur:** render 2×2 adalah ilustrasi, bukan hasil kamera; keterangan harus sesuai. SVG GX100 adalah skema, bukan foto.
11. **Tanpa data pribadi** di file maupun riwayat git (tanpa path lokal, token, email pribadi).
12. **UTF-8 tanpa BOM**, tanpa base64, tanpa permintaan pihak ketiga untuk font.

---

## 4. Status saat ini / Current status

| Item | Status |
|---|---|
| Sistem desain `styles.css` | ✅ stiker/scrapbook, token, komponen, responsif, 0 script |
| Font lokal | ✅ 2 woff2 (Fredoka + Nunito) + 2 lisensi OFL; font lama dihapus |
| Panduan Ricoh GX100 (ID/EN) | ✅ 12 resep + 6 genre + dasar; **baru:** WB & Kelvin (6 opsi nyata + M), 5 chip lookup Kelvin, tabel band & 6 preset, chooser IMG SET, callout WB-BKT/RAW (.DNG), 4 referensi, kuis, TOC 11 chip, footer disclaimer |
| Panduan Fujifilm X-M1 (ID/EN) | ✅ 16 resep (checklist + catatan), WB & Kelvin (8 preset + lookup 8 band), peta 16 titik, tabel 8 preset, perbandingan simulasi + filter, callout BKT/RAW, 7 referensi, kuis, 6 genre, ringkasan manual |
| Katalog halaman depan | ✅ desain baru, 28 resep, X-M1 16, indeks lengkap 01–16 / 01–12 |
| Halaman 404 | ✅ `body.err`, kartu stiker, tombol `.btn` / `.btn.primary` |
| Dokumentasi | ✅ README root, README kedua kamera, CARA_UPDATE, template, laporan unlock, dokumen ini |
| Laporan unlock X-M1 (ID/EN) | ✅ [`XM1_FILMSIM_UNLOCK.md`](XM1_FILMSIM_UNLOCK.md) — riset firmware eksperimental, build/install, hasil pemilik 19 Des 2026, risiko & pemulihan; bukan resep stok |
| Halaman unlock di situs | ✅ `fujifilm_xm1/unlock/` — laporan dwibahasa lengkap, menu **Firmware eksperimen** (`.site-nav a.exp`) di semua halaman, callout peringatan + tautan di katalog dan panduan X-M1; bukan salah satu dari 28 resep |
| Verifikasi | ✅ `validate_site.py`: 0 script, 0 data-URI, 0 path lokal, 0 ID ganda, 0 anchor rusak; widget diuji CDP (checklist, lookup, filter, kuis) di 1440 px dan 390 px |
| Deep link | ✅ mendarat tepat di `--anchor: 94px` (muat dingin via HTTP), tanpa overflow horizontal di 390 px |

---

## 5. Batasan yang diketahui / Known limitations

- `:has()` dibutuhkan untuk tautan `#en-…`, checklist, lookup, filter simulasi, dan skor kuis. Tanpa itu halaman tetap terbaca dalam Bahasa Indonesia (default).
- `Fredoka` memakai `font-display: swap` agar judul selalu tampil; `--anchor: 94px` sudah dikalibrasi ulang untuk TOC + pergantian font. Kalau tinggi header/TOC atau teks di atas anchor berubah banyak, ukur ulang.
- `Nunito` memakai `font-display: optional`; pada kunjungan pertama yang sangat lambat teks body bisa memakai fallback sistem tanpa bergeser.
- Tabel lebar di ponsel digulir horizontal di dalam `.table-wrap`; SVG GX100 digulir di dalam `.fig-scroll` (`svg { min-width: 660px }`).
- Tidak ada kamera yang punya entri Kelvin; lookup Kelvin di kedua panduan adalah alat bantu baca (lookup), bukan pengaturan kamera.
- Wi-Fi X-M1 memakai aplikasi lama **FUJIFILM Camera Application**; RAW tidak bisa diunggah.
- Skor kuis hanya muncul setelah keempat soal dijawab (disengaja).
- GX100 memakai 12 resep tabel (bukan kartu seperti X-M1); struktur tabel lama dipertahankan.

---

## 6. Langkah berikutnya / Next steps

Prioritas utama sudah selesai. Pekerjaan lanjutan yang wajar, hanya jika diminta:

1. **Kamera baru:** ikuti [`CARA_UPDATE.md`](CARA_UPDATE.md) §Skenario B dan salin [`TEMPLATE_README_KAMERA.md`](TEMPLATE_README_KAMERA.md). Tambahkan ke katalog (kedua bahasa, tabel cahaya, indeks, angka total), `sitemap.xml`, `404.html`, dan header semua panduan.
2. **Resep baru:** cek manual dulu; tambahkan di `id-` dan `en-`; perbarui chip indeks katalog, angka 12/16/28, README kamera, dan riwayat versi.
3. **Audit berkala:** jalankan server lokal, cek tautan sumber (manual PDF, halaman produk), dan validasi anchor.
4. **Verifikasi visual:** uji 1440 px dan 390 px; pastikan tidak ada overflow horizontal, TOC tetap lengket, dan anchor mendarat di 94 px.

---

## 7. Cara memverifikasi cepat / Quick verification

```powershell
# dari root repository / from the repository root
python -m http.server 8000
```

Buka:

- `http://localhost:8000/`
- `http://localhost:8000/ricoh_gx100/#en-top`
- `http://localhost:8000/ricoh_gx100/#en-wb` (lookup Kelvin + tabel)
- `http://localhost:8000/fujifilm_xm1/#en-recipes`
- `http://localhost:8000/fujifilm_xm1/#id-r16` (kartu **Velvia Vivid Color**)
- `http://localhost:8000/fujifilm_xm1/unlock/#id-top` dan `#en-top` (laporan firmware eksperimen, menu **Firmware eksperimen**)
- `http://localhost:8000/404.html` (atau sajikan dari folder induk agar `/cam_receipt/...` cocok)

Checklist minimum: dua bahasa tampil, anchor pindah bahasa, gambar dan font lokal termuat, checklist bisa dicentang dan menampilkan stempel, chip lookup mengganti panel, kuis hanya menampilkan skor setelah 4 jawaban, tidak ada `data:image`, tidak ada path drive lokal atau folder pengguna, encoding UTF-8 tanpa BOM, dan `fonts.googleapis.com` tidak muncul.

---

## 8. Fakta terverifikasi yang sering salah / Verified facts

**Fujifilm X-M1**

- Kamera **stok**: 5 simulasi film bawaan — PROVIA, VELVIA, ASTIA, MONOCHROME, SEPIA. Tanpa Classic Chrome, Acros, Eterna, Grain Effect, Clarity, atau filter B&W. PRO Neg. Std/Hi adalah dua mode tersembunyi di firmware 1.50 yang dibahas di [laporan modifikasi eksperimental](XM1_FILMSIM_UNLOCK.md), bukan fitur kamera stok.
- WB: 8 preset (AUTO, CUSTOM, FINE, SHADE, FL-1, FL-2, FL-3, INCANDESCENT), tanpa entri Kelvin. Fine-tune R/B per preset lewat selector kanan (►); shift disimpan per preset.
- Dial mode **12 posisi**; tanpa viewfinder; layar lipat 3".
- RAW conversion ada di **playback** (`MENU/OK → RAW CONVERSION`), bukan menu shooting.
- Burst 5,6 fps ±30 JPEG / 3,0 fps ±50 JPEG; angka RAW tidak diterbitkan.
- Firmware 1.50 (2017) adalah versi terakhir dan **bukan** pintu masuk resep baru.
- ISO ekstensi L(100)/H(12800)/H(25600) hanya JPEG dan kembali ke 200/6400 saat RAW dipilih.
- Mode scene/SP menimpa simulasi film; resep hanya berlaku di P/A/S/M/C.
- 16 resep: 13 memakai simulasi native, 3 tiruan (Leica M9 look, Ricoh GR Positive, Classic Chrome-style).

**Ricoh Caplio GX100**

- 6 opsi WB: AUTO, OUTDOORS, CLOUDY, INCANDESCENT LAMP, FLUORESCENT LAMP, MANUAL SETTINGS (M) sekali-tekan. Tanpa entri Kelvin dan tanpa kotak shift R/B (manual hlm. 101–103).
- WB-BKT (hlm. 94): tiga eksposur — merah, WB saat ini, kebiruan; tidak berfungsi di mode B&W, dengan flash, di RAW, multi-shot, atau auto bracket.
- `IMG SET` (hlm. 91–92): HARD, NORMAL, SOFT, B&W, SEPIA, SETTING1/2; 5 level Contrast/Sharpness/ColorDepth di SETTING; dua slot `MY1`/`MY2`.
- RAW `.DNG` (hlm. 81–82): ±14,4 MB per foto, JPEG pendamping; `IMG SET` hanya mengenai JPEG.
- Mode dial: AUTO, P, A, M, MY1, MY2, SCENE, MOVIE; `S-CONT` 16 frame/2 s, `INTERVAL` 5 s–3 jam.
- 12 resep film memakai tabel `IMG SET` (C/S/Col) + WB/ISO/EV; tidak ada angka shift karena kamera tidak punya shift.

---

## 9. Untuk sesi berikutnya / Notes for the next AI

- Baca [`CARA_UPDATE.md`](CARA_UPDATE.md) sebelum mengubah apa pun.
- Jangan mengubah arah desain: kertas krem `#F6ECE0`, kartu `#FBF6EF`, aksen merah `#D13B32` dan mustard `#E5B25D`, display **Fredoka**, body **Nunito**, border tebal + bayangan keras.
- Jangan menambah dependensi, script, atau proses build. Widget baru harus CSS-only (radio/checkbox + `:has()`) dan punya padanan `id-`/`en-`.
- Setiap perubahan konten wajib muncul di versi ID dan EN.
- [`XM1_FILMSIM_UNLOCK.md`](XM1_FILMSIM_UNLOCK.md) adalah laporan firmware eksperimental, bukan resep stok. Jangan menambahkan file firmware, byte patch, alamat internal, data kalibrasi, atau log mentah ke repo; setiap hasil uji baru harus diberi tanggal dan label tingkat bukti yang jelas. Di situs, laporan yang sama tampil di `fujifilm_xm1/unlock/` dan ditautkan dari menu **Firmware eksperimen** di semua halaman; jaga agar isinya tetap sinkron dengan berkas `docs/`.
- Setelah perubahan: uji lokal (termasuk 390 px dan anchor muat dingin), commit dengan pesan jelas, push `main`, lalu cek situs live dengan hard refresh.
