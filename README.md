# 📷 cam_receipt

> **Resep setingan kamera & ringkasan buku manual — dalam satu tempat.**
> **Camera setting recipes & distilled camera manuals — all in one place.**

[![Live Site](https://img.shields.io/badge/🌐_Live_Site-h4f1nd.github.io%2Fcam__receipt-E24A33?style=for-the-badge)](https://h4f1nd.github.io/cam_receipt/)
[![Ricoh GX100](https://img.shields.io/badge/📘_Ricoh_GX100-Buka_Panduan-56A8D8?style=for-the-badge)](https://h4f1nd.github.io/cam_receipt/ricoh_gx100/)
[![Fujifilm X-M1](https://img.shields.io/badge/📘_Fujifilm_X--M1-Buka_Panduan-56A8D8?style=for-the-badge)](https://h4f1nd.github.io/cam_receipt/fujifilm_xm1/)
[![License](https://img.shields.io/badge/License-MIT-0E1013?style=for-the-badge)](LICENSE)

**Akses cepat / Quick access**

| Apa / What | Tautan / Link |
|---|---|
| Situs utama / Home | <https://h4f1nd.github.io/cam_receipt/> |
| Panduan Ricoh GX100 (ID/EN) | <https://h4f1nd.github.io/cam_receipt/ricoh_gx100/> |
| Panduan Fujifilm X-M1 (ID/EN) | <https://h4f1nd.github.io/cam_receipt/fujifilm_xm1/> |
| Source code di GitHub | <https://github.com/h4f1nd/cam_receipt> |
| Cara update / Update guide | [docs/CARA_UPDATE.md](docs/CARA_UPDATE.md) |

---

## 🇮🇩 Bahasa Indonesia

### Apa itu `cam_receipt`?

`cam_receipt` adalah **buku resep setingan kamera**. Setiap kamera memiliki satu subfolder yang berisi dua hal utama:

1. **Resep setingan** — kombinasi aperture, shutter speed, ISO, white balance, exposure compensation, dan profil warna (`IMG SET` di GX100, simulasi film di X-M1) yang siap dipakai untuk genre tertentu maupun untuk meniru karakter film analog.
2. **Ringkasan buku manual** — penjelasan fitur kamera yang dipadatkan dari manual resmi, ditulis agar cepat dicari saat sedang memotret.

Root repository ini adalah **katalog dan panduan umum**, sedangkan subfolder seperti [`ricoh_gx100/`](ricoh_gx100/) dan [`fujifilm_xm1/`](fujifilm_xm1/) adalah **resep dan manual khusus untuk masing-masing kamera**.

Saat ini ada dua kamera dan **28 resep** yang seluruhnya bisa dimasukkan ke kamera standar:

| Kamera | Sensor | Karakter warna | Resep |
|---|---|---|---|
| Ricoh Caplio GX100 (2007) | 10 MP CCD 1/1.75" | Profil `IMG SET`, 2 slot | 12 |
| Fujifilm X-M1 (2013) | 16,3 MP APS-C X-Trans CMOS I | 5 simulasi film bawaan (stok) | 16 |

### Tujuan project

- **Praktis di lapangan.** Semua nilai setingan ditulis eksplisit, bukan sekadar teori.
- **Tidak perlu membalik 200 halaman manual.** Fitur penting dijelaskan singkat, lengkap dengan rujukan halaman manual aslinya.
- **Satu kamera, satu rumah.** Resep tiap kamera tidak tercampur dengan kamera lain, tetapi katalog di halaman depan menyatukan keduanya.
- **Jujur soal hardware.** Kalau sebuah kamera tidak punya suatu fitur, panduannya mengatakan begitu dan menawarkan pengganti yang benar-benar ada di menu.
- **Dwibahasa.** Setiap panduan dapat dibaca dalam Bahasa Indonesia dan English, tanpa JavaScript.
- **Mudah diakses.** Tersedia sebagai situs statis (GitHub Pages) dan tetap bisa dibuka offline karena panduan utama berupa satu file HTML mandiri plus folder `fonts/` bersama.
- **Mudah dirawat.** Struktur folder, template, dan alur update disediakan agar penambahan kamera atau resep baru tidak membingungkan.

### Struktur repository

```text
cam_receipt/
├── index.html                     # Halaman depan: katalog dua kamera
├── 404.html                       # Halaman 404 kustom
├── styles.css                     # Sistem desain stiker/scrapbook (semua halaman)
├── README.md                      # Dokumen ini (tujuan, struktur, alur)
├── LICENSE                        # Lisensi MIT
├── robots.txt / sitemap.xml       # SEO dasar untuk GitHub Pages
├── fonts/                         # Font lokal Fredoka + Nunito, SIL OFL (semua halaman)
├── docs/
│   ├── CARA_UPDATE.md             # Alur update & publish (ID/EN)
│   ├── PROJECT_CONTINUITY.md      # Status, invariant, fakta terverifikasi
│   └── TEMPLATE_README_KAMERA.md  # Template untuk kamera baru
├── ricoh_gx100/
│   ├── index.html                 # Panduan GX100 (ID/EN)
│   ├── README.md                  # Resep + ringkasan manual GX100
│   └── images/
│       ├── gx100-hero.jpg
│       ├── gx100-img-set-profiles.jpg
│       └── gx100-film-simulations.jpg
└── fujifilm_xm1/
    ├── index.html                 # Panduan X-M1 (ID/EN)
    ├── README.md                  # Resep + ringkasan manual X-M1
    └── images/
        ├── xm1-hero.jpg
        ├── xm1-scene-night.jpg
        ├── xm1-scene-street.jpg
        └── xm1-scene-coast.jpg
```

### Cara memakai situs

1. Buka <https://h4f1nd.github.io/cam_receipt/>.
2. Pilih kamera: **Ricoh GX100** atau **Fujifilm X-M1**.
3. Di dalam panduan, gunakan tombol **ID / EN** di kanan atas. Pilihan bahasa juga tersimpan di URL (misalnya `…/fujifilm_xm1/#en-recipes`), jadi tautan bisa dibagikan langsung ke bagian tertentu.
4. Mulai dari bagian **Mulai di sini** untuk empat langkah cepat, lalu buka daftar resep (**12 resep** di GX100, **16 resep** di X-M1) untuk nilai lengkap tiap look.
5. Simpan look favorit ke mode **C** (X-M1, satu slot) atau **MY1 / MY2** (GX100, dua slot) agar bisa dipanggil instan.

Tampilan memakai gaya stiker/scrapbook: kertas krem berbintik, kartu bergaris tebal dengan bayangan keras, font Fredoka + Nunito yang di-host sendiri, dan widget tanpa JavaScript (checklist resep, lookup Kelvin/WB, filter simulasi, kuis, chooser `IMG SET` GX100).

### Alur update (ringkas)

```text
Ide / resep baru
   ↓
Riset dan cek manual resmi (jangan mengarang nilai menu)
   ↓
Edit panduan HTML (versi ID dan EN)
   ↓
Perbarui README kamera + tabel resep
   ↓
Uji di browser lokal + jalankan validator tautan/nilai
   ↓
git add → git commit → git push
   ↓
GitHub Pages men-deploy otomatis (± 1 menit)
```

Panduan langkah demi langkah, checklist, dan cara rollback ada di **[docs/CARA_UPDATE.md](docs/CARA_UPDATE.md)**.

### Dokumentasi

| Dokumen | Isi |
|---|---|
| [docs/CARA_UPDATE.md](docs/CARA_UPDATE.md) | Cara memperbarui resep, menambah kamera, menguji, publish, dan troubleshooting |
| [docs/TEMPLATE_README_KAMERA.md](docs/TEMPLATE_README_KAMERA.md) | Template README siap salin untuk kamera baru |
| [docs/PROJECT_CONTINUITY.md](docs/PROJECT_CONTINUITY.md) | Status project, keputusan yang harus dijaga, dan langkah berikutnya |
| [docs/XM1_FILMSIM_UNLOCK.md](docs/XM1_FILMSIM_UNLOCK.md) | Laporan riset eksperimental: unlock PRO Neg. Std/Hi dengan firmware 1.50 yang dimodifikasi — bukan resep kamera standar |
| [ricoh_gx100/README.md](ricoh_gx100/README.md) | Dokumentasi lengkap resep & manual Ricoh Caplio GX100 |
| [fujifilm_xm1/README.md](fujifilm_xm1/README.md) | Dokumentasi lengkap resep & manual Fujifilm X-M1 |

### Prinsip penulisan

- **Sumber jelas.** Setiap klaim fitur merujuk ke manual resmi atau spesifikasi pabrikan.
- **Nilai eksplisit.** Tulis `F5.6`, `ISO 400`, `EV -0.3` — bukan "gunakan aperture sedang".
- **Terverifikasi.** Sebelum sebuah resep dipublikasikan, setiap nama menu, rentang nilai, dan batas ISO dicocokkan dengan kamera/manualnya. Kalau tidak bisa diverifikasi, tulis sebagai estimasi.
- **Jujur pada gambar.** Foto atau render yang merupakan ilustrasi diberi keterangan "ilustrasi", bukan diklaim sebagai hasil kamera.
- **Jujur soal white balance.** Kamera yang tidak punya entri Kelvin atau grid shift ditulis apa adanya; angka Kelvin hanya tampil sebagai pendekatan berlabel. X-M1 stok hanya punya 5 simulasi film bawaan; GX100 hanya punya 6 opsi WB + sekali-tekan M.
- **Dua bahasa, satu isi.** Perubahan di versi ID wajib diikuti versi EN, dan sebaliknya.
- **Tanpa JavaScript.** Bahasa, navigasi, checklist, lookup, kuis, dan tautan bagian bekerja dengan CSS dan anchor biasa; panduan tetap ringan, aman, dan bisa dibuka offline.
- **Gambar relatif + lazy-load.** Hindari base64 di dalam HTML agar halaman cepat dibuka.
- **Tanpa data pribadi.** Tidak ada path lokal, token, atau informasi pribadi di dalam repository maupun riwayat git.

### Catatan & disclaimer

- Project ini adalah catatan pengguna independen dan **tidak berafiliasi** dengan Ricoh maupun Fujifilm.
- Nama produk, merek, dan kutipan manual adalah milik pemegang hak masing-masing.
- Resep bersifat **titik awal**; kondisi cahaya, lensa, dan selera tetap menentukan hasil akhir.
- Gambar ilustrasi di repository ini digunakan untuk memperjelas karakter visual, bukan reproduksi foto resmi pabrikan.
- Laporan unlock simulasi film X-M1 membahas firmware modifikasi eksperimental. Itu **bukan** resep kamera standar; 28 resep di situs ini tetap bisa dimasukkan ke kamera stok.

---

## 🇬🇧 English

### What is `cam_receipt`?

`cam_receipt` is a **camera settings recipe book**. Each camera gets its own subfolder containing two things:

1. **Setting recipes** — ready-to-use combinations of aperture, shutter speed, ISO, white balance, exposure compensation, and colour profiles (`IMG SET` on the GX100, film simulations on the X-M1) for specific genres and classic film looks.
2. **Manual digests** — condensed explanations of the camera's features, distilled from the official manual so you can find an answer quickly while shooting.

The repository root is the **catalogue and general guide**, while subfolders such as [`ricoh_gx100/`](ricoh_gx100/) and [`fujifilm_xm1/`](fujifilm_xm1/) hold the **recipes and manual notes for each specific camera**.

There are currently two cameras and **28 recipes**, all enterable on a stock camera:

| Camera | Sensor | Colour system | Recipes |
|---|---|---|---|
| Ricoh Caplio GX100 (2007) | 10 MP CCD, 1/1.75" | `IMG SET` profiles, 2 slots | 12 |
| Fujifilm X-M1 (2013) | 16.3 MP APS-C X-Trans CMOS I | 5 built-in film simulations (stock) | 16 |

### Project goals

- **Field-ready.** Every setting is written as an explicit value, not vague theory.
- **No more flipping through a 200-page manual.** Key features are summarised with references to the original manual pages.
- **One camera, one home.** Recipes for different cameras never get mixed together, while the front page still puts both in one catalogue.
- **Honest about hardware.** If a camera lacks a feature, the guide says so and offers a replacement that really exists in its menus.
- **Bilingual by design.** Every guide is readable in Indonesian and English, without JavaScript.
- **Easy to access.** Published as a static site on GitHub Pages, while the main guide remains a self-contained HTML file plus a shared `fonts/` folder that work offline.
- **Easy to maintain.** A clear folder structure, template, and update workflow make new cameras and recipes painless to add.

### Repository layout

```text
cam_receipt/
├── index.html                     # Landing page: two-camera catalogue
├── 404.html                       # Custom 404 page
├── styles.css                     # Sticker/scrapbook design system (all pages)
├── README.md                      # This document (purpose, structure, workflow)
├── LICENSE                        # MIT license
├── robots.txt / sitemap.xml       # Basic SEO for GitHub Pages
├── fonts/                         # Self-hosted Fredoka + Nunito, SIL OFL (all pages)
├── docs/
│   ├── CARA_UPDATE.md             # Update & publish workflow (ID/EN)
│   ├── PROJECT_CONTINUITY.md      # Status, invariants, verified facts
│   └── TEMPLATE_README_KAMERA.md  # Template for a new camera
├── ricoh_gx100/
│   ├── index.html                 # GX100 guide (ID/EN)
│   ├── README.md                  # GX100 recipes + manual digest
│   └── images/
│       ├── gx100-hero.jpg
│       ├── gx100-img-set-profiles.jpg
│       └── gx100-film-simulations.jpg
└── fujifilm_xm1/
    ├── index.html                 # X-M1 guide (ID/EN)
    ├── README.md                  # X-M1 recipes + manual digest
    └── images/
        ├── xm1-hero.jpg
        ├── xm1-scene-night.jpg
        ├── xm1-scene-street.jpg
        └── xm1-scene-coast.jpg
```

### How to use the site

1. Open <https://h4f1nd.github.io/cam_receipt/>.
2. Pick a camera: **Ricoh GX100** or **Fujifilm X-M1**.
3. Inside the guide, use the **ID / EN** buttons at the top right. The language is stored in the URL (for example `…/fujifilm_xm1/#en-recipes`), so links can point straight at a section.
4. Start with **Start here** for the four-step quick guide, then open the recipe list (**12 recipes** on the GX100, **16 recipes** on the X-M1) for the full values of every look.
5. Save a favourite look to **C** mode (X-M1, one slot) or **MY1 / MY2** (GX100, two slots) for instant recall.

The visual style is sticker/scrapbook: dotted cream paper, thick-bordered cards with hard shadows, self-hosted Fredoka + Nunito type, and zero-JavaScript widgets (recipe checklists, Kelvin/WB lookups, simulation filter, quiz, GX100 `IMG SET` chooser).

### Update workflow (short version)

```text
New idea / recipe
   ↓
Research and check the official manual (never invent menu values)
   ↓
Edit the HTML guide (both ID and EN)
   ↓
Update the camera README + recipe tables
   ↓
Test locally + run the link/value checks
   ↓
git add → git commit → git push
   ↓
GitHub Pages deploys automatically (~1 minute)
```

The full step-by-step guide, checklist, and rollback instructions live in **[docs/CARA_UPDATE.md](docs/CARA_UPDATE.md)**.

### Documentation

| Document | Contents |
|---|---|
| [docs/CARA_UPDATE.md](docs/CARA_UPDATE.md) | How to update recipes, add a camera, test, publish, and troubleshoot |
| [docs/TEMPLATE_README_KAMERA.md](docs/TEMPLATE_README_KAMERA.md) | Copy-ready README template for a new camera |
| [docs/PROJECT_CONTINUITY.md](docs/PROJECT_CONTINUITY.md) | Project status, invariants, and next steps |
| [docs/XM1_FILMSIM_UNLOCK.md](docs/XM1_FILMSIM_UNLOCK.md) | Experimental research report: PRO Neg. Std/Hi unlock with modified 1.50 firmware — not a stock-camera recipe |
| [ricoh_gx100/README.md](ricoh_gx100/README.md) | Full recipe & manual documentation for the Ricoh Caplio GX100 |
| [fujifilm_xm1/README.md](fujifilm_xm1/README.md) | Full recipe & manual documentation for the Fujifilm X-M1 |

### Editorial principles

- **Cite the source.** Every feature claim references the official manual or manufacturer specification.
- **Use explicit values.** Write `F5.6`, `ISO 400`, `EV -0.3` — not "use a medium aperture".
- **Verify before publishing.** Every menu name, value range, and ISO limit is checked against the camera or its manual. If it cannot be verified, it is labelled as an estimate.
- **Be honest about images.** Photos or renders that are illustrations are captioned as such, never presented as camera output.
- **Be honest about white balance.** Cameras without Kelvin entry or a shift grid are described as they are; Kelvin figures appear only as labelled approximations. The stock X-M1 has only 5 built-in film simulations; the GX100 has only 6 WB options plus one-push M.
- **Two languages, one content.** Every Indonesian change must be mirrored in English, and vice versa.
- **No JavaScript.** Language switching, navigation, checklists, lookups, the quiz, and section links work with plain CSS and anchors; the guides stay light, safe, and usable offline.
- **Relative, lazy-loaded images.** Avoid base64 inside HTML so pages load quickly.
- **No personal data.** No local paths, tokens, or private information in the repository or its history.

### Notes & disclaimer

- This is an independent user project and is **not affiliated** with Ricoh or Fujifilm.
- Product names, trademarks, and manual quotations belong to their respective owners.
- Recipes are **starting points**; lighting, lens sample variation, and personal taste still shape the final image.
- Illustrative images are used to demonstrate visual character, not to reproduce official manufacturer photography.
- The X-M1 film-simulation unlock report covers experimental modified firmware. It is **not** a stock-camera recipe; all 28 recipes on this site remain usable on stock cameras.

---

## Lisensi / License

Kode situs dan dokumentasi: **MIT** — lihat [LICENSE](LICENSE). Nama merek dan rujukan manual tetap milik pemegang hak masing-masing.
Site code and documentation: **MIT** — see [LICENSE](LICENSE). Brand names and manual references remain the property of their respective owners.
