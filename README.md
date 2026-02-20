# Neon Kenzo - Visualisasi Partikel 3D Interaktif

Web "Neon Kenzo" ini adalah sebuah situs web interaktif yang menampilkan visualisasi partikel 3D dengan efek neon yang menakjubkan.

## Deskripsi Umum
- **Judul**: Neon Kenzo
- **Tema**: Visualisasi partikel 3D dengan efek cahaya neon dan animasi dinamis
- **Teknologi Utama**: Menggunakan library Three.js untuk rendering WebGL, bersama dengan efek post-processing seperti bloom (cahaya menyala), dan animasi menggunakan Anime.js
- **Tujuan**: Menampilkan partikel-partikel yang membentuk berbagai geometri 3D dengan transisi halus dan efek cahaya neon yang indah

## Fitur Utama
1. **Bentuk Partikel**:
   - Bola (Sphere)
   - Kotak (Cube)
   - Piramida (Pyramid)
   - Torus (Donat)
   - Galaxy (Galaksi)
   - Wave (Gelombang)
   - Partikel dapat berubah bentuk secara interaktif dengan klik tombol atau canvas

2. **Skema Warna**:
   - Fire: Warna api (merah-oranye)
   - Neon: Warna neon klasik (magenta-cyan)
   - Nature: Warna alam (hijau-biru)
   - Rainbow: Pelangi
   - Pengguna dapat memilih skema warna melalui tombol di bawah

3. **Animasi dan Efek**:
   - **Morphing**: Transisi halus antar bentuk dengan efek swirl (pusaran) dan noise (gangguan acak)
   - **Idle Animation**: Gerakan halus partikel saat tidak sedang morphing, seperti aliran air atau pernapasan
   - **Bloom Effect**: Efek cahaya menyala yang membuat partikel terlihat seperti neon
   - **Starfield**: Latar belakang bintang-bintang untuk atmosfer ruang angkasa
   - **Fog**: Kabut halus untuk kedalaman visual

4. **Interaktivitas**:
   - Klik canvas atau tombol "Ubah Bentuk" untuk memicu morphing
   - Kontrol kamera dengan mouse (orbit, zoom, rotasi otomatis)
   - Pemilihan warna dengan klik opsi warna

## Cara Kerja Teknis
- **Partikel System**: 15.000 partikel yang diposisikan dalam geometri 3D menggunakan algoritma matematika (Fibonacci sphere untuk bola, distribusi acak untuk bentuk lain)
- **Shader**: Custom vertex dan fragment shader untuk rendering partikel dengan ukuran, opacity, dan efek cahaya dinamis
- **Noise**: Menggunakan Simplex Noise untuk gerakan organik dan variasi warna
- **Post-Processing**: Effect Composer dengan Unreal Bloom Pass untuk efek cahaya neon
- **Loading Screen**: Progress bar saat inisialisasi untuk pengalaman pengguna yang baik

## Fungsi-Fungsi Utama dalam Kode

Berikut adalah penjelasan fungsi-fungsi JavaScript utama yang digunakan dalam aplikasi ini:

### Fungsi Pembuatan Bentuk (Shape Generators)
- **`generateSphere(count, size)`**: Membuat posisi partikel untuk bentuk bola menggunakan algoritma Fibonacci sphere untuk distribusi merata.
- **`generateCube(count, size)`**: Menghasilkan posisi partikel untuk bentuk kubus dengan distribusi acak pada setiap sisi.
- **`generatePyramid(count, size)`**: Membuat bentuk piramida dengan distribusi partikel pada base dan sisi menggunakan algoritma Monte Carlo.
- **`generateTorus(count, size)`**: Menghasilkan bentuk torus (donat) menggunakan koordinat polar.
- **`generateGalaxy(count, size)`**: Membuat pola galaksi dengan lengan spiral dan variasi tinggi.
- **`generateWave(count, size)`**: Menghasilkan bentuk gelombang sinusoidal dengan variasi kompleks.

### Fungsi Inisialisasi dan Setup
- **`init()`**: Fungsi utama yang menginisialisasi seluruh aplikasi, termasuk scene, kamera, renderer, kontrol, dan sistem partikel. Juga menangani loading screen dengan progress bar.
- **`setupPostProcessing()`**: Mengatur efek post-processing seperti bloom menggunakan EffectComposer dan UnrealBloomPass.
- **`createStarfield()`**: Membuat latar belakang bintang-bintang dengan shader custom untuk efek cahaya.
- **`setupParticleSystem()`**: Menginisialisasi geometri dan material partikel, termasuk atribut untuk posisi, ukuran, opacity, dan warna.

### Fungsi Animasi dan Update
- **`animate()`**: Loop utama animasi yang dipanggil setiap frame, menangani update kontrol kamera dan rendering.
- **`updateMorphAnimation(positions, effectStrengths, elapsedTime, deltaTime)`**: Mengelola animasi morphing antar bentuk dengan interpolasi Bézier, efek swirl, dan noise.
- **`updateIdleAnimation(positions, effectStrengths, elapsedTime, deltaTime)`**: Mengatur gerakan halus partikel saat idle menggunakan noise untuk efek aliran organik.
- **`triggerMorph()`**: Memicu transisi morphing ke bentuk berikutnya, mengatur posisi swarm dan animasi menggunakan Anime.js.

### Fungsi Warna dan Efek
- **`updateColorArray(colors, positionsArray)`**: Menghitung warna partikel berdasarkan skema warna yang dipilih dan posisi partikel menggunakan HSL color space.
- **`updateColors()`**: Memperbarui array warna partikel dan menandai geometri untuk update.

### Fungsi Event Handler
- **`onCanvasClick(event)`**: Menangani klik pada canvas untuk memicu morphing, kecuali jika klik pada kontrol UI.
- **`onWindowResize()`**: Menyesuaikan ukuran kamera dan renderer saat jendela browser diubah ukurannya.

### Fungsi Utilitas
- **`createStarTexture()`**: Membuat tekstur radial untuk partikel bintang menggunakan canvas 2D.

Semua fungsi ini bekerja bersama untuk menciptakan visualisasi 3D interaktif yang responsif dan menarik.

## Penggunaan
- Buka `index.html` di browser modern yang mendukung WebGL
- Tunggu loading selesai
- Klik area canvas atau tombol untuk mengubah bentuk
- Pilih skema warna dengan klik opsi di bawah
- Nikmati visualisasi 3D interaktif dengan efek neon

Web ini cocok untuk demonstrasi teknologi WebGL, seni digital, atau sebagai inspirasi untuk proyek visualisasi data 3D. Kode sumber lengkap ada di dalam file HTML, menggunakan ES6 modules untuk import library eksternal.

## Lisensi
© 2025 Muhammad Dani Sahputra. All Rights Reserved.