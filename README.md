# DAVILA SYSTEM 2.0

Aplikasi tracker latihan dengan sistem Hunter, quest, XP, level, dan penyimpanan progres lokal.

## Isi repository

- `index.html` — aplikasi utama (sudah termasuk audio ARISE).
- `manifest.json` — konfigurasi instalasi PWA.
- `sw.js` — service worker untuk cache/offline dasar.
- `icon.svg` — ikon aplikasi.

## Cara memasang di GitHub Pages

1. Buat repository baru di GitHub.
2. Upload semua file di folder ini ke bagian paling utama/root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/(root)`, lalu tekan **Save**.
6. Tunggu proses deployment selesai. Buka alamat GitHub Pages yang ditampilkan.

## Catatan

- Jangan ubah nama `index.html`, `manifest.json`, atau `sw.js`.
- Data pemain disimpan di browser/perangkat masing-masing melalui localStorage. Data tidak otomatis tersinkron antarperangkat.
- Audio ARISE sudah tertanam di dalam `index.html`; tidak perlu upload MP3 terpisah.
- Untuk pembaruan aplikasi, unggah ulang file yang diperbarui. Jika tampilan lama masih muncul, muat ulang situs atau bersihkan cache situs.
