# Landing page · AI App & Automation Bootcamp (19 Desember 2026)

Halaman promosi workshop TDA Solo Raya AI Club. Satu berkas `index.html` + folder `assets/`, tanpa build step. Di-host gratis di GitHub Pages:

**https://bangbim90.github.io/aiclub-bootcamp/**

## Cara mengubah konten

Semua teks ada di `index.html`. Cari penanda `<!-- EDITABLE: ... -->` untuk bagian yang memang menunggu keputusan panitia.

| Yang diubah | Di mana |
| --- | --- |
| Harga & nama tier | `<div class="price-grid">`, ganti teks `Segera diumumkan` |
| Jam rundown | `<ol class="timeline">`, ubah `<time>` dan judulnya; hapus `.draft-badge` saat jadwal final |
| Nomor WhatsApp & teks pra-isi | semua `href="https://wa.me/6285281392720?text=..."` (3 tempat: hero, footer, bilah bawah) |
| Tanggal / jam / lokasi | `<ul class="hero-facts">` dan seksi footer |
| Nama & jabatan pembicara | `<div class="speaker-body">` |
| FAQ | `<details>` di seksi `#faq` |
| Logo organizer | `assets/logo-*.png` (versi vektor lebih bagus; tinggi tampil 32px HP / 42px desktop) |
| Foto pembicara | `assets/ekonov.jpg`, `assets/falah.jpg` (4:5, object-fit cover) |
| Gambar preview WhatsApp | `assets/og.jpg` (1200×630) + tag `og:image` di `<head>` |

Setelah mengubah, commit dan push ke branch `main` di repo `bangbim90/aiclub-bootcamp`. GitHub Pages menerbitkan ulang otomatis dalam ~1 menit.

## Catatan status (27 Nov 2026)

- **Hosting belum aktif**: repo + workflow GitHub Pages sudah siap, tetapi akun GitHub belum pernah menyalakan Pages. Token yang tersedia tidak punya izin `Pages` (API balas 403), dan token Cloudflare ditolak dari IP VPS ini (kode 9109). Perlu satu klik manual: Settings repo → Pages → Source: **GitHub Actions**.
- Harga, kuota, dan fasilitas **belum ada** di halaman: blok tier hanya placeholder, tidak ada angka karangan.
- Rundown ditandai "sementara" karena Bang Bim belum final.
- Foto pembicara dipotong dari flyer resmi (bukan foto studio). Ganti bila ada foto resmi.
- Halaman ditandai "halaman uji" di footer sampai konten final disetujui.
- Pratinjau tampilan tersimpan di `pratinjau/` (HP 375px dan desktop 1280px).

## Struktur

```
index.html            seluruh halaman (CSS + JS inline)
assets/og.jpg         preview link WhatsApp 1200x630
assets/ekonov.jpg     foto pembicara 792x990
assets/falah.jpg      foto pembicara 792x990
assets/logo-*.png     tiga logo organizer, latar transparan
.nojekyll             supaya GitHub Pages tidak memproses lewat Jekyll
```

CTA memakai `https://wa.me/6285281392720` dengan teks pra-isi "Halo, saya mau daftar AI App & Automation Bootcamp 19 Des".
