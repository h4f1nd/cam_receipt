# Fujifilm X-M1 — experimental PRO Neg. film-simulation unlock (firmware 1.50)

- **Report date:** 22 December 2026
- **Camera test:** 19 December 2026, on the site owner's Fujifilm X-M1
- **Scope:** RC0 only — expose **PRO Neg. Std** and **PRO Neg. Hi** in firmware 1.50
- **Read in:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

> **This is not a recipe and not an official Fujifilm update.** It documents experimental modified firmware. The ordinary X-M1 recipes on this site are still written for a stock camera with five film simulations.

---

## English

> **Read this first — experimental modified firmware**
>
> Installing modified firmware is risky. It can permanently stop the camera from working ("brick" it), should be treated as voiding the warranty, and has no guaranteed recovery. There is no risk-free way to install it. Do not try it unless you understand and accept that you could lose the camera. If you only want settings for a normal X-M1, use the [stock X-M1 guide](../fujifilm_xm1/README.md) instead.

### The short version

- A stock X-M1 running official firmware 1.50 shows **five** film simulations: PROVIA, Velvia, ASTIA, MONOCHROME, and SEPIA.
- The firmware already contains two more complete modes: **PRO Neg. Std** and **PRO Neg. Hi**. Their names, labels, colour data, and conversion tables are present, but the normal menu list does not expose them.
- The published **RC0** extension from the independent Latent Image project is a data-only change that adds both modes to `SHOOTING MENU → FILM SIMULATION`. It does not add new image-processing code.
- On **19 December 2026**, the site owner installed RC0 on a physical X-M1 running official 1.50 and reported a functional **PASS**. The upstream project had also reported a successful physical-camera install on 9 October 2026.
- This is still an experiment. It is the only published persistent extension used in this report, not a general guarantee that flashing is safe.
- No firmware file is hosted here. You must download the official firmware from Fujifilm and build the modified file yourself. Keep the result private.

### What was found

The X-M1 Owner's Manual (BL03801-100, p. 61) describes the five stock film simulations. Inspection of the official 1.50 firmware found that two further modes were already implemented:

| Simulation | In official 1.50 firmware? | Visible on a stock X-M1? | What this report does |
|---|---|---|---|
| PROVIA, Velvia, ASTIA, MONOCHROME, SEPIA | Yes | Yes | Nothing. They remain the five stock modes. |
| **PRO Neg. Std** | **Yes — complete mode data and processing path** | **No** | Exposed by RC0 |
| **PRO Neg. Hi** | **Yes — complete mode data and processing path** | **No** | Exposed by RC0 |
| Classic Chrome, Acros, Eterna, Classic Neg, Nostalgic Neg, Reala Ace, etc. | Not implemented in official X-M1 1.50 | No | Out of scope. These are not an unlock. |

In simple terms: the two PRO Neg. modes were already inside the camera's firmware, but the camera's visible menu list did not offer them. RC0 makes those existing entries selectable. It does not invent a new look or copy code from a newer camera.

Classic Chrome is not part of official X-M1 1.50. The Latent Image project has separate experimental Classic Chrome work, including a volatile RAM test and an unpublished flash candidate; none of that is RC0, and none of it is covered by these instructions.

### What RC0 changes — and what it does not

**Changes:**

- Adds **PRO Neg. Std** and **PRO Neg. Hi** to `SHOOTING MENU → FILM SIMULATION`.
- Rebuilds the update file from the official X-M1 1.50 firmware, keeping the reported version at 1.50.
- No image-processing routine is rewritten; the change is in menu and availability data.

**Does not change:**

- The **Q menu** film-simulation cell still offers only the stock five. This is expected, not a failed install.
- The **FILM 1–3** custom-setting lists and the **RAW CONVERSION** film list do not show PRO Neg. This is also expected.
- EXIF metadata handling is unchanged. Some viewers may therefore not label the two new modes correctly, or may show an older film-simulation name.
- The stock image-processing code and the stock five modes are left in place.
- It does not unlock newer simulations or other camera features.

### The tested route

RC0 is the only published persistent extension from Latent Image that has been installed on a physical X-M1 at the time of writing. It is the route used for the test in this report. Treat it as the **chosen experimental route**, not as a risk-free procedure.

#### What you need

