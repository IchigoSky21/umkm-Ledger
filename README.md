<h1 align="center">TokoKita</h1>

<p align="center">
  <b>Pencatat keuangan dan stok untuk UMKM, langsung di browser.</b><br>
  Catat penjualan dan belanja stok harian, pantau nilai modal dan progres BEP bulanan. Tanpa server, tanpa akun, tanpa database.
</p>

<p align="center">
  <a href="https://ichigosky21.github.io/umkm-Ledger/"><img alt="Coba sekarang" src="https://img.shields.io/badge/Coba%20sekarang-ichigosky21.github.io%2Fumkm--Ledger-4318ff?style=for-the-badge&labelColor=1b254b"></a>
</p>

<p align="center">
  <img alt="Vanilla JS" src="https://img.shields.io/badge/vanilla-JS-4318ff?style=flat-square&labelColor=1b254b">
  <img alt="Tanpa build step" src="https://img.shields.io/badge/build%20step-tidak%20ada-a3aed1?style=flat-square&labelColor=1b254b">
  <img alt="Penyimpanan: localStorage" src="https://img.shields.io/badge/data-localStorage-01b574?style=flat-square&labelColor=1b254b">
  <img alt="Ekspor: Excel" src="https://img.shields.io/badge/ekspor-Excel-01b574?style=flat-square&labelColor=1b254b">
  <a href="LICENSE"><img alt="Lisensi: MIT" src="https://img.shields.io/badge/lisensi-MIT-4318ff?style=flat-square&labelColor=1b254b"></a>
</p>

<p align="center">
  <img src="docs/preview.png" alt="Tampilan dashboard TokoKita di desktop: kartu pendapatan hari ini, valuasi modal, progres BEP bulanan, form Quick Entry, dan daftar transaksi hari ini" width="860">
</p>

<p align="center">
  <sub>Screenshot memakai data contoh. Data aslimu hanya tersimpan di browser yang kamu pakai.</sub>
</p>

---

## Apa ini?

Banyak warung dan usaha kecil mencatat penjualan di buku atau cukup mengandalkan ingatan. Akibatnya, modal yang tertanam di stok, margin tiap barang, dan jarak ke titik impas bulanan jarang terlihat jelas.

TokoKita mengubah pencatatan itu menjadi dashboard sederhana. Kamu memasukkan daftar barang beserta modal dan harga jualnya, lalu mencatat setiap penjualan atau belanja stok. Stok, pendapatan harian, nilai modal, dan progres BEP dihitung otomatis dari catatan itu.

Seluruh aplikasi berjalan di browser. Data disimpan di `localStorage`, jadi tidak perlu backend, akun, atau biaya server.

<table align="center">
  <tr>
    <td align="center"><img src="docs/preview-dark.png" alt="Tampilan tab Inventory dalam mode gelap: pencarian, filter status, tombol Add dan Export, serta tabel barang dengan margin dan status stok" width="520"></td>
    <td align="center"><img src="docs/preview-mobile.png" alt="Tampilan HP: kartu metrik ditumpuk vertikal dan navigasi pindah ke bagian bawah layar" width="190"></td>
  </tr>
  <tr>
    <td align="center"><sub>Mode gelap, tab Inventory</sub></td>
    <td align="center"><sub>Tampilan HP (navigasi di bawah)</sub></td>
  </tr>
</table>

## Cara memakai

