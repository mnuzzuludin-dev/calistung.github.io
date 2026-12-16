# Dunia Cerdas — Aplikasi CALISTUNG

Website statis ramah anak (mendukung PWA / offline) untuk belajar membaca, menulis, dan berhitung. Dibuat menggunakan HTML, CSS, dan JavaScript murni.

## Menjalankan
Buka `index.html` melalui web server lokal (mis. XAMPP `http://localhost/calistung/`) atau GitHub Pages agar fitur mikrofon dan PWA (Service Worker) berjalan penuh.

## Upload ke GitHub Pages
1. Buat repository baru di GitHub.
2. Upload seluruh berkas aplikasi ke bagian paling atas/root repository: `index.html`, `manifest.json`, `sw.js`, `logo-cangkir-sufi.png`, `icon.svg`, dan `README.md`. Logo PNG wajib disertakan karena dipakai oleh halaman dan manifest.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch tempat berkas diunggah (biasanya `main`) dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses publikasi, kemudian buka alamat GitHub Pages yang ditampilkan. Untuk repository project, URL biasanya berbentuk `https://<akun>.github.io/<nama-repository>/`.

Path aset dan Service Worker dibuat relatif terhadap folder aplikasi, sehingga tetap berfungsi pada URL project GitHub Pages. Jangan memindahkan berkas aplikasi ke dalam subfolder repository.

## Fitur
- **Tampilan Sederhana & Ramah Anak**: Navigasi bar atas ringkas dengan tombol **Beranda**, kartu menu besar berwarna cerah, serta efek suara ramah anak.
- **Membaca**:
  - Belajar huruf A–Z dengan contoh bergambar dan pelafalan Indonesia.
  - Belajar suku kata yang dibagi menjadi **Dasar**, **Lengkap**, dan **Akhiran**, serta latihan mengeja 169 suku kata berdasarkan huruf penyusunnya.
  - Latihan membaca huruf, 30 kata, dan 20 kalimat dengan pemeriksaan suara (Speech Recognition `id-ID`) serta tombol cadangan **Sudah Saya Baca**.
- **Menulis**:
  - Pilihan latihan **Huruf Besar (A–Z)**, **Huruf Kecil (a–z)**, dan **Angka (0–9)**.
  - Panduan menulis dengan jalur samar, **garis putus-putus**, **tanda panah arah**, dan **nomor urutan (`1, 2, 3`)**.
  - Tombol **Lihat Contoh** untuk animasi cara menulis serta pengecekan kesesuaian goresan pada kanvas.
- **Berhitung**:
  - Mengenal angka 1–20 dengan hitungan apel visual.
  - Soal tambah dan kurang dengan 3 tingkat kesulitan: **Mudah (1–5)**, **Sedang (1–10)**, dan **Lanjut (1–20)**.
- **Permainan & Kuis**:
  - Permainan **Tebak Huruf Rahasia** (30 kata bergambar).
  - **Kuis Pintar** dengan **115 soal berbeda** (Membaca, Berhitung, Dunia Sekitar), pilihan **Ronde 10 Soal** dengan kartu skor akhir maupun **Jelajah Semua (115)**.
- **Prestasi & Pengaturan**:
  - Bintang, lencana bertahap (`5 → 10 → 20 → 35`), serta progres bar dinamis.
  - Nama pemain, tombol suara, dan **Verifikasi Orang Tua** (soal hitung) sebelum mengatur ulang progres.
  - Progres tersimpan pada `localStorage` browser/perangkat dan aplikasi dapat dipasang sebagai **PWA** lewat `manifest.json` dan `sw.js`.

## Pemeriksaan Bacaan dengan Suara
Fitur ini menggunakan Web Speech API (`SpeechRecognition`/`webkitSpeechRecognition`). Dukungan berbeda antarperamban; gunakan Google Chrome atau Microsoft Edge versi terbaru, izinkan akses mikrofon, dan buka situs melalui `http://localhost/calistung/` atau HTTPS (GitHub Pages menyediakan HTTPS), bukan langsung dari `file://`. Pengenalan suara otomatis juga memerlukan layanan suara browser dan koneksi internet, yang kadang tidak tersedia meski halaman tetap bisa dibuka. Jika layanan tidak tersambung atau perangkat sedang luring, anak tetap dapat berlatih menggunakan tombol **Sudah Saya Baca**.

Contoh pelafalan menggunakan satu layanan suara berbahasa Indonesia agar suaranya konsisten. Koneksi internet diperlukan untuk memutar contoh suara; jika layanan gagal, aplikasi menampilkan pemberitahuan dan tidak mengganti ke suara berbahasa lain.
