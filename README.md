# Super Jaka: KW 456 — 2D Platformer (GitHub Pages)

Game edukasi 2D platformer bertema wajib lapor sertipikat **KW 456** milik **Kantor Pertanahan Kota Administrasi Jakarta Barat**, lengkap dengan karakter **Jaka**, **Arta**, **Barrat**, **Yuliandi**, serta mobil layanan **New Larasita**.

## Struktur Folder
```text
super-jaka-kw456/
├── index.html
├── assets/
│   ├── jaka.webp
│   ├── arta.webp
│   ├── barrat.webp
│   ├── yuliandi.webp
│   └── larasita.webp
└── README.md
```

## Cara Upload & Tayang di GitHub Pages (Full GitHub)
1. Buat repository baru di GitHub (set ke **Public**), misalnya `super-jaka-kw456`.
2. Ekstrak file ZIP ini, lalu upload semua isinya (`index.html`, folder `assets/`, dan `README.md`) ke branch `main`.
3. Masuk ke **Settings → Pages**.
4. Pada **Build and deployment → Source**, pilih **Deploy from a branch**, pilih branch **`main`** dan folder **`/(root)`**, lalu klik **Save**.
5. Tunggu ±1 menit, game langsung bisa dimainkan di `https://<username>.github.io/<nama-repo>/`.

## Catatan Edit Cepat
- Semua jalur aset sudah menggunakan *relative path* (`./assets/...`) sehingga aman untuk GitHub Pages.
- Untuk mengganti karakter atau mobil, cukup timpa file gambar di folder `assets/` dengan nama file yang sama.
- Untuk mengubah teks dialog, kecamatan, atau *closing statement* **Yuliandi**, edit bagian `<script>` di dalam `index.html`.
