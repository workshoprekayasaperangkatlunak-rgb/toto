# Selamat Hari Santri 2026 — KH. Toto Idris Taufiq, S.Ag.

Halaman ucapan Hari Santri Nasional berbasis **HTML + CSS murni** (tanpa framework, tanpa build step). Foto poster menjadi pusat tampilan, dengan KH. Toto Idris Taufiq, S.Ag. sebagai bintang utama.

## Menjalankan

Cukup buka `index.html` di browser (Chrome, Edge, Firefox, atau Safari).

Untuk hasil paling optimal — termasuk pemuatan font Google — jalankan lewat server lokal:

```bash
npx serve .
```

lalu buka alamat yang ditampilkan.

## Struktur

```
index.html                 Halaman utama
style.css                  Seluruh tampilan & animasi
assets/
  foto-utama.png           Poster utama (hero)
  foto-potret.png          Potret untuk kartu "Bintang Utama"
  foto-avatar.png          Foto profil bulat di kartu ucapan
  pattern.svg              Ornamen pola geometris latar
README.md
```

## Mengganti foto

- **Poster utama** → ganti `assets/foto-utama.png`.
- **Potret bintang utama** → ganti `assets/foto-potret.png` (rasio 3:4).
- **Avatar bulat** → ganti `assets/foto-avatar.png` (rasio 1:1).

Potret dan avatar saat ini dipotong dari poster agar tampil lebih fokus.
Jika memakai foto baru, sesuaikan `width` dan `height` pada tag `<img>` di `index.html` bila rasionya berbeda.

## Catatan

- Tombol **Bagikan** mengarah ke WhatsApp (`wa.me`) dengan teks ucapan yang sudah terisi.
- Font dimuat dari Google Fonts; bila offline, browser memakai font cadangan.
- Mendukung tampilan responsif hingga layar 320 px dan preferensi `prefers-reduced-motion`.
