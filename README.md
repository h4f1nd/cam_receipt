# 📷 cam_receipt

> **Resep setingan kamera & ringkasan buku manual — dalam satu tempat.**
> **Camera setting recipes & distilled camera manuals — all in one place.**

[![Live Site](https://img.shields.io/badge/🌐_Live_Site-h4f1nd.github.io%2Fcam__receipt-E24A33?style=for-the-badge)](https://h4f1nd.github.io/cam_receipt/)
[![Ricoh GX100](https://img.shields.io/badge/📘_Ricoh_GX100-Buka_Panduan-56A8D8?style=for-the-badge)](https://h4f1nd.github.io/cam_receipt/ricoh_gx100/)
[![License](https://img.shields.io/badge/License-MIT-0E1013?style=for-the-badge)](LICENSE)

**Akses cepat / Quick access**

| Apa / What | Tautan / Link |
|---|---|
| Situs utama / Home | <https://h4f1nd.github.io/cam_receipt/> |
| Panduan Ricoh GX100 (ID/EN) | <https://h4f1nd.github.io/cam_receipt/ricoh_gx100/> |
| Source code di GitHub | <https://github.com/h4f1nd/cam_receipt> |
| Cara update / Update guide | [docs/CARA_UPDATE.md](docs/CARA_UPDATE.md) |

---

## 🇮🇩 Bahasa Indonesia

### Apa itu `cam_receipt`?

`cam_receipt` adalah **buku resep setingan kamera**. Setiap kamera memiliki satu subfolder yang berisi dua hal utama:

1. **Resep setingan** — kombinasi aperture, shutter speed, ISO, white balance, exposure compensation, dan profil warna (`IMG SET`) yang siap dipakai untuk genre tertentu maupun untuk meniru karakter film analog.
2. **Ringkasan buku manual** — penjelasan fitur kamera yang dipadatkan dari manual resmi, ditulis agar cepat dicari saat sedang memotret.

Jadi, root repository ini adalah **katalog dan panduan umum**, sedangkan subfolder seperti [`ricoh_gx100/`](ricoh_gx100/) adalah **resep dan manual khusus untuk kamera tersebut**.

### Tujuan project

- **Praktis di lapangan.** Semua nilai setingan ditulis eksplisit, bukan sekadar teori.
- **Tidak perlu membalik 200 halaman manual.** Fitur penting dijelaskan singkat, lengkap dengan rujukan halaman manual aslinya.
- **Satu kamera, satu rumah.** Resep tiap kamera tidak tercampur dengan kamera lain.
- **Dwibahasa.** Setiap panduan dapat dibaca dalam Bahasa Indonesia dan English.
- **Mudah diakses.** Tersedia sebagai situs statis (GitHub Pages) dan tetap bisa dibuka offline karena panduan utama berupa satu file HTML mandiri.
- **Mudah dirawat.** Struktur folder, template, dan alur update disediakan agar penambahan kamera atau resep baru tidak membingungkan.

### Struktur repository

```text
cam_receipt/
├── index.html                     # Halaman depan: katalog kamera
├── 404.html                       # Halaman 404 kustom
├── README.md                      # Dokumen ini (tujuan, struktur, alur)
├── LICENSE                        # Lisensi MIT
├── robots.txt / sitemap.xml       # SEO dasar untuk GitHub Pages
├── docs/
│   ├── CARA_UPDATE.md             # Alur update & publish (ID/EN)
│   └── TEMPLATE_README_KAMERA.md  # Template untuk kamera baru
└── ricoh_gx100/
    ├── index.html                 # Panduan interaktif GX100 (ID/EN)
    ├── README.md                  # Resep + ringkasan manual GX100
    └── images/
        ├── gx100-hero.jpg
        ├── gx100-img-set-profiles.jpg
        └── gx100-film-simulations.jpg
```

### Cara memakai situs

1. Buka <https://h4f1nd.github.io/cam_receipt/>.
2. Pilih kamera yang ingin dipakai.
3. Di dalam panduan, klik **Bahasa Indonesia** atau **English** di bagian atas halaman.
4. Cari bagian **Resep Genre** untuk setingan harian, atau **12 Simulasi Film** untuk karakter warna analog.
5. Simpan dua resep favorit ke **MY1 / MY2** pada dial kamera agar bisa dipanggil instan.

### Alur update (ringkas)

```text
Ide / resep baru
   ↓
Edit panduan HTML (versi ID dan EN)
   ↓
Perbarui README kamera + tabel resep
   ↓
Uji di browser lokal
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
| [ricoh_gx100/README.md](ricoh_gx100/README.md) | Dokumentasi lengkap resep & manual Ricoh Caplio GX100 |

### Prinsip penulisan

- **Sumber jelas.** Setiap klaim fitur merujuk ke manual resmi atau spesifikasi pabrikan.
- **Nilai eksplisit.** Tulis `F5.6`, `ISO 400`, `EV -0.3` — bukan "gunakan aperture sedang".
- **Dua bahasa, satu isi.** Perubahan di versi ID wajib diikuti versi EN, dan sebaliknya.
- **Tanpa JavaScript.** Panduan tetap ringan, aman, dan bisa dibuka offline.
- **Gambar relatif + lazy-load.** Hindari base64 di dalam HTML agar halaman cepat dibuka.

### Catatan & disclaimer

- Project ini adalah catatan pengguna independen dan **tidak berafiliasi** dengan Ricoh.
- Nama produk, merek, dan kutipan manual adalah milik pemegang hak masing-masing.
- Resep bersifat **titik awal**; kondisi cahaya, lensa, dan selera tetap menentukan hasil akhir.
- Gambar ilustrasi di repository ini digunakan untuk memperjelas karakter visual, bukan reproduksi foto resmi pabrikan.

---

## 🇬🇧 English

### What is `cam_receipt`?

`cam_receipt` is a **camera settings recipe book**. Each camera gets its own subfolder containing two things:

1. **Setting recipes** — ready-to-use combinations of aperture, shutter speed, ISO, white balance, exposure compensation, and colour profiles (`IMG SET`) for specific genres and classic film looks.
2. **Manual digests** — condensed explanations of the camera's features, distilled from the official manual so you can find an answer quickly while shooting.

The repository root is the **catalogue and general guide**, while a subfolder such as [`ricoh_gx100/`](ricoh_gx100/) holds the **recipes and manual notes for that specific camera**.

### Project goals

- **Field-ready.** Every setting is written as an explicit value, not vague theory.
- **No more flipping through a 200-page manual.** Key features are summarised with references to the original manual pages.
- **One camera, one home.** Recipes for different cameras never get mixed together.
- **Bilingual by design.** Every guide is readable in Indonesian and English.
- **Easy to access.** Published as a static site on GitHub Pages, while the main guide remains a self-contained HTML file that works offline.
- **Easy to maintain.** A clear folder structure, template, and update workflow make new cameras and recipes painless to add.

### Repository layout

```text
cam_receipt/
├── index.html                     # Landing page: camera catalogue
├── 404.html                       # Custom 404 page
├── README.md                      # This document (purpose, structure, workflow)
├── LICENSE                        # MIT license
├── robots.txt / sitemap.xml       # Basic SEO for GitHub Pages
├── docs/
│   ├── CARA_UPDATE.md             # Update & publish workflow (ID/EN)
│   └── TEMPLATE_README_KAMERA.md  # Template for a new camera
└── ricoh_gx100/
    ├── index.html                 # Interactive GX100 guide (ID/EN)
    ├── README.md                  # GX100 recipes + manual digest
    └── images/
        ├── gx100-hero.jpg
        ├── gx100-img-set-profiles.jpg
        └── gx100-film-simulations.jpg
```

### How to use the site

1. Open <https://h4f1nd.github.io/cam_receipt/>.
2. Pick a camera.
3. Inside the guide, click **Bahasa Indonesia** or **English** at the top of the page.
4. Use **Genre Settings** for everyday shooting or **12 Film Simulations** for analog colour character.
5. Save your two favourite recipes to **MY1 / MY2** on the mode dial for instant recall.

### Update workflow (short version)

```text
New idea / recipe
   ↓
Edit the HTML guide (both ID and EN)
   ↓
Update the camera README + recipe tables
   ↓
Test locally in a browser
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
| [ricoh_gx100/README.md](ricoh_gx100/README.md) | Full recipe & manual documentation for the Ricoh Caplio GX100 |

### Editorial principles

- **Cite the source.** Every feature claim references the official manual or manufacturer specification.
- **Use explicit values.** Write `F5.6`, `ISO 400`, `EV -0.3` — not "use a medium aperture".
- **Two languages, one content.** Every Indonesian change must be mirrored in English, and vice versa.
- **No JavaScript.** The guide stays light, safe, and usable offline.
- **Relative, lazy-loaded images.** Avoid base64 inside HTML so pages load quickly.

### Notes & disclaimer

- This is an independent user project and is **not affiliated** with Ricoh.
- Product names, trademarks, and manual quotations belong to their respective owners.
- Recipes are **starting points**; lighting, lens sample variation, and personal taste still shape the final image.
- Illustrative images are used to demonstrate visual character, not to reproduce official manufacturer photography.

---

## Lisensi / License

Kode situs dan dokumentasi: **MIT** — lihat [LICENSE](LICENSE). Nama merek dan rujukan manual tetap milik pemegang hak masing-masing.
Site code and documentation: **MIT** — see [LICENSE](LICENSE). Brand names and manual references remain the property of their respective owners.
