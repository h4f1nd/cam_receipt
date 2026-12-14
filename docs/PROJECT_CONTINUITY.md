# 🧭 Project continuity — cam_receipt

Dokumen status untuk sesi berikutnya. Terakhir diperbarui: **14 Desember 2026**.
Status document for the next session. Last updated: **14 December 2026**.

- **Repo:** <https://github.com/h4f1nd/cam_receipt>
- **Situs:** <https://h4f1nd.github.io/cam_receipt/>
- **Panduan:** [`../ricoh_gx100/`](../ricoh_gx100/) · [`../fujifilm_xm1/`](../fujifilm_xm1/)

---

## 1. Tujuan / Purpose

`cam_receipt` adalah buku resep setingan kamera dwibahasa (ID/EN) tanpa JavaScript. Setiap kamera punya satu folder berisi panduan HTML mandiri, README resep, dan gambar. Halaman depan adalah katalog yang menyatukan semuanya.

`cam_receipt` is a zero-JS bilingual (ID/EN) camera recipe book. Each camera has one folder with a self-contained HTML guide, a recipe README, and images. The root page is a catalogue that ties them together.

**Visi / Vision:** nilai setingan yang benar-benar bisa dimasukkan ke kamera standar, ditulis eksplisit, dengan rujukan halaman manual resmi — bukan teori atau fitur yang tidak ada.

---

## 2. Arsitektur / Architecture

```text
cam_receipt/
├── index.html                # Katalog + panduan umum (ID/EN)
├── 404.html                  # Halaman 404 kustom
├── fonts/                    # woff2 + lisensi SIL OFL (dipakai semua halaman)
├── docs/                     # Dokumen ini, CARA_UPDATE, template README
├── ricoh_gx100/              # Panduan + README + images
└── fujifilm_xm1/             # Panduan + README + images
```

- **Tanpa build step.** Edit → simpan → push. GitHub Pages menyajikan dari root (`.nojekyll`).
- **Tanpa JavaScript.** Tema, bahasa, dan navigasi memakai CSS + anchor.
- **Bahasa:** setiap bagian punya dua ID, `id-…` (Indonesia, default) dan `en-…` (English). `body:has(:target[id^="en-"])` menampilkan halaman EN. Butuh `:has()` (Chrome 105+, Firefox 121+, Safari 15.4+).
- **Font lokal:** `fonts/*.woff2` dimuat lewat `@font-face` + `preload`; tidak ada permintaan ke Google Fonts. `Plus Jakarta Sans` memakai `font-display: optional`, `Instrument Serif` memakai `swap` dengan kompensasi `scroll-margin-top` ±49 px agar tautan `#bagian` tetap akurat di kunjungan pertama.
- **Gambar relatif**, `loading="lazy"` (kecuali hero), lebar/tinggi eksplisit, tanpa base64 di HTML.

---

## 3. Keputusan yang harus dipertahankan / Invariants

1. **Nol JavaScript** — jangan menambah script, framework, atau build tool.
2. **Hash-prefix bahasa** (`id-`/`en-`) — jangan kembali ke `:target` tunggal atau tombol form.
3. **X-M1 hanya punya 5 simulasi film:** PROVIA, Velvia, ASTIA, MONOCHROME, SEPIA. Look Leica, Ricoh GR, dan Classic Chrome adalah **tiruan** dan harus diberi label.
4. **DR–ISO X-M1:** DR200% wajib ISO ≥ 400; DR400% wajib ISO ≥ 800. Nilai tone/color/sharp/NR selalu `−2 … +2`.
5. **Tidak ada Grain Effect / Clarity / Acros / Eterna** di X-M1; jangan menulis klaim grain bawaan.
6. **Gambar jujur:** render 2×2 adalah ilustrasi, bukan hasil kamera; keterangan harus sesuai.
7. **Halaman Ricoh:** isi dan tabel tidak diubah — hanya header situs, breadcrumb, TOC, switch kamera, dan ID bagian.
8. **Tanpa data pribadi** di file maupun riwayat git (tanpa path lokal, token, email pribadi).

---

## 4. Status saat ini / Current status

Sudah selesai dan ter-publish:

