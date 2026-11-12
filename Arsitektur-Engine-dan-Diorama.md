# Arsitektur Engine dan Rendering

Dokumentasi rekayasa perangkat lunak, sistem grafis 3D WebGL, sintesis audio prosedural, dan tata kelola *save state* dalam proyek **Jalur Senyap**.

---

## 🏗️ Filosofi Rekayasa: Zero-Build Web Architecture

Proyek ini dibangun di atas fondasi web terbuka standar (*Vanilla Web Standards*):
- **Tanpa Bundler Wajib:** Tidak memerlukan tahapan kompilasi Node.js, Webpack, Vite, atau Babel untuk dijalankan di browser. Cukup jalankan peladen statis atau buka melalui GitHub Pages.
- **Pemuatan Berkas Modular:** Modul dibagi berdasarkan tanggung jawab arsitektural yang jelas (`core.js`, `controller.js`, `diorama-camera.js`, `story-world.js`, `ui.js`, `audio.js`).
- **Kompatibilitas Maksimal:** Berjalan lancar di berbagai peramban modern (Chrome, Firefox, Safari, Edge) baik pada komputer desktop maupun laptop hemat daya.

---

## 🎨 Grafis 3D & Pipeline Ilustrasi (Three.js r128)

*Jalur Senyap* menggunakan **Three.js r128** yang dikustomisasi untuk menghasilkan estetika komik ilustratif Eropa (*ligne claire* ala Moebius):

```
[Geometri Bangunan & Alam] -> [JSAtelier Kit Batching] -> [MeshToonMaterial + Custom Ramp] 
                                                                   |
[Kamera Perspektif FOV 52°] <--- [Inked Outline Contour Shader] <---+
```

### 1. Sistem Kamera Ilustratif (`diorama-camera.js`)
* Sudut pandang *Perspective Camera* dengan FOV 52 derajat vertikal.
* Pelacakan titik fokus mulus (*exponential lerp*) setinggi 1.35 meter di atas posisi karakter.
* Algoritma *Terrain Clearance* yang mencegah kamera menembus tanah bukit pasir (`groundY + 0.45m`).

### 2. Optimasi Batching & Instancing (`atelier.js`)
* Untuk merender ribuan pohon kurma, cemara gurun, amphora minyak, dan struktur batu tanpa menurunkan framerate, `JSAtelier.batchStatic()` menggabungkan mesh statis menjadi satu *buffer geometry* terpadu.
* Mengurangi jumlah *draw calls* WebGL secara drastis dari ratusan menjadi hanya belasan per frame, menjaga performa tetap stabil di 60 FPS.

### 3. Pewarnaan Cel-Shading & Garis Tinta
* Menggunakan `MeshToonMaterial` yang dipadukan dengan tekstur gradien kustom (*gradient ramp*) untuk menghasilkan transisi bayangan yang tegas namun lembut.
* Garis kontur tinta (*hand-inked lines*) dirender secara prosedural di sepanjang tepian struktur arsitektur untuk meniru gambar goresan pena komik fisik.

---

## 🔊 Sintesis Audio Prosedural (`audio.js`)

Seluruh lanskap suara dihasilkan langsung melalui **Web Audio API** tanpa memerlukan berkas audio MP3 berukuran besar yang memberatkan jaringan:

* **Sintesis Angin Dinamis:** Osilator *white/pink noise* dengan penyaring *band-pass filter* yang frekuensinya berubah-ubah mengikuti kecepatan lari karakter dan status cuaca badai.
* **Resonansi Kerang Suara:** Generator gelombang sinus harmonik ganda yang menghasilkan nada vokal hangat menyerupai desau angin di dalam cangkang kerang laut.
* **Langkah Kaki Kontekstual:** Pemicu suara langkah kaki yang otomatis menyesuaikan frekuensi suara tergantung permukaan tanah yang diinjak (pasir gurun, lantai batu pualam, atau titian kayu).

---

## 💾 Manajemen State & Sistem Simpan (`core.js`)

Penyimpanan progres perjalanan dikelola secara deterministik di `localStorage` dengan kunci `jalur-senyap-demo1`:

* **Integritas State (Validasi Menyeluruh):**
  - Menguji keabsahan urutan quest, integritas fisik barang bawaan, riwayat pilihan dialog, dan koordinat posisi.
  - Mencegah data rusak atau tidak konsisten dengan skema kanon.
* **Migrasi Lintas Versi Otomatis:**
  - Fungsi `migrate()` sanggup mendeteksi save data warisan versi lama (v4 dan v5), membuat berkas cadangan otomatis (`backup-v4`/`backup-v5`), lalu memetakan posisi pemain secara aman ke titik pos terdekat yang diperbarui tanpa menghilangkan catatan pencapaian pemain.

---

## 🧪 Rangkaian Pengujian Otomatis (`npm test`)

Kualitas kode dan konsistensi kanon diuji melalui skrip pengujian berbasis Node.js:
1. `tests/quest.cjs`: Menguji seluruh 16 kombinasi cabang dialog, penolakan aksi di luar urutan, dan idempotensi hadiah quest.
2. `tests/canon.cjs`: Memverifikasi batas informasi pembicara, keselarasan nama tokoh dengan Story Bible, dan larangan dialog yang bertentangan dengan aturan kanon.
3. `tests/test.cjs`: Menguji collision fisika tebing, fungsi titian dua arah, serta integritas geometri karakter 3D.
4. `tests/quest-navigation.cjs`: Menjalankan bot simulasi gerak untuk memastikan seluruh 29 titik quest Bab 0 dapat dicapai secara fisik melalui traversal murni tanpa teleportasi.
