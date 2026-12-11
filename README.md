# PuzzleKu

Aplikasi puzzle foto statis untuk GitHub Pages.

## Pasang di repository
1. Ekstrak ZIP ini.
2. Upload `index.html` dan `manifest.json` ke root repository `danbilanetwork/puzzle`.
3. Buat folder `images/`, lalu upload gambar JPG/PNG/WebP.
4. Buka Settings → Pages, pilih Deploy from a branch, branch `main`, folder `/ (root)`, lalu Save.
5. Buka `https://danbilanetwork.github.io/puzzle/`.

## Catatan
- Aplikasi membaca koleksi gambar publik dari folder `images/` menggunakan GitHub Contents API.
- Gambar yang dipilih dari perangkat hanya diproses lokal di browser, tidak otomatis diunggah ke GitHub.
- Upload langsung dari aplikasi memerlukan backend aman (misalnya Cloudflare Worker) untuk menyimpan token GitHub. Jangan menaruh token pribadi di JavaScript publik.
- Mode 9×9, 16×16, dan 32×32 tersedia. Kepingan dimainkan dengan memilih dua tile untuk saling bertukar.
