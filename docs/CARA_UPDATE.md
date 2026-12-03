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
    A[Ide / resep baru] --> B[Edit panduan HTML<br/>ID + EN]
    B --> C[Update README kamera<br/>tabel & penjelasan]
    C --> D[Uji lokal<br/>python -m http.server]
    D --> E{Checklist lolos?}
    E -- Belum --> B
    E -- Ya --> F[git add / commit / push]
    F --> G[GitHub Pages build otomatis]
    G --> H[Cek situs live<br/>Ctrl + F5]
```

Prinsipnya: **satu perubahan, dua bahasa, dua tempat.** Setiap resep baru harus muncul di panduan HTML (ID + EN) dan di README kamera.

The rule: **one change, two languages, two places.** Every new recipe must appear in the HTML guide (ID + EN) and in the camera README.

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

Contoh: menambah resep genre “Astrophotography” atau mengubah nilai Portra 400.

### 1. Edit panduan HTML

Buka [`ricoh_gx100/index.html`](../ricoh_gx100/index.html). File ini berisi dua versi dalam satu dokumen:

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

### 2. Update README kamera

Buka [`ricoh_gx100/README.md`](../ricoh_gx100/README.md), lalu perbarui tabel yang sesuai:

- **Resep genre / Genre recipes**
- **12 simulasi film / Film simulations**
- **Riwayat versi / Version history** (tambahkan baris versi)

### 3. Jika jumlah simulasi film berubah

Ubah angka “12” pada **kedua judul** dan pada teks yang menyebut “12 simulasi film / 12 film simulations”, lalu sesuaikan nama anchor di daftar isi README bila perlu.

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

Referensi hasil optimasi: panduan GX100 turun dari **±6,97 MB menjadi ±87 KB** setelah gambar dipisah dan dideduplikasi.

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

Edit [`index.html`](../index.html) di root. Duplikasi satu blok `<article class="camera-card">`, lalu ganti:

- judul dan deskripsi,
- tautan `href="canon_powershot_g7/"`,
- gambar sampul (`<img src="canon_powershot_g7/images/..."`),
- label spesifikasi.

### 5. Update katalog & SEO

- Tambahkan baris kamera di tabel **Struktur repository** pada [`README.md`](../README.md) (versi ID dan EN).
- Tambahkan URL baru ke [`sitemap.xml`](../sitemap.xml).
- Jika perlu, tambahkan tautan di footer halaman depan.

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
> **Why not base64?** Base64 inflates HTML by ~33% and forces the whole page to download before the first image appears. Separate image files are browser-cacheable, lazy-loadable, and reusable across ID/EN versions.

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
- `http://localhost:8000/ricoh_gx100/#lang-en` — versi English

Yang perlu dicek:

- [ ] Versi ID dan EN tampil dan bisa saling beralih.
- [ ] Semua gambar muncul (tidak ada ikon rusak).
- [ ] Tabel tidak terpotong di layar ponsel.
- [ ] Tautan internal dan tautan sumber bekerja.
- [ ] Tidak ada teks `data:image` yang tersisa di HTML.
- [ ] Tidak ada karakter aneh akibat salah encoding (misalnya tanda baca berubah menjadi simbol aneh).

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
3. Lakukan **hard refresh** (`Ctrl + F5`) bila perubahan belum terlihat.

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
| Tautan `#lang-en` tidak bekerja | ID `lang-en` hilang atau berubah | Pastikan `<div id="lang-en" class="page" lang="en">` masih ada |
| Build Pages gagal | File > 100 MB atau error konfigurasi | Optimalkan file; cek log build di Actions |

---

## Checklist sebelum push

- [ ] Resep ditambahkan di **HTML versi ID dan EN**.
- [ ] Nilai teknis sama di kedua versi (F-stop, ISO, EV, WB).
- [ ] Tabel README kamera sudah diperbarui.
- [ ] Riwayat versi / changelog diperbarui.
- [ ] Gambar baru ada di folder `images/` dan path-nya benar.
- [ ] Tidak ada `data:image` di HTML.
- [ ] Encoding tetap UTF-8 tanpa BOM.
- [ ] Diuji di `http://localhost:8000/` (desktop + lebar ponsel).
- [ ] Tidak ada tautan rusak.
- [ ] Commit message jelas, lalu `git push origin main`.

---

## English quick guide

### Updating an existing recipe

1. Open `ricoh_gx100/index.html`.
2. Find the English and Indonesian table sections (markers: `<!-- EN: GENRE RECIPES -->` and `<!-- ID: CONTOH SETINGAN PEMOTRETAN -->`).
3. Add the same `<tr>` row to **both** tables, translating the descriptive text.
4. Mirror the change in `ricoh_gx100/README.md`.
5. Test locally with `python -m http.server 8000`.
6. Commit and push; GitHub Pages redeploys in about a minute.

### Adding a new camera

1. Create `new_camera/images/`.
2. Copy `docs/TEMPLATE_README_KAMERA.md` to `new_camera/README.md`.
3. Add `new_camera/index.html` (optimised images, relative paths, no base64).
4. Duplicate a camera card in the root `index.html` and update the title, description, link, and cover image.
5. Add the camera to the root `README.md` structure table (ID and EN) and to `sitemap.xml`.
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
- **Cite the manual.** Add the page reference for every feature claim.
- **Keep images outside HTML.** Use `images/...`, `loading="lazy"`, and `alt`.
- **No build step, no JavaScript.** The site is plain static HTML.
