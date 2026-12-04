# Panduan Migrasi: Serahan Sistem kepada Kerajaan Negeri

Panduan ini untuk memindahkan Sistem Aduan Rakyat daripada akaun peribadi pemaju kepada **akaun rasmi milik negeri**, apabila sistem diluluskan untuk diguna pakai.

**Ringkasan:** kod aplikasi tidak perlu ditulis semula. Yang berpindah ialah **pemilikan akaun** (GitHub, Google, Cloudflare) dan **lokasi data**. Dari segi kod, hanya `config.js` yang perlu dikemas kini.

Lihat juga: [PANDUAN-SETUP.md](PANDUAN-SETUP.md) untuk setup kali pertama, dan [CARA-KEMASKINI.md](CARA-KEMASKINI.md) untuk penyelenggaraan harian.

---

## 0. Keputusan awal bersama pihak negeri

Putuskan perkara ini sebelum mula, dan rekod dalam surat perjanjian atau MoU ringkas.

| Perkara | Pilihan |
|---|---|
| **Pemilik sistem** | Agensi atau unit yang memegang semua akaun dan data, cth. unit IT negeri atau pejabat Exco |
| **Hak milik kod** | (a) Diserahkan sepenuhnya kepada negeri, atau (b) kekal milik pemaju dengan lesen penggunaan kepada negeri |
| **Penyelenggaraan** | Siapa membetulkan masalah dan menambah ciri baru, tempoh respons, dan kos (jika ada) |
| **Lokasi data** | (a) Kekal di Google & Cloudflare dalam akaun rasmi negeri (paling cepat), atau (b) infrastruktur kerajaan negeri jika ada polisi data. Untuk (b), hanya backend perlu ditukar; laman web kekal sama |
| **Domain rasmi** | cth. `aduan.melaka.gov.my`, diurus oleh unit IT negeri |

Langkah di bawah ialah untuk pilihan **(a)**.

---

## 1. Sediakan akaun rasmi

- [ ] Akaun Google rasmi (Google Workspace jabatan jika ada)
- [ ] Akaun Cloudflare rasmi
- [ ] GitHub Organization negeri (percuma)
- [ ] Guna **e-mel jabatan**, bukan e-mel peribadi mana-mana individu
- [ ] Hidupkan **2-Step Verification** pada semua akaun
- [ ] Simpan semua kata laluan dalam satu tempat selamat yang boleh diserahkan (cth. password manager jabatan)

## 2. Pindah kod (GitHub)

1. Dalam repo sekarang, pergi ke **Settings → General → Danger Zone → Transfer ownership**.
2. Masukkan nama GitHub Organization negeri dan sahkan.
3. Sejarah kod, isu dan pull request ikut berpindah. Pemaju boleh kekal sebagai ahli organisasi jika masih menyelenggara.

## 3. Pindah backend dan data (Google)

1. Dari akaun **lama**, kongsi Google Sheet dengan akaun negeri sebagai **Editor**.
2. Log masuk akaun **negeri**, buka Sheet tersebut, kemudian **File → Make a copy**. Kod Apps Script ikut disalin.
3. Dalam salinan baru: **Extensions → Apps Script → Project Settings → Script properties**, isi semula:
   - `ADMIN_PASSWORD` (kata laluan Pentadbir baru)
   - `TURNSTILE_SECRET` (dari widget Turnstile baru, Langkah 4)
   - `HAD_SEHARI` dan `POSKOD_NEGERI` jika pernah diubah
4. **Gambar & video:**
   - Dalam Google Drive akaun lama, buka folder `YB Kasi Setel - Lampiran`, pilih semua subfolder dan fail, kemudian **Share → Transfer ownership** kepada akaun negeri.
   - Log masuk akaun negeri dan **terima** pemindahan (melalui e-mel).
   - Salin ID folder dari URL (bahagian selepas `/folders/`) dan tambah Script property `FOLDER_ID`.
   - Fail yang dipindah milik mengekalkan ID yang sama, jadi pautan dalam tab `Lampiran` terus berfungsi.
