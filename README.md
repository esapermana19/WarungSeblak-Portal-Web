# Warung Seblak — Web Pelanggan & Backend Apps Script

Project 1 dari sistem **Warung Seblak**: Web Pemesanan Pelanggan (HTML5, CSS3, Vanilla JS) dan Backend API Google Apps Script (`backend/Code.gs`) yang terhubung ke Google Sheets & Google Drive tanpa biaya server/database.

Acuan kontrak API: [docs/SHARED-API-CONTRACT.md](docs/SHARED-API-CONTRACT.md)

---

## 1. Struktur Project

```text
portal-web/
├── backend/
│   └── Code.gs              # Script backend Google Apps Script
├── docs/
│   ├── SHARED-API-CONTRACT.md
│   └── WEB-PROJECT-PRD-PLAN.md
├── img/                     # Aset foto menu awal (35 gambar)
├── index.html               # Halaman utama pemesanan pelanggan
├── qr.html                  # Generator QR Code meja/kasir (SVG & PNG)
└── README.md                # Panduan setup & deploy
```

---

## 2. Setup Google Spreadsheet (`DB_WarungSeblak`)

1. Buka [Google Sheets](https://sheets.google.com) dan buat spreadsheet baru bernama **`DB_WarungSeblak`**.
2. Buat tepat **3 sheet** (perhatikan huruf besar/kecil nama tab):
   * `Menu`
   * `Transactions`
   * `Settings`

### 2.1. Header Sheet `Menu` (Baris 1)

Salin dan tempel baris header berikut ke sel `A1` di sheet `Menu` (pisahkan per kolom):

```text
id	category	name	price	img	status	updated_at
```

### 2.2. Data Awal 35 Menu (`s1`–`s28` dan `m1`–`m7`)

Salin blok TSV di bawah ini, lalu tempel mulai sel `A2` di sheet `Menu` (di Google Sheets, gunakan **Paste special → Values only** atau langsung paste tab-separated):

```text
s1	seblak	Telur	3000	img/s1_telur.jpg	tersedia	2026-12-03 09:00:00
s2	seblak	Kerupuk Abrul	1000	img/s2_kerupuk_abrul.jpg	tersedia	2026-12-03 09:00:00
s3	seblak	Mie	2000	img/s3_mie.jpg	tersedia	2026-12-03 09:00:00
s4	seblak	Batagor	2000	img/s4_batagor.jpg	tersedia	2026-12-03 09:00:00
s5	seblak	Cumi	2000	img/s5_cumi.jpg	tersedia	2026-12-03 09:00:00
s6	seblak	Dumpling Chicken	2000	img/s6_dumpling_chicken.jpg	tersedia	2026-12-03 09:00:00
s7	seblak	Dumpling Cheese	2000	img/s7_dumpling_cheese.jpg	tersedia	2026-12-03 09:00:00
s8	seblak	Udang	2000	img/s8_udang.jpg	tersedia	2026-12-03 09:00:00
s9	seblak	Chikuwa	2000	img/s9_chikuwa.jpg	tersedia	2026-12-03 09:00:00
s10	seblak	Chikuwa Long	3000	img/s10_chikuwa_long.jpg	tersedia	2026-12-03 09:00:00
s11	seblak	Twister	2000	img/s11_twister.jpg	tersedia	2026-12-03 09:00:00
s12	seblak	Ceker	2000	img/s12_ceker.jpg	tersedia	2026-12-03 09:00:00
s13	seblak	Tulang	3000	img/s13_tulang.jpg	tersedia	2026-12-03 09:00:00
s14	seblak	Bakso Sapi	3000	img/s14_bakso_sapi.jpg	tersedia	2026-12-03 09:00:00
s15	seblak	Bakso Ikan Kecil	1000	img/s15_bakso_ikan_kecil.jpg	tersedia	2026-12-03 09:00:00
s16	seblak	Bakso Ikan Besar	3000	img/s16_bakso_ikan_besar.jpg	tersedia	2026-12-03 09:00:00
s17	seblak	Jamur Enoki	3000	img/s17_jamur_enoki.jpg	tersedia	2026-12-03 09:00:00
s18	seblak	Sayur	1000	img/s18_sayur.jpg	tersedia	2026-12-03 09:00:00
s19	seblak	Kerupuk Bintang	1000	img/s19_kerupuk_bintang.jpg	tersedia	2026-12-03 09:00:00
s20	seblak	Kerupuk Mawar	1000	img/s20_kerupuk_mawar.jpeg	tersedia	2026-12-03 09:00:00
s21	seblak	Kerupuk Mawar Warna	1000	img/s21_kerupuk_mawar_warna.jpeg	tersedia	2026-12-03 09:00:00
s22	seblak	Makaroni Hitam	1000	img/s22_makaroni_hitam.jpeg	tersedia	2026-12-03 09:00:00
s23	seblak	Makaroni Kuning	1000	img/s23_makaroni_kuning.jpeg	tersedia	2026-12-03 09:00:00
s24	seblak	Kerupuk Sisir	1000	img/s24_kerupuk_sisir.jpeg	tersedia	2026-12-03 09:00:00
s25	seblak	Cuanki Lidah	1000	img/s25_cuanki_lidah.jpg	tersedia	2026-12-03 09:00:00
s26	seblak	Basreng	1000	img/s26_basreng.jpg	tersedia	2026-12-03 09:00:00
s27	seblak	Sosis	2000	img/s18_sosis.jpg	tersedia	2026-12-03 09:00:00
s28	seblak	Kol	1000	img/s24_kol.jpg	tersedia	2026-12-03 09:00:00
m1	minuman	Nutrisari	4000	img/m1_nutrisari.jpg	tersedia	2026-12-03 09:00:00
m2	minuman	Es Teh	3000	img/m2_esteh.jpg	tersedia	2026-12-03 09:00:00
m3	minuman	Sticky Mangga	5000	img/m3_sticky_mangga.jpg	tersedia	2026-12-03 09:00:00
m4	minuman	Sticky Coklat	5000	img/m4_sticky_coklat.jpg	tersedia	2026-12-03 09:00:00
m5	minuman	Sticky Taro	5000	img/m5_sticky_taro.jpg	tersedia	2026-12-03 09:00:00
m6	minuman	Sticky Matcha	5000	img/m6_sticky_matcha.jpg	tersedia	2026-12-03 09:00:00
m7	minuman	Sticky Strawberry	5000	img/m7_sticky_strawberry.jpg	tersedia	2026-12-03 09:00:00
```

> Catatan: Anda dapat menyesuaikan harga (`price`) dan status (`tersedia` / `habis`) kapan saja langsung dari sheet atau melalui aplikasi Android Admin.

### 2.3. Header Sheet `Transactions` (Baris 1)

Salin dan tempel baris header berikut mulai sel `A1` di sheet `Transactions`:

```text
trx_id	created_at	customer_name	order_type	level	kuah	items_json	items_summary	total	notes	status	source	updated_at
```

### 2.4. Isi Sheet `Settings` (Baris 1–6)

Salin dan tempel tabel berikut mulai sel `A1` di sheet `Settings`:

```text
key	value
store_name	Warung Seblak
wa_number	6282214011646
admin_pin	123456
delivery_note	Estimasi ongkos kirim Rp 2.000 - Rp 5.000 menyesuaikan jarak.
drive_folder_id	ISI_FOLDER_ID_GOOGLE_DRIVE
```

> **Penting:** Pastikan format kolom `admin_pin` dan `wa_number` di Google Sheets berupa **Plain Text** agar angka nol atau format angka panjang tidak berubah.

---

## 3. Setup Folder Google Drive (Untuk Upload Foto Menu Baru)

1. Buka [Google Drive](https://drive.google.com).
2. Buat folder baru, misalnya **`WarungSeblak_MenuImages`**.
3. Klik kanan folder → **Share** → ubah *General access* menjadi **Anyone with the link** (Viewer).
4. Buka folder tersebut, lalu salin ID folder dari URL browser:
   `https://drive.google.com/drive/folders/<DRIVE_FOLDER_ID>`
5. Tempel `<DRIVE_FOLDER_ID>` tersebut ke sheet `Settings` pada baris `drive_folder_id`.

---

## 4. Deploy Google Apps Script (`backend/Code.gs`)

1. Di dalam spreadsheet `DB_WarungSeblak`, klik menu **Extensions → Apps Script**.
2. Hapus seluruh isi default di editor `Code.gs`, lalu salin-tempel seluruh isi file [`backend/Code.gs`](backend/Code.gs).
3. Klik **Save** (ikon disket atau `Ctrl+S`).
4. Klik **Deploy → New deployment**.
5. Pada ikon roda gigi (*Select type*), pilih **Web app**:
   * **Description:** `Warung Seblak API v1`
   * **Execute as:** `Me`
   * **Who has access:** `Anyone`
6. Klik **Deploy**, lalu ikuti proses otorisasi akses Google Sheets & Google Drive (*Review permissions → Advanced → Go to ... (unsafe) → Allow*).
7. Salin **Web app URL** yang muncul (berakhiran `/exec`).

---

## 5. Hubungkan Web Pelanggan (`index.html`) & Deploy Web

1. Buka [`index.html`](index.html), cari konstanta `API_URL` di bagian atas `<script>`:
   ```js
   const API_URL = ""; // Tempel Web App URL Apps Script di sini
   ```
2. Isi dengan **Web app URL** hasil deploy langkah 4.
3. Deploy folder `portal-web` (berisi `index.html`, `qr.html`, dan `img/`) ke hosting statis gratis seperti **Vercel**, **Netlify**, atau **GitHub Pages**.
4. Buka `qr.html` di browser, masukkan URL website yang sudah live, lalu unduh QR Code (SVG/PNG) untuk dicetak di meja atau kasir.
