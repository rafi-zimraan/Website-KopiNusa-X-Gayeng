# CLAUDE.md — Kopi Nusa × Gayeng Website

## Gambaran Proyek

Website landing page statis untuk **Kopi Nusa × Gayeng**, brand mobile coffee berbasis di Yogyakarta. Seluruh kode ada dalam satu file: `index.html` — tidak ada framework, tidak ada build tools, tidak ada dependencies eksternal selain Google Fonts.

## Arsitektur

- **Single file**: `index.html` berisi HTML + CSS (inline `<style>`) + JavaScript (inline `<script>`)
- **Zero build step**: buka langsung di browser, tidak perlu `npm install` atau server lokal
- **No external JS**: semua logika (cart, tracker, countdown, animasi) ditulis vanilla JS

## Sections & ID Penting

| ID         | Fungsi                                         |
|------------|------------------------------------------------|
| `#nav`     | Navigasi fixed, berubah saat scroll            |
| `#hero`    | Hero section + live tracker lokasi event       |
| `#cara`    | Cara Pesan (3 langkah)                         |
| `#lokasi`  | Scroll anchor untuk tracker lokasi             |
| `#menu`    | Grid menu produk (dirender lewat JS)           |
| `#paspor`  | Paspor Nusantara — stamp loyalty system        |
| `#cerita`  | Cerita Kami + timeline brand                   |
| `footer`   | Footer dengan link sosial & info kontak        |
| `#drawer`  | Side drawer keranjang belanja                  |
| `#overlay` | Backdrop untuk drawer                          |

## CSS

- Variabel warna di `:root`: `--blue`, `--red`, `--navy`, `--cream`, `--ink`
- Utility classes: `.btn`, `.btn-red`, `.btn-blue`, `.btn-ghost`, `.wrap`, `.mono`, `.section`
- Semua CSS ada di blok `<style>` di dalam `<head>`
- Responsive breakpoints pakai `@media` di dalam blok `<style>` yang sama (sekitar baris 1300+)

## JavaScript

- Semua JS ada di blok `<script>` di bagian bawah `<body>`
- **Menu data**: array objek di dekat awal script (cari `const MENU` atau array dengan field `name`, `price`, `emoji`)
- **Event/Lokasi data**: objek dengan jadwal event mingguan (nama, alamat, jam, koordinat)
- **Cart**: disimpan di memory (array `cart`), dikirim ke WhatsApp via `wa.me` saat checkout
- **Countdown**: real-time hitung mundur ke jam buka event berikutnya
- **IntersectionObserver**: untuk animasi `.reveal` saat scroll

## Konvensi

- Bahasa konten: **Bahasa Indonesia**
- Font headings: Montserrat (weight 700–900)
- Font body: Plus Jakarta Sans
- Font monospace/data: Space Mono
- Gunakan variabel CSS yang sudah ada, jangan hardcode warna baru
- Jika menambah section baru, ikuti pola `.section` + `.wrap` yang sudah ada

## Cara Edit yang Umum

- **Ubah menu**: cari array menu di `<script>`, edit name/price/emoji/category
- **Ubah jadwal event**: cari objek jadwal/lokasi di `<script>`
- **Ubah warna**: edit variabel di `:root` di `<style>`
- **Tambah item timeline**: cari `.timeline` di HTML dan duplikasi elemen `.tl`
- **Ubah nomor WhatsApp**: cari `wa.me/` di `<script>`