5. Pilih fungsi **`setup`** dan tekan **Run**, kemudian **Allow** semua kebenaran.
6. **Deploy → New deployment → Web app**, dengan *Execute as: Me* dan *Who has access: Anyone*.
7. Salin **URL backend baru** (berakhir `/exec`) dan buka di pelayar. Pastikan keluar `{"ok":true,...}`.
8. Semak tab `Akaun`: tukar kata laluan setiap YB jika kata laluan lama pernah dikongsi semasa fasa percubaan.

## 4. Pindah laman web (Cloudflare)

1. Dalam akaun Cloudflare negeri: **Workers & Pages → Create → Pages → Connect to Git**, kemudian pilih repo di GitHub Organization negeri.
   - Production branch: `main`, Framework preset: `None`, Build command: kosong, Output directory: `/`
2. **Turnstile:** cipta widget baru (**Turnstile → Add widget**) dengan hostname domain rasmi. Simpan Site Key dan Secret Key.
3. Kemas kini `config.js` dalam repo:
   - `API_URL`: URL backend baru (Langkah 3.7)
   - `TURNSTILE_SITEKEY`: Site Key baru
4. **Domain rasmi:** dalam projek Pages, pilih **Custom domains → Set up a custom domain** dan masukkan cth. `aduan.melaka.gov.my`. Minta unit IT negeri tambah rekod DNS **CNAME** yang ditunjukkan oleh Cloudflare.

## 5. Hari pertukaran

Buat pada waktu senyap (cth. malam atau hujung minggu).

1. Uji laman baru: hantar aduan ujian, log masuk panel staf, dan pastikan aduan masuk ke **Sheet baru**. Padam aduan ujian selepas itu.
2. Salin aduan yang masuk ke **Sheet lama** selepas Langkah 3.2 ke dalam Sheet baru (tab `Aduan`, `Log`, `Lampiran`).
3. **Halakan link lama ke domain baru**, supaya poster dan kod QR yang sudah dicetak terus berfungsi:
   - Dalam akaun Cloudflare **lama**, buka projek Pages lama dan tambah fail `_redirects` dengan kandungan:
     ```
     /*  https://aduan.melaka.gov.my/:splat  301
     ```
   - Atau minta pemaju menambahnya dalam satu commit pada repo lama sebelum dipindah.
4. Selepas **±1 minggu**, dalam Apps Script akaun lama: **Deploy → Manage deployments → Archive**, supaya tiada aduan tersesat ke Sheet lama.
5. Simpan Sheet lama sebagai sandaran. **Jangan padam.**

## 6. Serahan

- [ ] Serah dokumentasi: `PANDUAN-SETUP.md`, `CARA-KEMASKINI.md` dan fail ini
- [ ] Latihan untuk pentadbir negeri (urus akaun YB, sekatan, sandaran)
- [ ] Latihan untuk staf setiap pejabat ADUN (panel staf, ±1 jam)
- [ ] Senarai hubungan sokongan: siapa dihubungi bila ada masalah, dan dalam berapa lama ia mesti dibaiki
- [ ] Buang akses pemaju daripada akaun negeri jika tidak lagi menyelenggara

---

## Tips sebelum migrasi

- **Cetak poster dan kod QR dengan domain yang akan kekal.** Jika boleh, dapatkan domain rasmi sejak fasa percubaan supaya link tidak perlu ditukar.
- **Pindah awal.** Lebih cepat sistem berada dalam akaun rasmi, lebih sedikit data perlu dipindahkan.
- **Jangan tukar `kod` YB** dalam tab `Akaun` semasa migrasi. Kod itu ada dalam no. rujukan dan link pendek.

## Jika negeri memilih infrastruktur sendiri (pilihan b)

- Laman web (`index.html`, `admin.html`, `assets/`) boleh dihos di mana-mana pelayan web biasa.
- Hanya `apps-script/Code.gs` perlu ditulis semula sebagai API di pelayan negeri. Senarai tindakan yang perlu disokong ada dalam fungsi `handle()` dalam `Code.gs`: `senarai`, `submit`, `status`, `login`, `list`, `create`, `update`, `log`, `upload`, `sekat`, `padam`.
- Data dari Google Sheet boleh dieksport sebagai CSV (setiap tab) dan dimasukkan ke pangkalan data baru.