1. Buka [TokoKita](https://ichigosky21.github.io/umkm-Ledger/). Saat pertama kali dibuka, inventaris berisi tiga barang contoh: **Nasi**, **Tahu**, dan **Tempe**.
2. Pindah ke tab **Inventory**. Ubah barang contoh atau tambah barangmu sendiri lewat **Add**. Isi stok, batas stok minimum, **COGS** (modal per unit), dan harga jual.
3. Kembali ke **Dashboard** dan catat transaksi di **Quick Entry**: pilih **Sale (Income)** atau **Restock (Expense)**, pilih barang, lalu isi jumlahnya. Kolom total terisi otomatis dari harga jual (penjualan) atau COGS (belanja stok) dikali jumlah. Kolom itu masih bisa kamu ubah.
4. Tekan **Save Transaction**. Stok berkurang untuk penjualan dan bertambah untuk belanja stok. Penjualan ditolak kalau stok tidak cukup.
5. Buka tab **Transactions** untuk melihat riwayat. Saring berdasarkan tanggal dan tipe lalu tekan **Apply**, atau hapus transaksi yang salah (stoknya dikembalikan).
6. Tekan **Export** di tab **Transactions** atau **Inventory** untuk mengunduh data sebagai file `.xlsx`.

## Fitur

- **Dashboard harian**: pendapatan hari ini beserta jumlah penjualan, nilai modal dari stok yang masih ada, dan progres pendapatan bulan berjalan terhadap target BEP.
- **Quick Entry**: satu form untuk penjualan dan belanja stok, dengan perhitungan total otomatis dan pengecekan stok sebelum penjualan disimpan.
- **Riwayat transaksi**: terbaru di atas, bisa disaring berdasarkan rentang tanggal dan tipe (semua, income, expense), dan bisa dihapus dengan konfirmasi.
- **Inventaris**: tambah, ubah, hapus, dan cari barang. Margin kotor dan status stok (**Sufficient**, **Low**, **Empty**) dihitung otomatis, dan filter **Low Stock Only** menampilkan barang yang perlu dibeli ulang.
- **Ekspor Excel**: transaksi dan inventaris diunduh sebagai `.xlsx`, dibuat langsung di browser tanpa server.
- **Mode gelap**: pilihan tema disimpan dan dipakai lagi saat halaman dibuka berikutnya.
- **Responsif**: di layar 768 px ke bawah, sidebar berubah menjadi navigasi di bagian bawah layar.
- **Tanpa akun**: tidak ada login, pelacakan, atau data yang dikirim ke server.

## Cara kerja singkat

<details>
<summary><b>Alur satu transaksi</b></summary>

1. Kamu memilih tipe, barang, dan jumlah. Total dihitung dari `price` (Sale) atau `cogs` (Restock) dikali jumlah.
2. Untuk Sale, aplikasi memeriksa `qty` barang. Kalau stok kurang dari jumlah yang dijual, transaksi dibatalkan dengan peringatan.
3. Stok barang diperbarui, lalu `umkm_inventory` disimpan ke `localStorage`.
4. Transaksi ditambahkan ke daftar (id dari `Date.now()`, tanggal, jam, kanal pembayaran), lalu `umkm_transactions` disimpan.
5. Dashboard digambar ulang dari data terbaru.
</details>

<details>
<summary><b>Rumus yang dipakai</b></summary>

| Angka | Rumus |
|---|---|
| Today's Revenue | jumlah `amount` transaksi income dengan tanggal hari ini |
| Capital Valuation | jumlah `cogs` x `qty` untuk semua barang |
| Monthly BEP | jumlah `amount` transaksi income bulan berjalan / Rp 5.000.000 x 100%. Bar penuh dan berwarna hijau saat mencapai 100%. |
| Margin | (`price` - `cogs`) / `price` x 100% |
| Status stok | **Empty** jika `qty` <= 0, **Low** jika `qty` <= `minStock`, selain itu **Sufficient** |

BEP di sini dihitung dari pendapatan, bukan dari laba, dan targetnya adalah konstanta `BEP_TARGET` di `app.js`.
</details>

<details>
<summary><b>Format data di localStorage</b></summary>

| Kunci | Isi |
|---|---|
| `umkm_transactions` | daftar transaksi |
| `umkm_inventory` | objek barang, dengan nama barang sebagai kunci |
| `theme` | `dark` atau `light` |

```json
{
  "umkm_transactions": [
    { "id": 1797659100000, "type": "income", "item": "Nasi", "qty": 5,
      "amount": 25000, "channel": "QRIS", "date": "2026-12-19", "time": "12:45" }
  ],
  "umkm_inventory": {
    "Nasi": { "cogs": 3000, "price": 5000, "qty": 50, "minStock": 10 }
  }
}
```

`type` bernilai `income` atau `expense`, dan `channel` bernilai `QRIS` atau `Cash`.
</details>

<details>
<summary><b>Isi file ekspor</b></summary>

- **Transactions_YYYY-MM-DD.xlsx**: `Date`, `Time`, `Type`, `Item`, `Quantity`, `Amount`, `Channel`.
- **Inventory_YYYY-MM-DD.xlsx**: `Item_Name`, `Current_Stock`, `Min_Stock_Limit`, `COGS`, `Selling_Price`.
</details>

<details>
<summary><b>Status PWA</b></summary>

Repo ini memuat `manifest.json` dan `sw.js`, tetapi `sw.js` belum didaftarkan oleh `app.js` maupun `index.html`, dan manifest belum memiliki ikon. Karena itu cache offline dan pemasangan sebagai aplikasi belum aktif. Kalau suatu saat didaftarkan, naikkan `CACHE_NAME` di `sw.js` (sekarang `tokokita-cache-v6`) setiap kali file yang di-cache berubah.
</details>

## Stack

| Lapisan | Teknologi |
|---|---|
| Struktur | HTML satu halaman dengan tiga tampilan dan satu modal |
| Gaya | CSS murni dengan variabel warna, mode gelap lewat kelas `dark-mode`, dan breakpoint 1024, 768, dan 480 px |
| Logika | JavaScript murni dalam satu file (`app.js`), tanpa framework |
| Penyimpanan | `localStorage` |
| Ekspor | [SheetJS](https://sheetjs.com/) `xlsx` 0.18.5 (build mini), dimuat dari jsDelivr |
| Ikon dan font | [Boxicons](https://boxicons.com/) 2.1.4 dari unpkg, Poppins dari Google Fonts |
| Hosting | GitHub Pages |

## Struktur proyek

```
├── index.html                    # tiga tampilan (Dashboard, Transactions, Inventory) dan modal inventaris
├── styles.css                    # variabel warna, komponen, mode gelap, layout responsif
├── app.js                        # state, kalkulasi, render, ekspor Excel, tema
├── manifest.json                 # metadata web app
├── sw.js                         # service worker (belum didaftarkan)
├── figma_initial_prototype.fig   # prototipe awal di Figma
├── docs/                         # screenshot untuk README
├── LICENSE
└── README.md
```

## Pengembangan

Tidak ada dependensi yang perlu dipasang, tidak ada build step, dan belum ada tes otomatis. Cukup browser modern.

```bash
git clone https://github.com/IchigoSky21/umkm-Ledger.git
cd umkm-Ledger
python3 -m http.server 8000   # buka http://localhost:8000
```

`index.html` juga bisa dibuka langsung dengan double-click karena aplikasinya tidak memakai ES modules.

> [!NOTE]
> Font, ikon, dan SheetJS dimuat dari CDN. Tanpa koneksi internet, logika aplikasi tetap jalan, tetapi ikon dan font tidak muncul dan tombol **Export** gagal.

> [!TIP]
> Mau mengganti target BEP? Ubah konstanta `BEP_TARGET` di `app.js`, lalu ubah juga teks `/ Rp 5.000.000` di kartu **Monthly BEP** pada `index.html`, karena angka di tampilan itu ditulis manual. Barang contoh awal ada di konstanta `defaultInventory` di `app.js`.

### Deploy sendiri

1. Fork repo ini.
2. Buka **Settings > Pages**, pilih **Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`.
3. Simpan, lalu tunggu beberapa menit. Alamatnya `https://<username>.github.io/<nama-repo>/`.

## Kontribusi

Menemukan bug, atau punya ide fitur untuk pencatatan UMKM? [Buka issue](https://github.com/IchigoSky21/umkm-Ledger/issues/new). Pull request juga diterima.

## Catatan

- Data hanya ada di browser yang dipakai. Menghapus data situs atau berganti perangkat akan menghilangkannya. Tidak ada akun, sinkronisasi, maupun backup, jadi ekspor ke Excel secara berkala.
- Tanggal transaksi diambil dari `toISOString()`, yaitu waktu UTC. Antara pukul 00.00 dan 07.00 WIB, transaksi tercatat dengan tanggal kemarin.
- **Export** di tab **Transactions** mengunduh semua transaksi, bukan hanya hasil filter yang sedang tampil.
- Menghapus transaksi Restock mengurangi stok tanpa batas bawah, sehingga stok bisa menjadi negatif.
- Nama barang dimasukkan ke HTML tanpa penyaringan. Hindari tanda petik dan simbol `<` `>` pada nama barang.
- Lencana **Offline** di pojok kanan atas hanyalah teks tetap, bukan indikator koneksi.
- Antarmuka aplikasi masih berbahasa Inggris.
- Ini prototipe frontend, bukan sistem akuntansi. Untuk pemakaian bisnis sungguhan, dibutuhkan validasi data, autentikasi, backup, dan penyimpanan di server.

## Referensi

- Latar belakang proyek dan referensi desain: [Canva](https://canva.link/qb2l4e7bxbjay0u).
- Prototipe awal antarmuka: `figma_initial_prototype.fig` di repo ini.

## Lisensi

- **Kode**: [MIT](LICENSE) © 2026 IchigoSky21.
- **SheetJS** (`xlsx`) dimuat dari jsDelivr di bawah lisensi Apache-2.0.
- **Boxicons** dimuat dari unpkg di bawah lisensi MIT, CC BY 4.0, atau OFL 1.1.
- **Font**: Poppins dimuat dari Google Fonts di bawah SIL Open Font License 1.1.
