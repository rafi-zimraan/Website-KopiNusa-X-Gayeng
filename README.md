# Kopi Nusa × Gayeng — Website

Landing page untuk **Kopi Nusa × Gayeng**, mobile coffee booth yang nyamperin kamu di berbagai event di Yogyakarta.

## Fitur

- **Live Tracker Lokasi** — menampilkan lokasi booth aktif, jam buka, dan hitung mundur real-time ke event berikutnya
- **Menu Online** — grid produk dengan harga, bisa langsung tambah ke keranjang
- **Keranjang Belanja** — side drawer dengan ringkasan pesanan, nama pelanggan, nomor HP, dan pilihan jam ambil
- **Checkout via WhatsApp** — pesanan dikirim otomatis ke WhatsApp penjual dalam format pesan terstruktur
- **Paspor Nusantara** — sistem stamp digital untuk pelanggan setia (10 lokasi)
- **Cerita Kami** — timeline perjalanan brand
- **Responsive** — optimal di mobile maupun desktop

## Cara Pakai

Tidak butuh build tools. Cukup buka file langsung di browser:

```bash
# Buka di browser default
open "index.html"

# Atau pakai Live Server (VS Code extension) untuk development
```

## Struktur File

```
website kopinusa/
└── index.html       # Seluruh website — HTML, CSS, dan JS dalam satu file
```

## Tech Stack

| Layer      | Teknologi                        |
|------------|----------------------------------|
| Markup     | HTML5                            |
| Styling    | CSS3 (inline, variabel CSS)      |
| Logika     | Vanilla JavaScript (ES6+)        |
| Font       | Google Fonts (Montserrat, Plus Jakarta Sans, Space Mono) |
| Deploy     | Static hosting (tidak perlu server) |

## Kustomisasi Cepat

### Ubah Menu

Cari array menu di blok `<script>` di `index.html`. Setiap item punya struktur:

```js
{ name: "Nama Produk", price: 18000, emoji: "☕", category: "kopi" }
```

### Ubah Jadwal / Lokasi Event

Cari objek jadwal event di `<script>`. Edit nama event, alamat, jam buka-tutup, dan koordinat GPS.

### Ubah Nomor WhatsApp

Cari `wa.me/` di `<script>` dan ganti nomor tujuan.

### Ubah Warna Tema

Edit variabel CSS di blok `:root` di `<style>`:

```css
:root {
  --blue: #0a92cd;
  --red:  #d62847;
  --navy: #06182a;
  --cream: #fbf7f0;
}
```

## Brand

- **Nama**: Kopi Nusa × Gayeng
- **Tagline**: Kopi nusantara yang nyamperin kamu
- **Lokasi**: Yogyakarta
- **Konsep**: Mobile coffee booth hadir di berbagai event dan lokasi publik
