# 🛠️ Cara Update & Publish / How to Update & Publish

Panduan operasional untuk merawat `cam_receipt`: memperbarui resep, menambah kamera, menguji, mem-publish, dan mengembalikan perubahan bila ada masalah.

Operational guide for maintaining `cam_receipt`: updating recipes, adding cameras, testing, publishing, and rolling back if something goes wrong.

**Repo:** <https://github.com/h4f1nd/cam_receipt>  
**Situs:** <https://h4f1nd.github.io/cam_receipt/>  
**Lokal / Local:** folder clone repository (contoh: `cam_receipt`)

---

## Daftar Isi / Contents

- [Alur besar / Big picture](#alur-besar--big-picture)
- [Prasyarat / Prerequisites](#prasyarat--prerequisites)
- [Skenario A — Update resep yang sudah ada](#skenario-a--update-resep-yang-sudah-ada)
- [Skenario B — Menambah kamera baru](#skenario-b--menambah-kamera-baru)
- [Skenario C — Mengganti gambar](#skenario-c--mengganti-gambar)
- [Uji lokal / Local testing](#uji-lokal--local-testing)
- [Publish ke GitHub Pages](#publish-ke-github-pages)
- [Rollback & pemulihan](#rollback--pemulihan)
- [Troubleshooting](#troubleshooting)
- [Checklist sebelum push](#checklist-sebelum-push)
- [English quick guide](#english-quick-guide)

---

## Alur besar / Big picture

```mermaid
flowchart TD
    A[Ide / resep baru] --> R[Riset & cek manual resmi<br/>nama menu, rentang nilai, batas ISO]
    R --> B[Edit panduan HTML<br/>ID + EN]
    B --> C[Update README kamera<br/>tabel & penjelasan]
    C --> D[Uji lokal + validator<br/>python -m http.server]
    D --> E{Checklist lolos?}
    E -- Belum --> B
    E -- Ya --> F[git add / commit / push]
    F --> G[GitHub Pages build otomatis]
    G --> H[Cek situs live<br/>Ctrl + F5]
```

Prinsipnya: **satu perubahan, dua bahasa, dua tempat.** Setiap resep baru harus muncul di panduan HTML (ID + EN) dan di README kamera.

The rule: **one change, two languages, two places.** Every new recipe must appear in the HTML guide (ID + EN) and in the camera README.

> **Aturan baru / New rule:** jangan pernah mengarang nilai menu. Kalau sebuah setingan tidak bisa diverifikasi di manual atau di kamera, tulis sebagai estimasi atau jangan masukkan. Untuk X-M1, batas DR–ISO (DR200% ≥ ISO 400, DR400% ≥ ISO 800) wajib dicek di setiap resep. Untuk white balance, jangan menulis entri Kelvin atau grid shift pada kamera yang tidak punya (X-M1 dan GX100 hanya punya daftar preset); angka Kelvin hanya boleh muncul sebagai pendekatan yang diberi label.
> Never invent menu values. If a setting cannot be verified in the manual or on the camera, label it as an estimate or leave it out. On the X-M1, the DR–ISO floor (DR200% ≥ ISO 400, DR400% ≥ ISO 800) must be checked for every recipe. For white balance, never claim Kelvin entry or a shift grid on cameras that lack it (the X-M1 and GX100 only have preset lists); Kelvin figures may appear only as labelled approximations.

---

## Prasyarat / Prerequisites

| Kebutuhan / Requirement | Cek dengan / Check with |
|---|---|
| Git | `git --version` |
| GitHub CLI (opsional, untuk repo/Pages) | `gh --version` dan `gh auth status` |
| Python 3 (untuk server lokal) **atau** ekstensi Live Server | `python --version` |
| Browser modern | Chrome / Edge / Firefox |
| Editor yang mendukung UTF-8 | VS Code, Notepad++, dll. |

> **Penting:** file HTML menggunakan **UTF-8 tanpa BOM**. Jangan menyimpan ulang dengan encoding lain, karena karakter seperti `·`, `→`, `∞`, dan `—` bisa rusak.
> **Important:** the HTML uses **UTF-8 without BOM**. Do not re-save with a different encoding, or characters such as `·`, `→`, `∞`, and `—` may break.

---

## Skenario A — Update resep yang sudah ada

Contoh: menambah resep genre “Astrophotography” di GX100 atau mengubah nilai Portra 400 di X-M1.

### 1. Edit panduan HTML

**Ricoh GX100** — buka [`ricoh_gx100/index.html`](../ricoh_gx100/index.html). File ini berisi dua versi dalam satu dokumen:

| Versi | Penanda awal / Start marker | Bagian tabel |
|---|---|---|
| English | `<!-- EN: GENRE RECIPES -->` | `Ready-to-Shoot Genre Settings` |
| Indonesia | `<!-- ID: CONTOH SETINGAN PEMOTRETAN -->` | `Resep Setingan Siap Pakai` |
| English | `<!-- EN: 12 FILM SIMULATIONS -->` | `12 Famous Film Simulation Recipes` |
| Indonesia | `<!-- ID: 12 RESEP SIMULASI FILM -->` | `12 Resep Simulasi Film Analog` |

Tambahkan baris `<tr>` dengan struktur yang sama di **kedua versi**. Contoh baris genre:

```html
<tr>
  <td><strong>Astrophotography</strong></td>
  <td>Mode <span class="mono">M</span> · <span class="mono">F2.5</span> · <span class="mono">15–30 s</span> · <span class="mono">ISO 400–800</span></td>
  <td><span class="mono">MF</span> ke bintang · <span class="mono">MULTI</span></td>
  <td><span class="mono">24 mm</span> · WB <span class="mono">Outdoors</span> · tripod + self-timer 2 s · matikan <span class="mono">SHAKE COR</span></td>
</tr>
```

> Jangan menyalin baris dari versi EN ke ID tanpa menerjemahkan teksnya. Nilai teknis (`F2.5`, `ISO 400`) tetap sama; penjelasan harus mengikuti bahasa masing-masing.

**Fujifilm X-M1** — buka [`fujifilm_xm1/index.html`](../fujifilm_xm1/index.html). Setiap bagian muncul dua kali: blok `id-page` (Indonesia) dan `en-page` (English). Resep berbentuk kartu (`article.recipe`), masing-masing dengan checklist menu dan catatan:

```html
<article class="recipe" id="id-r17">
  <div class="r-top"><span class="r-num">17</span><h3>Nama Look</h3></div>
  <p class="r-sub">Karakter singkat</p>
  <div class="tags"><span class="tag native">native · ASTIA</span><span class="tag min">DR200 · ISO ≥400</span></div>
  <div class="r-line"><span><b>wb</b>AUTO</span><span><b>shift</b>R+2 B−4</span></div>
  <div class="vals">…lima nilai High/Shadow/Color/Sharp/NR…</div>
  <div class="checklist">…baris <label class="chk"><input type="checkbox">…</label>…</div>
  <p class="r-note">Penjelasan singkat.</p>
  <p class="r-tip">Cocok untuk…</p>
</article>
```

Aturan yang tidak boleh dilanggar:

- Nilai tone, color, sharpness, dan NR harus di dalam `−2 … +2`.
- `DR200%` wajib `ISO ≥ 400`; `DR400%` wajib `ISO ≥ 800`.
- Hanya lima simulasi yang boleh dipakai sebagai label native: PROVIA, Velvia, ASTIA, MONOCHROME, SEPIA.
- Look yang meniru fitur kamera lain (Classic Chrome, Leica, Ricoh) harus diberi label `look-alike` / `tiruan`.
- Jangan menulis klaim grain bawaan: X-M1 tidak punya Grain Effect.
- White balance memakai nama preset asli (AUTO, FINE, SHADE, FL-1/2/3, INCANDESCENT, CUSTOM) + shift R/B; jangan menulis entri Kelvin.
- Tambahkan kartu yang sama di `en-r17` dengan teks Inggris, lalu perbarui chip indeks katalog dan angka resep (X-M1 “16”, total katalog “28”).

### 2. Update README kamera

Buka README kamera terkait — [`ricoh_gx100/README.md`](../ricoh_gx100/README.md) atau [`fujifilm_xm1/README.md`](../fujifilm_xm1/README.md) — lalu perbarui tabel yang sesuai:

- **Resep genre / Genre recipes**
- **12 simulasi film / Film simulations**
- **Riwayat versi / Version history** (tambahkan baris versi)

### 3. Jika jumlah resep berubah

Ubah angka resep di **kedua bahasa**: judul bagian, statistik hero, chip indeks, dan teks yang menyebut “16 resep film” (X-M1) atau “12 resep” (GX100). Total di katalog (`index.html`) adalah jumlah keduanya (saat ini **28**), jadi perbarui juga judul/statistik/indeks katalog dan README root. Jika menambah bagian atau widget baru, tambahkan padanan `id-`/`en-` dan aturan CSS-nya di `styles.css`.

### 4. Uji dan publish

Lanjut ke [Uji lokal](#uji-lokal--local-testing), lalu [Publish](#publish-ke-github-pages).

---

## Skenario B — Menambah kamera baru

Contoh: menambahkan `canon_powershot_g7`.

### 1. Buat folder dan salin template

```powershell
cd cam_receipt  # dari folder induk / from the parent folder
New-Item -ItemType Directory -Path canon_powershot_g7\images -Force
Copy-Item docs\TEMPLATE_README_KAMERA.md canon_powershot_g7\README.md
```

### 2. Siapkan panduan HTML

Letakkan panduan kamera di `canon_powershot_g7/index.html`. Jika Anda memakai file HTML mandiri dengan gambar base64:

1. Ekstrak gambar ke `canon_powershot_g7/images/` dengan nama deskriptif.
2. Ganti `src="data:image/jpeg;base64,..."` menjadi `src="images/nama-file.jpg"`.
3. Tambahkan `width`, `height`, `loading="lazy"`, dan `decoding="async"` pada setiap `<img>`.
4. Pastikan tidak ada lagi `data:image` di HTML.

Referensi hasil optimasi: gambar base64 diekstrak ke `images/` dan dikompresi. HTML GX100 turun dari **±6,97 MB menjadi ±126 KB** dan X-M1 dari **±9 MB menjadi ±225 KB**, ditambah satu `styles.css` bersama (±52 KB) untuk seluruh situs.

Gunakan kedua kamera sebagai contoh: GX100 (`ricoh_gx100/`) memakai tabel untuk 12 resep film dan SVG skema, sedangkan X-M1 (`fujifilm_xm1/`) memakai kartu resep dengan checklist. Keduanya memuat `../styles.css` yang sama, ID berawalan `id-` / `en-`, dan widget CSS-only (checkbox/radio + `:has()`). Jika kamera baru tidak punya entri Kelvin atau shift WB, tulis apa adanya dan gunakan pola lookup seperti bagian WB kedua panduan.

### 3. Isi README kamera

Gunakan template, lalu lengkapi:

- Tujuan dan ringkasan kamera
- Spesifikasi kunci
- Resep genre
- Resep film / warna
- Peta kontrol & halaman manual
- Catatan teknis
- Sumber

### 4. Daftarkan kamera di halaman depan

Edit [`index.html`](../index.html) di root. Duplikasi satu blok `<article class="cam">` (ada di blok `id-page` dan `en-page`), lalu ganti:

- judul dan deskripsi,
- tautan `href="canon_powershot_g7/"`,
- gambar sampul (`<img src="canon_powershot_g7/images/..."`),
- label spesifikasi dan tombol “Lihat resep” (perbarui jumlah & anchor sesuai panduan baru).

Tambahkan juga baris kamera baru di tabel **Mulai dari cahaya** dan **Indeks resep** pada kedua bahasa, lalu perbarui angka total resep di judul, statistik hero, dan meta description.

### 5. Update katalog & SEO

- Tambahkan baris kamera di tabel **Struktur repository** pada [`README.md`](../README.md) (versi ID dan EN).
- Tambahkan URL baru ke [`sitemap.xml`](../sitemap.xml).
- Tambahkan tautan kamera baru ke [`404.html`](../404.html).
- Pastikan header situs di setiap panduan memuat tautan ke kamera baru.

### 6. Uji dan publish

```powershell
python -m http.server 8000
# buka http://localhost:8000/
```

Pastikan kartu kamera baru muncul, tautannya bekerja, dan panduan terbuka di desktop maupun ponsel.

---

## Skenario C — Mengganti gambar

1. Simpan gambar baru di folder `images/` kamera terkait. Gunakan nama huruf kecil dan tanda hubung, misalnya `gx100-hero-v2.jpg`.
2. Optimalkan ukuran: lebar maksimal ±1600 px, format JPEG kualitas 80–85, target < 500 KB per gambar bila memungkinkan.
3. Update `src` di HTML. Pertahankan atribut `width`, `height`, `alt`, `loading="lazy"`, dan `decoding="async"`.
4. Untuk gambar hero, gunakan `fetchpriority="high"` dan **tanpa** `loading="lazy"` agar terlihat cepat.
5. Hapus gambar lama hanya jika tidak dipakai lagi di halaman lain.

> **Kenapa bukan base64?** Base64 menambah ukuran HTML ±33% dan membuat seluruh halaman berat sebelum gambar pertama tampil. File gambar terpisah bisa di-cache browser, di-lazy-load, dan dipakai ulang oleh versi ID/EN.

Font tidak perlu diubah saat mengganti gambar. Kedua keluarga font (Fredoka + Nunito) disimpan di `fonts/` (woff2, SIL OFL) dan dirujuk setiap halaman lewat `@font-face` + `preload` di `styles.css` / `<head>`; jangan mengganti tautannya kembali ke Google Fonts, karena font lokal membuat halaman tetap cepat, bebas permintaan pihak ketiga, dan tidak bergeser saat dimuat.

> **Why not base64?** Base64 inflates HTML by ~33% and forces the whole page to download before the first image appears. Separate image files are browser-cacheable, lazy-loadable, and reusable across ID/EN versions.

> **Catatan teknis:** `Nunito` (body) memakai `font-display: optional` supaya tautan `#bagian` tidak bergeser di kunjungan pertama; `Fredoka` (display) memakai `swap` agar judul selalu tampil, dan tingginya dikompensasi lewat `--anchor: 94px` (`scroll-margin-top` pada target). Tidak ada `scroll-behavior: smooth` global agar pendaratan anchor deterministik. Kalau ukuran header/TOC atau jumlah teks di atas anchor berubah banyak, ukur ulang dan sesuaikan `--anchor`.
> **Technical note:** `Nunito` (body) uses `font-display: optional` so `#section` links do not shift on a first visit; `Fredoka` (display) uses `swap` so headings always show, and its height is compensated by `--anchor: 94px` (`scroll-margin-top` on targets). There is no global `scroll-behavior: smooth`, so anchor landings are deterministic. Re-measure `--anchor` if the header/TOC or the text above an anchor changes significantly.

---

## Uji lokal / Local testing

Jalankan dari root repository:

```powershell
# jalankan dari root repository / run from the repository root
python -m http.server 8000
```

Buka:

- `http://localhost:8000/` — halaman katalog
- `http://localhost:8000/ricoh_gx100/` — panduan GX100
- `http://localhost:8000/ricoh_gx100/#en-top` — panduan GX100 versi English
- `http://localhost:8000/fujifilm_xm1/` — panduan X-M1
- `http://localhost:8000/fujifilm_xm1/#en-recipes` — X-M1 versi English, langsung ke resep

Yang perlu dicek:

- [ ] Versi ID dan EN tampil dan bisa saling beralih.
- [ ] Deep link `#en-…` membuka bahasa Inggris dan `#id-…` membuka Bahasa Indonesia, dan bagian mendarat di bawah TOC lengket (`--anchor: 94px`).
- [ ] Semua gambar muncul (tidak ada ikon rusak).
- [ ] Tabel dan kartu resep tidak terpotong di layar ponsel; tidak ada overflow horizontal halaman di 390 px (`scrollWidth === clientWidth`). Tabel lebar bergulir di dalam `.table-wrap`, SVG di dalam `.fig-scroll`.
- [ ] Checklist resep bisa dicentang dan menampilkan stempel “✓ READY / ✓ SIAP”.
- [ ] Chip lookup (Kelvin, `IMG SET`, filter simulasi) mengganti panel dengan benar; kuis hanya menampilkan skor setelah keempat soal dijawab.
- [ ] Tautan internal dan tautan sumber bekerja.
- [ ] Tidak ada teks `data:image` yang tersisa di HTML.
- [ ] Font dimuat dari folder `fonts/` lokal (tidak ada tautan `fonts.googleapis.com`).
- [ ] Tidak ada karakter aneh akibat salah encoding (misalnya tanda baca berubah menjadi simbol aneh).
- [ ] Setiap resep X-M1 punya `DR` dan `ISO ≥` yang konsisten dengan aturan 200/400/800.
- [ ] Tidak ada klaim entri Kelvin, slider Kelvin, atau shift grid pada kamera yang tidak memilikinya.
- [ ] Tidak ada path lokal komputer (folder pengguna/drive), token, atau data pribadi di file.

> Hentikan server dengan `Ctrl + C` di terminal.

---

## Publish ke GitHub Pages

### Cara normal (paling sering dipakai)

```powershell
# jalankan dari root repository / run from the repository root
git status
git add .
git commit -m "feat(gx100): tambah resep astrophotography"
git push origin main
```

GitHub Pages akan membangun ulang situs dalam **±1 menit**. Cek:

1. <https://h4f1nd.github.io/cam_receipt/>
2. <https://h4f1nd.github.io/cam_receipt/ricoh_gx100/>
3. <https://h4f1nd.github.io/cam_receipt/fujifilm_xm1/>
4. <https://h4f1nd.github.io/cam_receipt/404.html> — cek halaman 404
5. Lakukan **hard refresh** (`Ctrl + F5`) bila perubahan belum terlihat.

### Konfigurasi Pages (sekali saja)

- Source: branch **`main`**, folder **`/` (root)**.
- File `.nojekyll` harus ada di root agar GitHub tidak memproses situs dengan Jekyll.
- Cek status build di **Settings → Pages** atau tab **Actions** repository.

### Perintah bantuan

```powershell
# Lihat status Pages
gh api repos/h4f1nd/cam_receipt/pages --jq '.html_url + " | " + .status'

# Buka repo di browser
gh repo view h4f1nd/cam_receipt --web
```

---

## Rollback & pemulihan

### Batalkan satu commit (aman untuk repo publik)

```powershell
git log --oneline -10
git revert <hash-commit-yang-salah>
git push origin main
```

`git revert` membuat commit baru yang membatalkan perubahan, sehingga riwayat tetap utuh.

### Kembalikan file tertentu ke versi sebelumnya

```powershell
git checkout HEAD~1 -- ricoh_gx100/index.html
git commit -m "revert: kembalikan index.html ke versi sebelumnya"
git push origin main
```

### Jika situs rusak total

1. Buka tab **Actions** atau **Settings → Pages** di GitHub.
2. Lihat build terakhir yang gagal dan pesan errornya.
3. Perbaiki di lokal, uji, lalu push perbaikan.
4. Jika perlu, nonaktifkan sementara Pages, lalu aktifkan kembali setelah build bersih.

> Hindari `git reset --hard` pada branch yang sudah di-push kecuali Anda benar-benar memahami konsekuensinya.

---

## Troubleshooting

| Gejala / Symptom | Kemungkinan penyebab / Likely cause | Solusi / Fix |
|---|---|---|
| Halaman 404 di GitHub Pages | Pages belum aktif, branch/path salah, atau `.nojekyll` hilang | Cek **Settings → Pages**; pastikan source `main` + `/`; pastikan `.nojekyll` ada |
| Perubahan tidak muncul | Cache browser atau build belum selesai | Tunggu ±1 menit, hard refresh `Ctrl + F5`, coba mode incognito |
| Gambar rusak | Path salah, nama file beda huruf besar/kecil, gambar belum di-commit | Gunakan path relatif `images/...`; ingat GitHub Pages bersifat case-sensitive |
| Halaman kosong / layout berantakan | Tag HTML tidak tertutup atau encoding rusak | Validasi struktur `<table>`, `<tr>`, `<td>`; simpan sebagai UTF-8 tanpa BOM |
| Teks berubah menjadi simbol aneh / karakter pengganti | File disimpan sebagai ANSI/Windows-1252 | Buka di editor, pilih **Save with Encoding → UTF-8**, lalu commit ulang |
| File terlalu besar | Gambar base64 atau resolusi terlalu tinggi | Ekstrak gambar, kompres ke JPEG/WebP, gunakan lazy-load |
| Tautan bahasa / deep link tidak bekerja | Prefiks ID `en-` / `id-` hilang, atau browser tidak mendukung `:has()` | Gunakan pola `id="en-..."` / `id="id-..."`; uji di Chrome 105+, Firefox 121+, Safari 15.4+ |
| Build Pages gagal | File > 100 MB atau error konfigurasi | Optimalkan file; cek log build di Actions |

---

## Checklist sebelum push

- [ ] Resep ditambahkan di **HTML versi ID dan EN**.
- [ ] Nilai teknis sama di kedua versi (F-stop, ISO, EV, WB).
- [ ] Semua nama menu dan rentang nilai sudah dicocokkan dengan manual/kamera.
- [ ] Batas DR–ISO X-M1 benar (DR200% ≥ 400, DR400% ≥ 800).
- [ ] Look tiruan diberi label `look-alike` / `tiruan`, bukan diklaim sebagai simulasi bawaan.
- [ ] Tabel/kartu README kamera sudah diperbarui.
- [ ] Riwayat versi / changelog diperbarui.
- [ ] Gambar baru ada di folder `images/` dan path-nya benar; ilustrasi diberi keterangan.
- [ ] Tidak ada `data:image` di HTML.
- [ ] Encoding tetap UTF-8 tanpa BOM.
- [ ] Diuji di `http://localhost:8000/` (desktop + lebar ponsel).
- [ ] Semua tautan internal dan anchor `#id-…` / `#en-…` bekerja.
- [ ] Tidak ada path lokal, token, atau data pribadi di file maupun riwayat git.
- [ ] Commit message jelas, lalu `git push origin main`.

---

## English quick guide

### Updating an existing recipe

1. Open the camera guide: `ricoh_gx100/index.html` or `fujifilm_xm1/index.html`.
2. Find the English and Indonesian blocks (`id-page` / `en-page` on the X-M1; marked table sections on the GX100).
3. Add the same row or recipe card to **both** versions, translating the descriptive text.
4. Mirror the change in the camera's `README.md`.
5. Test locally with `python -m http.server 8000`.
6. Commit and push; GitHub Pages redeploys in about a minute.

### Adding a new camera

1. Create `new_camera/images/`.
2. Copy `docs/TEMPLATE_README_KAMERA.md` to `new_camera/README.md`.
3. Add `new_camera/index.html` (optimised images, relative paths, no base64, no JavaScript).
4. Duplicate a `.cam` card in the root `index.html` (both language blocks) and update the title, description, link, and cover image; add it to the light table and recipe index too.
5. Add the camera to the root `README.md` structure table (ID and EN), `sitemap.xml`, and `404.html`.
6. Test all links, then commit and push.

### Publishing

```powershell
git add .
git commit -m "feat(camera): add new recipes"
git push origin main
```

### Rollback

```powershell
git log --oneline -10
git revert <bad-commit-hash>
git push origin main
```

### Rules of thumb

- **One change, two languages.** Never update only one side.
- **Explicit values.** Write `F5.6`, `ISO 400`, `EV -0.3`.
- **Verify the menu.** Check every menu name, range, and ISO floor against the manual; never invent a setting.
- **Label look-alikes.** If a look imitates another camera or a simulation the camera lacks, say so.
- **Cite the manual.** Add the page reference for every feature claim.
- **Keep images outside HTML.** Use `images/...`, `loading="lazy"`, and `alt`; caption illustrations as illustrations.
- **Keep fonts local.** Every page loads Fredoka (display) and Nunito (body) from `fonts/` (SIL OFL) through `styles.css` with `@font-face` and `preload`; do not link to Google Fonts or reintroduce the old serif/sans/mono families.
- **Protect deep links.** `Nunito` uses `font-display: optional`; `Fredoka`'s `swap` is compensated by `--anchor: 94px` (`scroll-margin-top`), with no global smooth scrolling, so `#section` links land below the sticky TOC on a first load. Re-measure if header/TOC or the text above a target changes a lot.
- **Zero-JS widgets only.** Checklists, Kelvin/WB lookups, the simulation filter, the GX100 IMG SET chooser, and the quiz are radio/checkbox inputs styled with `:has()`; every widget needs an `id-` and `en-` copy with unique input names and IDs.
- **No build step, no JavaScript.** The site is plain static HTML with CSS and anchors.
- **No personal data.** No local paths, tokens, or private information in files or git history.