| Item | Status |
|---|---|
| Panduan Ricoh GX100 (ID/EN) | ✅ live, konten asli utuh |
| Panduan Fujifilm X-M1 (ID/EN) | ✅ 12 resep terverifikasi, 6 setingan genre, ringkasan manual |
| Katalog halaman depan | ✅ dua kamera, tabel cahaya, indeks 24 resep |
| Font lokal | ✅ 4 woff2 + 3 lisensi OFL |
| Dokumentasi | ✅ README root, README per kamera, CARA_UPDATE, template |
| SEO dasar | ✅ `sitemap.xml` (3 URL), `robots.txt`, 404 kustom |
| Verifikasi | ✅ ID unik, anchor internal lintas halaman, 0 script, 0 base64, 0 path lokal |
| Deep link | ✅ mendarat di bawah TOC (107 px X-M1 / 113 px GX100 / 69 px katalog) |

**Tidak ada tugas yang tertunda.** Situs live: beranda, `/ricoh_gx100/`, `/fujifilm_xm1/`, dan 404 sudah dicek setelah deploy terakhir.

---

## 5. Batasan yang diketahui / Known limitations

- `:has()` dibutuhkan untuk tautan `#en-…`. Tanpa itu halaman tetap terbaca dalam Bahasa Indonesia (default), tetapi tautan EN tidak berpindah bahasa.
- Telusuran awal ke tautan `#bagian` bisa menampilkan font fallback sesaat saat koneksi lambat; anchor tetap akurat karena body font memakai `font-display: optional`.
- Wi-Fi X-M1 memakai aplikasi lama **FUJIFILM Camera Application**; RAW tidak bisa diunggah.
- Panduan menyebut nilai kamera apa adanya; tidak ada simulasi film generasi baru.

---

## 6. Langkah berikutnya / Next steps

Prioritas utama sudah selesai. Pekerjaan lanjutan yang wajar, hanya jika diminta:

1. **Kamera baru:** ikuti [`CARA_UPDATE.md`](CARA_UPDATE.md) §Skenario B dan salin [`TEMPLATE_README_KAMERA.md`](TEMPLATE_README_KAMERA.md). Tambahkan ke katalog, `sitemap.xml`, `404.html`, dan header semua panduan.
2. **Resep baru:** cek manual dulu, tambahkan kartu di `id-` dan `en-`, perbarui chip indeks, angka 12, README kamera, dan versi history.
3. **Audit berkala:** jalankan server lokal, cek tautan sumber (manual PDF, halaman firmware), dan validasi anchor.
4. **Verifikasi visual:** uji 1440 px dan 390 px; pastikan tidak ada overflow horizontal dan TOC tetap lengket.

---

## 7. Cara memverifikasi cepat / Quick verification

```powershell
# dari root repository / from the repository root
python -m http.server 8000
```

Buka:

- `http://localhost:8000/`
- `http://localhost:8000/ricoh_gx100/#en-top`
- `http://localhost:8000/fujifilm_xm1/#en-recipes`
- `http://localhost:8000/fujifilm_xm1/#id-r03` (harus mendarat di kartu **Kodak Gold 200**, judul terlihat di bawah TOC)

Checklist minimum: dua bahasa tampil, anchor pindah bahasa, gambar termuat, tidak ada `data:image`, tidak ada path drive lokal atau folder pengguna, encoding UTF-8 tanpa BOM, dan `fonts.googleapis.com` tidak muncul lagi.

---

## 8. Fakta terverifikasi yang sering salah / Verified facts

- X-M1: dial mode **12 posisi**; 5 simulasi film; tanpa viewfinder; layar lipat 3".
- RAW conversion ada di **playback** (`MENU/OK → RAW CONVERSION`), bukan menu shooting.
- Burst 5,6 fps ±30 JPEG / 3,0 fps ±50 JPEG; angka RAW tidak diterbitkan.
- Firmware 1.50 (2017) adalah versi terakhir dan **bukan** pintu masuk resep baru.
- ISO ekstensi L(100)/H(12800)/H(25600) hanya JPEG dan kembali ke 200/6400 saat RAW dipilih.
- Mode scene/SP menimpa simulasi film; resep hanya berlaku di P/A/S/M/C.
- GX100: 5 tingkat Contrast/Sharpness/ColorDepth di `IMG SET`, dua slot `MY1`/`MY2`.

---

## 9. Untuk sesi berikutnya / Notes for the next AI

- Baca [`CARA_UPDATE.md`](CARA_UPDATE.md) sebelum mengubah apa pun.
- Jangan mengubah arah desain (Instrument Serif + Plus Jakarta Sans + Google Sans Code, latar `#0E1013`, aksen `#E24A33`, sekunder `#56A8D8`).
- Jangan menambah dependensi, script, atau proses build.
- Setiap perubahan konten wajib muncul di versi ID dan EN.
- Setelah perubahan: uji lokal, commit dengan pesan jelas, push `main`, lalu cek situs live dengan hard refresh.