- An X-M1 already running official firmware **1.50**, and willingness to accept the risk of losing it.
- A computer that can run the upstream Linux build tools. This run used **WSL 2 with Ubuntu 24.04**, Nix, and devenv on Windows. Allow several gigabytes of disk space; the first tool setup can take 15–45 minutes.
- The official X-M1 1.50 firmware from [Fujifilm's download page](https://www.fujifilm-x.com/global/support/download/firmware/cameras/x-m1/). Keep more than one private copy.
- A genuine, fully charged battery, a stable surface, and an SD card that can be formatted in the camera.
- An SD card reader. A Linux host with raw card access is needed only if you later decide to build a recovery card.

No prebuilt modified firmware is published here. Build it yourself from the official firmware, and never upload the result or `private-data/`.

#### 1. Build on the host — no camera connected

Follow the upstream project's environment setup first so `git`, `devenv`, and `bazel` work. Build inside the Linux filesystem (for example, your WSL home folder), not on a mounted Windows drive.

```sh
git clone https://github.com/skeet70/latent-image.git
cd latent-image
git checkout 3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100
mkdir -p private-data
# Put the official X-M1 1.50 download here as private-data/FWUP0002.DAT
sha256sum private-data/FWUP0002.DAT
```

The SHA-256 of the official firmware must be:

```text
43d67afa1a2bc9ae8481bc0acf02cb085ed0f515122dcbd26addcae102cd1490
```

Then build RC0:

```sh
devenv shell -- bazel run //extensions:build-extension -- \
  extensions/rc0.json private-data/FWUP0002.DAT private-data/rc0-build
sha256sum private-data/rc0-build/FWUP0002.DAT
```

The build must print `PASS`, and the output SHA-256 must be:

```text
acb0fbbb9507421f48a6254920cafb5ce20e1fd6bf821bc80c912c1f99c29ca8
```

Important:

- The output directory `private-data/rc0-build` must not already exist. If a build fails, use a fresh directory name when trying again.
- The build tool checks the base firmware, patch data, and result against pinned hashes. If any check fails or either hash differs, **stop**. Do not edit hashes, version numbers, or filenames to force acceptance.
- `private-data/` is ignored by git. It contains Fujifilm's proprietary firmware and must stay private.

#### 2. Prepare the SD card

1. Back up everything on the SD card. Format it in the camera (`SET-UP → FORMAT`) so it is in a known state.
2. Switch the camera off, remove the card, and use the computer's card reader.
3. Copy **only** the built `FWUP0002.DAT` to the card's root folder. Keep the exact filename. Remove any other files you added. An empty camera-created folder such as `DCIM` is normal.
4. Verify the file on the card before putting it back. On Linux:

   ```sh
   sha256sum /path/to/card/FWUP0002.DAT
   ```

   On Windows PowerShell (replace `E:` with the card's drive letter):

   ```powershell
   Get-FileHash E:\FWUP0002.DAT -Algorithm SHA256
   ```

   The result must equal the RC0 hash above. If it does not, do not insert the card into the camera.
5. Safely eject the card. Keep the verified official 1.50 file separately as a rollback copy.

#### 3. Install — and respect the stop points

Before starting, confirm the camera is currently on official **1.50** by powering it on while holding `DISP/BACK` and reading the version screen. If it does not show 1.50, stop. Use a genuine fully charged battery, close the card and battery doors, disconnect USB and HDMI cables, and use a stable surface.

1. With the camera off, insert the prepared card and close the card door.
2. Hold `DISP/BACK` and switch the camera on, keeping the button held until the firmware/version screen appears.
3. Check the screen. It should offer an update from **1.50 to 1.50** and name **BODY**. If it shows something else, reports an error, or refuses the update, **switch off now**. Nothing has been written at this point.
4. Select **BODY** and read and confirm each screen as directed.
5. The **final confirmation that starts the write is the point of no return.** Confirm it only if you accept the risk. From that moment, do not touch any button, open either door, remove the card or battery, or disconnect or switch off power. Even if the progress screen looks frozen or goes dark, wait for the camera's explicit completion message and instruction to switch off.
6. When the camera reports completion and asks you to switch off, switch it **off**.
7. Remove the SD card only while the camera is off. Start the camera normally, without holding any buttons.

If anything looks wrong **before** the final confirmation, switch off and stop; the camera has not been written to. If power is interrupted or an error appears **after** the write has started, do not improvise or retry repeatedly. Read [Risks, rollback, and recovery](#risks-rollback-and-recovery) first.

#### 4. Check the result

| Check | Expected |
|---|---|
| Version screen (`DISP/BACK` at power-on) | Body firmware still reads 1.50 |
| `SHOOTING MENU → FILM SIMULATION` | Seven entries: PROVIA, Velvia, ASTIA, B&W, SEPIA, PRO Neg. Std, PRO Neg. Hi |
| Select each PRO Neg. mode | Each can be selected and used for a test shot |
| Power cycle | Switch off, wait a few seconds, switch on; both modes are still offered |
| Battery pull | Switch off, remove the battery for at least 30 seconds, reinsert, start; both modes are still offered |
| Stock modes | The original five remain selectable and take pictures |
| Normal operation | Menus, recording to the card, playback, and saving work as before |
| Q menu and other film lists | Still show the stock five only — expected, not a defect |

Use normal creative modes such as P, A, S, or M when checking. Some special modes, such as AUTO/SR AUTO, SP, or ADV, may grey out the film-simulation choice or limit settings such as ISO; that is camera-mode behaviour, not proof that the install failed.

#### 5. What was actually observed

On **19 December 2026**, the site owner installed the RC0 file on a physical X-M1 and reported:

| Test | Owner-reported result |
|---|---|
| Body firmware version | 1.50 |
| Seven film modes in the shooting menu | Pass |
| Test shots with PRO Neg. Std and PRO Neg. Hi | Pass |
| Both new modes after a normal power cycle | Pass |
| Both new modes after removing the battery for 30 seconds | Pass |
| Original five modes still work | Pass |
| Playback, saving, and normal camera operation | Pass |

**Evidence level:** this is a functional check reported by the owner. No photographs or screenshots are included in this report. No instrumented colour measurement, hardware memory readback, rollback attempt, or brick-recovery test was performed in this run. The upstream project has separate technical reports and earlier hardware observations; links are below.

### Limits and known surprises

- **Q menu and other lists:** only `SHOOTING MENU → FILM SIMULATION` is expanded. The Q menu cell, `FILM 1–3`, and RAW conversion still show the stock five.
- **Special modes:** scene and special modes may override or hide film simulations. Recipes and this unlock are normally tested in P, A, S, M, or C.
- **EXIF and RAW software:** the EXIF writer is unchanged, so computer software may not recognise the two new mode names.
- **Persistence has a small theoretical caveat:** the modes survived power cycles and battery removal in testing. Upstream analysis notes that no readback can prove every future firmware path will never overwrite the changed menu data. No such loss has been observed.
- **No newer simulations:** Classic Chrome, Acros, Eterna, Classic Neg, Nostalgic Neg, Reala Ace, and similar modes are not present in official 1.50 and are not unlocked here.
- **No universal undo:** installing modified firmware carries the same kind of flash-write risk as any unofficial firmware change. A full battery reduces one avoidable hazard; it does not make the operation safe.

### Risks, rollback, and recovery

Understanding these situations before flashing is more important than trying to fix them afterward.

| Situation | What it means | What to do |
|---|---|---|
| You stop before the final confirmation | The camera has only read the card; internal firmware has not been written | Switch off, remove the card, and stop. The stock camera should still start normally. |
| The write completes, the camera works, and you want stock firmware back | Recommended rollback is to reinstall the official 1.50 file through the same update screen | Verify the official file, prepare the card, hold `DISP/BACK`, check for 1.50 → 1.50 and BODY, and follow the same stop rules. **This return-to-stock direction has not yet been tried on hardware by the project.** It also carries flash risk. |
| The camera does not start after the update | The normal updater cannot run if the camera cannot boot. This is the serious brick case. | Stop retrying blindly. The upstream project has experimental recovery notes based on SD BOOT. Success is not guaranteed; see below. |

What you should know about recovery:

- An earlier narrow SD BOOT repair recovered one physically bricked X-M1, but the general restore-card route has only been tested in the project's host model and **not demonstrated on a physical camera**.
- The SD BOOT button sequence is not a universal X-M1 recovery key. If the camera does not enter it, there is no known software fallback.
- Recovery may not restore camera-specific calibration or settings, and it cannot repair hardware or damaged boot areas in every case. Fujifilm service may be required.
- Never write raw firmware or extracted files directly to internal storage or to a card as a "recovery image". Follow the upstream recovery instructions exactly, or do not attempt recovery.

RC0 installs successfully on the tested camera, but **no one can promise that every future attempt, every camera, or every interruption will be recoverable**. If the camera is essential and cannot be replaced, do not flash it.

### References and credit

- **Official Fujifilm pages**
  - [Fujifilm X-M1 firmware download](https://www.fujifilm-x.com/global/support/download/firmware/cameras/x-m1/)
  - [FUJIFILM X-M1 Owner's Manual, BL03801-100](https://dl.fujifilm-x.com/support/manual/x/fujifilm_xm1_manual_en.pdf)
- **Latent Image, pinned at commit `3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100`**
  - [Repository](https://github.com/skeet70/latent-image) · [License: AGPL-3.0-only](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/LICENSE)
  - [RC0 extension manifest](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/extensions/rc0.json)
  - [RC0 technical report](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/reports/filmsim-patch-01.md)
  - [Film-simulation and rendering report](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/reports/film-simulation.md)
  - [Extension format and build notes](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/extensions/README.md)
  - [Install procedure and interruption analysis](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/reports/install-procedure.md)
  - [Recovery kit notes](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/recovery/README.md)

This report is an independent summary written for `cam_receipt`. Latent Image is a separate project under AGPL-3.0-only; its code and documentation are linked, not copied here. Fujifilm and X-M1 are trademarks of their respective owners. This project is not affiliated with or endorsed by Fujifilm. No firmware binary, extracted firmware code, or patch bytes are hosted in this repository.

---

## Bahasa Indonesia

> **Baca ini dulu — firmware modifikasi eksperimental**
>
> Memasang firmware modifikasi sangat berisiko. Kamera bisa berhenti bekerja secara permanen ("brick"), garansi sebaiknya dianggap hangus, dan tidak ada pemulihan yang terjamin. Tidak ada cara memasangnya tanpa risiko. Jangan coba kecuali Anda paham dan menerima bahwa kamera bisa hilang. Kalau hanya ingin setingan untuk X-M1 normal, gunakan [panduan X-M1 stok](../fujifilm_xm1/README.md).

### Ringkasan singkat

- X-M1 stok dengan firmware resmi 1.50 menampilkan **lima** simulasi film: PROVIA, Velvia, ASTIA, MONOCHROME, dan SEPIA.
- Firmware sebenarnya sudah berisi dua mode lengkap lagi: **PRO Neg. Std** dan **PRO Neg. Hi**. Nama, label, data warna, dan tabel konversinya ada, tetapi daftar menu biasa tidak menampilkannya.
- Ekstensi **RC0** yang dipublikasikan proyek independen Latent Image adalah perubahan data saja untuk menambahkan kedua mode itu ke `SHOOTING MENU → FILM SIMULATION`. Tidak ada kode pengolahan gambar baru.
- Pada **19 Desember 2026**, pemilik situs memasang RC0 di X-M1 fisik dengan firmware resmi 1.50 dan melaporkan **PASS** secara fungsional. Proyek Latent Image juga sudah melaporkan pemasangan berhasil di kamera fisik pada 9 Oktober 2026.
- Ini tetap eksperimen. RC0 adalah satu-satunya ekstensi permanen terbitan proyek itu yang dipakai dalam laporan ini, bukan jaminan umum bahwa flashing aman.
- Tidak ada file firmware yang di-host di sini. Unduh firmware resmi dari Fujifilm dan bangun file modifikasinya sendiri. Simpan hasilnya secara privat.

### Apa yang ditemukan

Manual Pemilik X-M1 (BL03801-100, hlm. 61) menjelaskan lima simulasi film stok. Pemeriksaan firmware resmi 1.50 menemukan dua mode tambahan yang sudah diimplementasikan:

| Simulasi | Ada di firmware resmi 1.50? | Terlihat di X-M1 stok? | Yang dilakukan laporan ini |
|---|---|---|---|
| PROVIA, Velvia, ASTIA, MONOCHROME, SEPIA | Ada | Ada | Tidak ada. Tetap menjadi lima mode stok. |
| **PRO Neg. Std** | **Ada — data mode dan jalur pengolahan lengkap** | **Tidak** | Ditampilkan oleh RC0 |
| **PRO Neg. Hi** | **Ada — data mode dan jalur pengolahan lengkap** | **Tidak** | Ditampilkan oleh RC0 |
| Classic Chrome, Acros, Eterna, Classic Neg, Nostalgic Neg, Reala Ace, dll. | Tidak diimplementasikan di firmware resmi X-M1 1.50 | Tidak | Di luar lingkup. Bukan sesuatu yang bisa di-unlock. |

Sederhananya: kedua mode PRO Neg. sudah ada di dalam firmware kamera, tetapi daftar menu yang terlihat tidak menawarkannya. RC0 membuat entri yang sudah ada itu bisa dipilih. RC0 tidak menciptakan tampilan baru dan tidak menyalin kode dari kamera yang lebih baru.

Classic Chrome bukan bagian dari firmware resmi X-M1 1.50. Proyek Latent Image punya riset Classic Chrome eksperimental terpisah, termasuk uji RAM yang hilang saat daya mati dan kandidat flash yang belum diterbitkan. Itu semua bukan RC0 dan tidak dibahas dalam petunjuk ini.

### Apa yang diubah RC0 — dan apa yang tidak

**Yang diubah:**

- Menambahkan **PRO Neg. Std** dan **PRO Neg. Hi** ke `SHOOTING MENU → FILM SIMULATION`.
- Membangun ulang file update dari firmware resmi X-M1 1.50, dengan versi yang dilaporkan tetap 1.50.
- Tidak ada rutin pengolahan gambar yang ditulis ulang; perubahannya ada pada data menu dan ketersediaan mode.

**Yang tidak diubah:**

- Sel film simulasi di **Q menu** tetap hanya menawarkan lima mode stok. Ini normal, bukan tanda pemasangan gagal.
- Daftar mode di **FILM 1–3** dan **RAW CONVERSION** tidak menampilkan PRO Neg. Ini juga normal.
- Penanganan metadata EXIF tidak berubah. Sebagian penampil foto mungkin tidak memberi nama yang benar untuk kedua mode baru, atau menampilkan nama simulasi film lama.
- Kode pengolahan gambar stok dan lima mode stok tidak dimatikan.
- Tidak membuka simulasi yang lebih baru atau fitur kamera lain.

### Jalur yang diuji

Pada saat laporan ini ditulis, RC0 adalah satu-satunya ekstensi permanen terbitan Latent Image yang sudah dipasang di X-M1 fisik. Jalur inilah yang dipakai untuk pengujian. Anggap ini sebagai **jalur eksperimen yang dipilih**, bukan prosedur tanpa risiko.

#### Yang dibutuhkan

- X-M1 yang sudah memakai firmware resmi **1.50**, dan kesediaan menerima risiko kamera rusak.
- Komputer yang bisa menjalankan alat build Linux dari proyek upstream. Proses ini memakai **WSL 2 dengan Ubuntu 24.04**, Nix, dan devenv di Windows. Sediakan ruang disk beberapa gigabyte; persiapan alat pertama kali bisa memakan 15–45 menit.
- Firmware resmi X-M1 1.50 dari [halaman unduhan Fujifilm](https://www.fujifilm-x.com/global/support/download/firmware/cameras/x-m1/). Simpan lebih dari satu salinan privat.
- Baterai asli yang terisi penuh, permukaan stabil, dan kartu SD yang bisa diformat di kamera.
- Pembaca kartu SD. Host Linux dengan akses kartu mentah hanya diperlukan kalau nanti Anda memutuskan membuat kartu pemulihan.

Tidak ada firmware modifikasi siap pakai yang diterbitkan di sini. Bangun sendiri dari firmware resmi, dan jangan pernah mengunggah hasilnya atau folder `private-data/`.

#### 1. Build di host — kamera tidak terhubung

Ikuti persiapan lingkungan proyek upstream lebih dulu agar `git`, `devenv`, dan `bazel` berfungsi. Build di dalam filesystem Linux (misalnya folder home WSL), bukan di drive Windows yang di-mount.

```sh
git clone https://github.com/skeet70/latent-image.git
cd latent-image
git checkout 3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100
mkdir -p private-data
# Letakkan unduhan resmi X-M1 1.50 di sini sebagai private-data/FWUP0002.DAT
sha256sum private-data/FWUP0002.DAT
```

SHA-256 firmware resmi harus sama dengan:

```text
43d67afa1a2bc9ae8481bc0acf02cb085ed0f515122dcbd26addcae102cd1490
```

Lalu build RC0:

```sh
devenv shell -- bazel run //extensions:build-extension -- \
  extensions/rc0.json private-data/FWUP0002.DAT private-data/rc0-build
sha256sum private-data/rc0-build/FWUP0002.DAT
```

Build harus mencetak `PASS`, dan SHA-256 hasilnya harus sama dengan:

```text
acb0fbbb9507421f48a6254920cafb5ce20e1fd6bf821bc80c912c1f99c29ca8
```

Penting:

- Direktori hasil `private-data/rc0-build` tidak boleh sudah ada. Kalau build gagal, pakai nama direktori baru saat mencoba lagi.
- Alat build memeriksa firmware dasar, data patch, dan hasil terhadap hash yang dipatok. Kalau ada pemeriksaan yang gagal atau hash berbeda, **berhenti**. Jangan mengubah hash, nomor versi, atau nama file untuk memaksa penerimaan.
- `private-data/` diabaikan oleh git. Isinya firmware berhak cipta Fujifilm dan harus tetap privat.

#### 2. Siapkan kartu SD

1. Cadangkan semua isi kartu SD. Format kartu di kamera (`SET-UP → FORMAT`) agar keadaannya jelas.
2. Matikan kamera, keluarkan kartu, lalu pasang kartu ke pembaca di komputer.
3. Salin **hanya** `FWUP0002.DAT` hasil build ke folder akar kartu. Jangan ubah nama file. Hapus file lain yang Anda tambahkan. Folder kosong buatan kamera seperti `DCIM` itu normal.
4. Periksa hash file di kartu sebelum kartu dikembalikan ke kamera. Di Linux:

   ```sh
   sha256sum /path/to/card/FWUP0002.DAT
   ```

   Di Windows PowerShell (ganti `E:` dengan huruf drive kartu):

   ```powershell
   Get-FileHash E:\FWUP0002.DAT -Algorithm SHA256
   ```

   Hasilnya harus sama dengan hash RC0 di atas. Kalau berbeda, jangan masukkan kartu ke kamera.
5. Keluarkan kartu dengan aman. Simpan file resmi 1.50 yang sudah diverifikasi secara terpisah sebagai salinan rollback.

#### 3. Pemasangan — dan patuhi titik berhenti

Sebelum mulai, pastikan kamera memang memakai firmware resmi **1.50**: nyalakan sambil menahan `DISP/BACK`, lalu baca layar versi. Kalau bukan 1.50, berhenti. Gunakan baterai asli yang terisi penuh, tutup pintu kartu dan baterai, lepaskan kabel USB dan HDMI, dan letakkan kamera di permukaan stabil.

1. Saat kamera mati, masukkan kartu yang sudah disiapkan dan tutup pintu kartu.
2. Tahan `DISP/BACK` dan nyalakan kamera; terus tahan tombol itu sampai layar firmware/versi muncul.
3. Periksa layar. Layar harus menawarkan update dari **1.50 ke 1.50** dan menyebut **BODY**. Kalau isinya berbeda, muncul pesan galat, atau update ditolak, **matikan sekarang**. Belum ada yang ditulis ke kamera pada tahap ini.
4. Pilih **BODY**, baca, lalu konfirmasi setiap layar sesuai petunjuk.
5. **Konfirmasi akhir yang memulai penulisan adalah titik tanpa jalan kembali.** Konfirmasi hanya kalau Anda menerima risikonya. Mulai saat itu, jangan menyentuh tombol apa pun, membuka pintu kartu atau baterai, mencabut kartu atau baterai, atau melepas/mematikan daya. Walau layar progres terlihat diam atau gelap, tunggu pesan selesai yang jelas dan instruksi untuk mematikan kamera.
6. Saat kamera melaporkan selesai dan meminta Anda mematikannya, matikan kamera.
7. Keluarkan kartu SD hanya saat kamera mati. Nyalakan kamera seperti biasa tanpa menekan tombol apa pun.

Kalau ada yang terlihat salah **sebelum** konfirmasi akhir, matikan kamera dan berhenti; kamera belum ditulis. Kalau daya terputus atau muncul galat **setelah** penulisan dimulai, jangan berimprovisasi atau mencoba ulang berulang kali. Baca [Risiko, rollback, dan pemulihan](#risiko-rollback-dan-pemulihan) lebih dulu.

#### 4. Periksa hasil

| Pemeriksaan | Hasil yang diharapkan |
|---|---|
| Layar versi (`DISP/BACK` saat menyala) | Firmware bodi tetap 1.50 |
| `SHOOTING MENU → FILM SIMULATION` | Tujuh entri: PROVIA, Velvia, ASTIA, B&W, SEPIA, PRO Neg. Std, PRO Neg. Hi |
| Pilih masing-masing mode PRO Neg. | Keduanya bisa dipilih dan dipakai untuk foto uji |
| Matikan lalu nyalakan | Matikan, tunggu beberapa detik, nyalakan; kedua mode masih tersedia |
| Lepas baterai | Matikan, lepas baterai minimal 30 detik, pasang lagi, nyalakan; kedua mode masih tersedia |
| Mode stok | Lima mode lama masih bisa dipilih dan memotret |
| Operasi normal | Menu, perekaman ke kartu, playback, dan penyimpanan bekerja seperti sebelumnya |
| Q menu dan daftar film lain | Tetap hanya menampilkan lima mode stok — normal, bukan cacat |

Gunakan mode kreatif biasa seperti P, A, S, atau M saat memeriksa. Sebagian mode khusus, misalnya AUTO/SR AUTO, SP, atau ADV, bisa mengabu-abukan pilihan simulasi film atau membatasi setelan seperti ISO; itu perilaku mode kamera, bukan bukti pemasangan gagal.

#### 5. Yang benar-benar diamati

Pada **19 Desember 2026**, pemilik situs memasang file RC0 di X-M1 fisik dan melaporkan:

| Uji | Hasil yang dilaporkan pemilik |
|---|---|
| Versi firmware bodi | 1.50 |
| Tujuh mode film di shooting menu | Lulus |
| Foto uji dengan PRO Neg. Std dan PRO Neg. Hi | Lulus |
| Kedua mode baru setelah kamera dimatikan lalu dinyalakan | Lulus |
| Kedua mode baru setelah baterai dilepas 30 detik | Lulus |
| Lima mode asli masih bekerja | Lulus |
| Playback, penyimpanan, dan operasi kamera normal | Lulus |

**Tingkat bukti:** ini pemeriksaan fungsional yang dilaporkan pemilik. Tidak ada foto atau tangkapan layar yang disertakan dalam laporan ini. Tidak ada pengukuran warna dengan alat, pembacaan memori perangkat keras, percobaan rollback, atau uji pemulihan brick pada proses ini. Proyek upstream punya laporan teknis dan pengamatan perangkat keras terpisah; tautannya ada di bawah.

### Batas dan hal yang perlu diketahui

- **Q menu dan daftar lain:** hanya `SHOOTING MENU → FILM SIMULATION` yang diperluas. Sel di Q menu, `FILM 1–3`, dan RAW conversion tetap menampilkan lima mode stok.
- **Mode khusus:** mode scene dan mode khusus lain bisa menimpa atau menyembunyikan simulasi film. Resep dan unlock ini lazimnya diuji di P, A, S, M, atau C.
- **EXIF dan perangkat lunak RAW:** penulis EXIF tidak diubah, jadi aplikasi komputer mungkin tidak mengenali nama kedua mode baru.
- **Ada catatan teoretis kecil soal persistensi:** mode tetap ada setelah kamera dimatikan-nyalakan dan baterai dilepas dalam pengujian. Analisis upstream mencatat bahwa pembacaan ulang tidak bisa membuktikan semua jalur firmware di masa depan tidak akan pernah menimpa data menu yang diubah. Sejauh ini hal itu belum pernah teramati.
- **Tidak ada simulasi yang lebih baru:** Classic Chrome, Acros, Eterna, Classic Neg, Nostalgic Neg, Reala Ace, dan sejenisnya tidak ada di firmware resmi 1.50 dan tidak di-unlock di sini.
- **Tidak ada pembatalan universal:** memasang firmware modifikasi membawa risiko penulisan flash seperti perubahan firmware tidak resmi lainnya. Baterai penuh mengurangi satu bahaya yang bisa dihindari; itu tidak membuat prosesnya aman.

### Risiko, rollback, dan pemulihan

Memahami situasi ini sebelum flashing jauh lebih penting daripada mencoba memperbaikinya setelah terjadi masalah.

| Situasi | Artinya | Yang harus dilakukan |
|---|---|---|
| Anda berhenti sebelum konfirmasi akhir | Kamera baru membaca kartu; firmware internal belum ditulis | Matikan kamera, keluarkan kartu, dan berhenti. Kamera stok seharusnya tetap menyala normal. |
| Penulisan selesai, kamera bekerja, dan Anda ingin kembali ke firmware stok | Rollback yang disarankan adalah memasang lagi file resmi 1.50 lewat layar update yang sama | Verifikasi file resmi, siapkan kartu, tahan `DISP/BACK`, periksa 1.50 → 1.50 dan BODY, lalu ikuti aturan berhenti yang sama. **Arah kembali ke stok ini belum pernah dicoba di perangkat keras oleh proyek.** Proses ini juga berisiko saat menulis flash. |
| Kamera tidak menyala setelah update | Updater normal tidak bisa berjalan kalau kamera tidak bisa boot. Ini kasus brick yang serius. | Berhenti mencoba ulang secara buta. Proyek upstream punya catatan pemulihan eksperimental lewat SD BOOT. Keberhasilannya tidak dijamin; lihat di bawah. |

Yang perlu diketahui tentang pemulihan:

- Sebuah perbaikan SD BOOT sempit pernah memulihkan satu X-M1 yang brick, tetapi jalur kartu restore umum baru diuji di model host proyek dan **belum didemonstrasikan di kamera fisik**.
- Urutan tombol SD BOOT bukan kombinasi pemulihan universal untuk X-M1. Kalau kamera tidak mau masuk ke sana, tidak ada cara mundur lewat software yang diketahui.
- Pemulihan mungkin tidak mengembalikan kalibrasi atau setelan khusus kamera, dan tidak selalu bisa memperbaiki hardware atau area boot yang rusak. Servis Fujifilm mungkin diperlukan.
- Jangan pernah menulis firmware mentah atau file hasil ekstraksi langsung ke penyimpanan internal atau ke kartu sebagai "gambar pemulihan". Ikuti petunjuk pemulihan upstream persis, atau jangan mencoba pemulihan sama sekali.

RC0 berhasil dipasang di kamera yang diuji, tetapi **tidak ada yang bisa menjamin setiap percobaan, setiap kamera, atau setiap gangguan di masa depan bisa dipulihkan**. Kalau kamera ini penting dan tidak bisa diganti, jangan flash.

### Referensi dan kredit

- **Halaman resmi Fujifilm**
  - [Unduhan firmware Fujifilm X-M1](https://www.fujifilm-x.com/global/support/download/firmware/cameras/x-m1/)
  - [Manual Pemilik FUJIFILM X-M1, BL03801-100](https://dl.fujifilm-x.com/support/manual/x/fujifilm_xm1_manual_en.pdf)
- **Latent Image, dipatok pada commit `3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100`**
  - [Repositori](https://github.com/skeet70/latent-image) · [Lisensi: AGPL-3.0-only](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/LICENSE)
  - [Manifest ekstensi RC0](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/extensions/rc0.json)
  - [Laporan teknis RC0](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/reports/filmsim-patch-01.md)
  - [Laporan simulasi film dan rendering](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/reports/film-simulation.md)
  - [Catatan format dan build ekstensi](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/extensions/README.md)
  - [Prosedur pemasangan dan analisis gangguan](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/reports/install-procedure.md)
  - [Catatan kit pemulihan](https://github.com/skeet70/latent-image/blob/3662c2f5ab0c33e45fd68eff8e4dcfbf82d33100/recovery/README.md)

Laporan ini adalah ringkasan independen yang ditulis untuk `cam_receipt`. Latent Image adalah proyek terpisah dengan lisensi AGPL-3.0-only; kode dan dokumentasinya ditautkan, bukan disalin ke sini. Fujifilm dan X-M1 adalah merek dagang pemiliknya masing-masing. Proyek ini tidak berafiliasi dengan atau didukung oleh Fujifilm. Tidak ada biner firmware, kode firmware hasil ekstraksi, atau byte patch yang di-host di repositori ini.
