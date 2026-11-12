# Mekanika dan Kontrol Permainan

Dokumen panduan teknis pengendalian karakter, kamera 3D perspektif, manajemen kondisi kiriman, dan sistem lingkungan dalam *Jalur Senyap*.

---

## 🎮 Skema Kontrol Lengkap (Keyboard & Mouse)

| Aksi | Tombol Utama | Alternatif | Keterangan / Fungsi Gameplay |
| :--- | :--- | :--- | :--- |
| **Gerak Maju / Mundur** | `W` / `S` | Panah Atas / Bawah | Bergerak searah hadapan kamera. |
| **Gerak Kiri / Kanan** | `A` / `D` | Panah Kiri / Kanan | Melangkah menyamping (*strafe*). |
| **Lari Cepat (Sprint)** | `Shift Kiri` / `Kanan` | — | Meningkatkan kecepatan dasar dari 5.8 m/s menjadi 9.0 m/s. |
| **Melompat (Jump)** | `Spasi` | — | Melompat dengan impuls vertikal 9.8 m/s. |
| **Melayang (Glide)** | Tahan `Spasi` di udara | — | Merentangkan jubah layar. Mengonsumsi *Glide Meter* (4.5 detik standar, terisi penuh saat menjejak tanah). |
| **Seluncur Pasir (Slide)** | `Shift` saat lari di turunan | — | Berseluncur menuruni lereng pasir (*sand slope*) dengan momentum tinggi. |
| **Interaksi / Bicara** | `E` | Klik Kiri NPC / Objek | Berbicara dengan karakter, memeriksa catatan, atau menaiki tangga. |
| **Lempar Sauh (Grapple)** | `F` | **Klik Kanan Mouse** | Melontarkan sauh titian cepat ke titik tumpuan tebing dalam jarak hingga 58 meter. |
| **Pindai Jejak (Scout Scan)** | `Q` | — | Meminta Ruru mengendus kestabilan tanah tebing dan mendeteksi medium gaung. |
| **Pasang Tangga Tali** | `L` | Tombol `E` di patok tebing | Memasang tangga ekspedisi permanen yang menetap di dunia permainan. |
| **Pilihan Dialog** | `1` atau `A` / `2` atau `B` | Klik Opsi di Layar | Memilih respons dialog; `E` / `Spasi` / `Enter` untuk lanjut dialog. |
| **Buku Catatan Jalur** | `Tab` / `J` | — | Membuka jurnal catatan tugas, dokumen temuan, dan inventori perlengkapan. |
| **Peta Dunia (Atlas)** | `M` | — | Membuka peta topografi Tanah Sada dan sebaran menara simpul. |
| **Menu Bantuan** | `H` | — | Menampilkan rangkuman bantuan kontrol di layar. |
| **Jeda / Kembali** | `Esc` | — | Membuka menu jeda atau menutup layar antarmuka yang aktif. |
| **Putar Sudut Pandang** | Gerakan Mouse | Drag Klik Kiri | Mengorbit kamera secara halus mengelilingi karakter. |
| **Jarak Kamera (Zoom)** | Scroll Wheel Mouse | — | Mengatur jarak kamera dari 3.0 meter hingga 9.0 meter. |

---

## 📷 Kamera 3D Perspektif & Ergonomi Penglihatan

Sistem kamera permainan (`JSIllustratedCamera`) dirancang khusus untuk petualangan third-person yang nyaman:
* **Sudut Pandang Vertikal (FOV 52°):** Menghindari distorsi lengkung tepi lensa (*fisheye*) yang sering memicu mabuk visual (*motion sickness*) pada monitor modern, sekaligus memberikan kedalaman skala arsitektur yang megah ala komik Moebius.
* **Titik Fokus Proporsional:** Kamera selalu melacak titik setinggi 1.35 meter di atas posisi Nara (sejajar dada/bahu), menjaga keseimbangan visual antara ekspresi karakter dan cakrawala tujuan.
* **Penyesuaian Jarak Dinamis:** Kamera secara otomatis sedikit mundur (+1.4 meter) saat Nara merentangkan jubah layarnya agar pemain leluasa membaca titik pendaratan.
* **Pencegah Tabrakan Tanah (*Terrain Clearance*):** Algoritma lereng secara otomatis mengangkat posisi kamera minimal 0.45 meter di atas kontur bukit pasir agar sudut pandang pemain tidak tembus ke dalam tanah.

---

## 📦 Manajemen Integritas Paket Kurir

Di *Jalur Senyap*, kamu adalah kurir profesional. Kondisi muatan yang kamu bawa menentukan keberhasilan tugas dan penerimaan masyarakat:

1. **Batas Muatan Fisik:** Tas peredam memiliki kapasitas terukur. Membawa muatan berat (*Heavy Cargo*, seperti dua ikat perbekalan di Bab 0) akan memperlambat laju lari sebesar 6% serta mempercepat habisnya daya tahan melayang jubah layar sebesar 25%.
2. **Integritas Pembungkus:**
   - **Benturan Ketinggian:** Jatuh dari tebing lebih dari 6 meter akan merusak lapisan pembungkus paket sebanding dengan jarak jatuh, selain memicu guncangan pada karakter.
   - **Pencegah Kerusakan:** Manfaatkan jubah layar sebelum menyentuh tanah atau cari lereng pasir untuk mengubah momentum jatuh menjadi seluncuran.
3. **Pilihan Sikap Kurir (Kejujuran):**
   - Bila kiriman mengalami kerusakan atau disita sebagian oleh prajurit di pos pemeriksaan, pilihan dialogmu di hadapan Kepala Pos menentukan reputasimu. Melaporkan kondisi nyata secara jujur selalu memperkuat **Nama Baik** (*Reputation*) antarbangsa.

---

## 🌦️ Sistem Cuaca Dinamis

Cuaca di Tanah Sada memiliki dampak langsung pada fisika traversal:

* **Hari Hangat (*Warm Clear*):** Jarak pandang terjauh, pergerakan stabil, laju glide konsisten.
* **Hari Berkabut (*Misty / Silin Fog*):** Kabut tebal membatasi pandangan mata; pemain dianjurkan mengikuti jalur lentera kuning dan memanfaatkan lentera ekor Ruru.
* **Badai Pasir (*Heavy Storm*):**
  - Hembusan angin kencang mendorong karakter ke samping saat melayang di udara (+2.8 m/s).
  - Hambatan pasir mempercepat habisnya stamina jubah layar hingga 1.8 kali lipat.
  - Pemain disarankan memanfaatkan dinding ngarai atau lorong saluran air kuno untuk berteduh (*Shelter Mechanics*).
