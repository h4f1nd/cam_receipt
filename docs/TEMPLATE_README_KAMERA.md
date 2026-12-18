# 📸 [Nama Kamera] — Resep & Manual Ringkas
# [Camera Name] — Recipes & Manual Digest

![Nama kamera](images/hero.jpg)

[![Buka Panduan](https://img.shields.io/badge/🌐_Buka_Panduan-[folder_kamera]-E24A33?style=for-the-badge)](https://h4f1nd.github.io/cam_receipt/[folder_kamera]/)
[![Kembali](https://img.shields.io/badge/🏠_cam__receipt-Katalog-0E1013?style=for-the-badge)](../README.md)
[![License](https://img.shields.io/badge/License-MIT-56A8D8?style=for-the-badge)](../LICENSE)

> **ID:** Folder ini berisi resep setingan siap pakai dan ringkasan manual untuk **[Nama Kamera]**.
>
> **EN:** This folder contains ready-to-shoot recipes and a manual digest for the **[Camera Name]**.

**Panduan interaktif / Interactive guide:** `https://h4f1nd.github.io/cam_receipt/[folder_kamera]/`  
**File sumber / Source file:** [`index.html`](index.html) · **Gambar / Images:** `images/`

---

## Daftar Isi / Contents

- [Tujuan / Purpose](#tujuan--purpose)
- [Ringkasan kamera / Camera at a glance](#ringkasan-kamera--camera-at-a-glance)
- [Batas hardware / Hardware limits](#batas-hardware--hardware-limits)
- [Resep genre / Genre recipes](#resep-genre--genre-recipes)
- [Resep warna & film / Colour & film recipes](#resep-warna--film-recipes)
- [White balance & Kelvin](#white-balance--kelvin)
- [Cara memakai / How to use](#cara-memakai--how-to-use)
- [Peta kontrol / Control map](#peta-kontrol--control-map)
- [Catatan teknis / Technical notes](#catatan-teknis--technical-notes)
- [Cara update / How to update](#cara-update--how-to-update)
- [Sumber / Sources](#sumber--sources)

---

## Tujuan / Purpose

**ID:** Jelaskan dalam 2–3 kalimat: kamera ini cocok untuk apa, resep apa yang disediakan, dan fitur manual apa yang paling berguna di lapangan.

**EN:** Explain in 2–3 sentences: what this camera is good for, which recipes are included, and which manual features are most useful in the field.

---

## Ringkasan kamera / Camera at a glance

| Spesifikasi / Spec | Nilai / Value |
|---|---|
| Sensor | ... |
| Lensa / Lens | ... |
| ISO | ... |
| Shutter | ... |
| Format / Formats | ... |
| Daya / Power | ... |

---

## Batas hardware / Hardware limits

**ID:** Daftar fitur yang **tidak** dimiliki kamera dan pengganti yang benar-benar ada di menunya. Ini mencegah resep mengandalkan setingan yang tidak mungkin. Sertakan juga batas white balance: apakah kamera punya entri Kelvin, slider, atau grid shift R/B.

**EN:** List the features the camera **does not** have and the real menu alternative. This stops recipes from relying on impossible settings. Also state the white-balance limits: whether the camera has Kelvin entry, a slider, or an R/B shift grid.

- ...
- ...

---

## Resep genre / Genre recipes

| Genre | Mode & eksposur / exposure | Fokus & metering | Warna, zoom & tips |
|---|---|---|---|
| **Landscape** | `A` · `F...` · `ISO ...` · `EV ...` | `...` · `...` | `... mm` · WB `...` · profil `...` |
| **Portrait** | ... | ... | ... |
| **Street** | ... | ... | ... |
| **Macro** | ... | ... | ... |
| **Night** | ... | ... | ... |
| **Documents** | ... | ... | ... |

> **ID:** Sebutkan cara menyimpan resep ke memori kustom kamera (mis. `MY1`/`MY2`, atau mode `C`).
> **EN:** Mention how to save recipes to the camera's custom memory (e.g. `MY1`/`MY2`, or `C` mode).

---

## Resep warna & film / Colour & film recipes

| Nama / Name | Profil / Profile | WB · ISO · EV | Karakter (ID) | Character (EN) |
|---|---|---|---|---|
| **Recipe 1** | `...` | `...` · `...` · `...` | ... | ... |
| **Recipe 2** | `...` | `...` · `...` · `...` | ... | ... |
| **Recipe 3** | `...` | `...` · `...` · `...` | ... | ... |

> **ID:** Tandai look yang meniru kamera/fitur lain sebagai **tiruan**, bukan profil bawaan.
> **EN:** Mark looks that imitate another camera or feature as **look-alikes**, not built-in profiles.

---

## White balance & Kelvin

**ID:** Tulis nama preset WB persis seperti di menu kamera (mis. AUTO, FINE, SHADE, INCANDESCENT) dan apakah kamera punya entri Kelvin atau tidak. Jika tidak, tambahkan tabel padanan Kelvin → preset sebagai **pendekatan**, dengan label jelas bahwa kamera tidak bisa mengetik angka Kelvin.

**EN:** Write WB preset names exactly as they appear in the camera menu (e.g. AUTO, FINE, SHADE, INCANDESCENT) and state whether the camera has Kelvin entry. If it does not, add a Kelvin → preset lookup table as an **approximation**, clearly labelled as such.

| Label Kelvin (pendekatan) / Kelvin label (approx.) | Preset WB kamera / Camera WB preset | Catatan / Note |
|---|---|---|
| ≤ 3300K | `...` | ... |
| 3300–4600K | `...` | ... |
| 4600–5800K | `...` | ... |
| > 5800K | `...` | ... |

---

## Cara memakai / How to use

**ID:**

1. Pilih resep.
2. Atur profil warna / `Picture Style` / `Film Simulation`.
3. Atur WB, ISO, dan exposure compensation.
4. Pilih mode eksposur dan fokus.
5. Simpan ke memori kustom.
6. Uji dan sesuaikan `EV` ±0.3.

**EN:**

1. Pick a recipe.
2. Set the colour profile / `Picture Style` / `Film Simulation`.
3. Set WB, ISO, and exposure compensation.
4. Choose the exposure and focus modes.
5. Save it to custom memory.
6. Test and fine-tune `EV` by ±0.3.

---

## Peta kontrol / Control map

| Kontrol / Control | Detail |
|---|---|
| Mode dial | ... |
| Fokus / Focus | ... |
| Metering | ... |
| Flash | ... |
| Tombol cepat / Quick buttons | ... |

---

## Catatan teknis / Technical notes

- Panduan utama: `index.html`, satu file, tanpa JavaScript; gaya dari `../styles.css` bersama. / Main guide: `index.html`, single file, no JavaScript; styling comes from the shared `../styles.css`.
- Font disimpan lokal di `../fonts/` — **Fredoka** (display) dan **Nunito** (body), woff2 + SIL OFL — dan dimuat lewat `@font-face` di `styles.css` + `preload`; tidak ada permintaan ke Google Fonts. / Fonts are stored locally in `../fonts/` — **Fredoka** (display) and **Nunito** (body), woff2 + SIL OFL — and loaded via `@font-face` in `styles.css` + `preload`; no Google Fonts requests.
- Widget tanpa JavaScript memakai radio/checkbox + `:has()` (checklist, lookup Kelvin/WB, filter, chooser, kuis), masing-masing punya salinan `id-` dan `en-`. / Zero-JS widgets use radio/checkbox inputs + `:has()` (checklist, Kelvin/WB lookup, filter, chooser, quiz), each with an `id-` and `en-` copy.
- Gambar disimpan di `images/` dan dimuat relatif; ilustrasi diberi keterangan sebagai ilustrasi. / Images live in `images/` and use relative paths; illustrations are captioned as illustrations.
- Encoding: UTF-8 tanpa BOM. / Encoding: UTF-8 without BOM.
- Versi ID dan EN berada dalam satu dokumen. / ID and EN versions live in one document.
- Bahasa memakai prefiks anchor `id-` / `en-` + `body:has(:target[id^="en-"])`, jadi deep link seperti `#en-recipes` tetap membuka bahasa yang benar. Butuh `:has()` (Chrome 105+, Firefox 121+, Safari 15.4+). Anchor memakai `--anchor: 94px` (`scroll-margin-top`), tanpa smooth scroll global. / Language uses `id-` / `en-` anchor prefixes plus `body:has(:target[id^="en-"])`, so deep links such as `#en-recipes` keep the right language. Needs `:has()`. Anchors use `--anchor: 94px` (`scroll-margin-top`) with no global smooth scroll.
- Header situs, breadcrumb, dan tautan kamera lain ada di bagian atas halaman. / The site header, breadcrumb, and camera links live at the top of the page.
- Tidak ada proses build. / No build step.

---

## Cara update / How to update

1. Edit `index.html` pada bagian versi ID **dan** EN.
2. Cocokkan setiap nama menu, rentang nilai, batas ISO, dan fakta WB dengan manual/kamera. Jangan mengarang.
3. Perbarui tabel di README ini, chip indeks, angka jumlah resep (termasuk total di katalog), dan bagian White balance & Kelvin bila ada.
4. Tambahkan baris di **Riwayat versi / Version history**.
5. Uji dengan `python -m http.server 8000` di desktop dan lebar ponsel (390 px), termasuk checkbox, lookup, dan anchor `#en-…`.
6. Periksa anchor `#id-…` / `#en-…`, tautan sumber, dan tidak ada path lokal/token.
7. Commit dan push; GitHub Pages deploy otomatis.

Panduan lengkap: [`../docs/CARA_UPDATE.md`](../docs/CARA_UPDATE.md).  
Full guide: [`../docs/CARA_UPDATE.md`](../docs/CARA_UPDATE.md).

---

## Sumber / Sources

1. [Manual resmi / Official manual](#)
2. [Spesifikasi pabrikan / Manufacturer specifications](#)
3. [Sumber lain / Other references](#)

---

## Riwayat versi / Version history

| Versi | Tanggal | Perubahan |
|---|---|---|
| `1.0.0` | YYYY-MM-DD | Publikasi awal / Initial publication. |
