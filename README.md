# 🚀 UPDATE v2.5.75 — Major Features & Performance Improvement

Rangkuman pembaruan dari **v2.5.54 hingga v2.5.75**. Membawa peningkatan performa rendering, fitur editing, Color Grading, Shape Mask, sistem cache, serta penyempurnaan antarmuka aplikasi.

## ⚡ Render Engine & Performance

- Optimasi rendering hingga 600–800 FPS pada konfigurasi yang kompatibel.
- Optimalisasi NVDEC, CUDA, dan NVENC.
- Smart Adaptive Render untuk memilih jalur pemrosesan yang lebih efisien.
- Peningkatan performa Cycle Reuse.
- Optimasi rendering video dengan Fade In dan Fade Out.
- Optimasi rendering static image dan PNG overlay.
- GPU Resident Overlay untuk mengurangi transfer data berulang.
- Optimalisasi GPU Scaling dan Crop.
- Peningkatan kompatibilitas hardware decoding.
- Optimasi pemrosesan Color Grading dan Adjustment.
- Optimalisasi rendering subtitle dengan Fade.
- Peningkatan efisiensi pemrosesan audio.
- Direct AAC Copy untuk audio yang kompatibel.
- Peningkatan stabilitas rendering video berdurasi panjang.

## 💾 Advanced Cache System

- Persistent Loop Cache.
- Lossless Loop Processing Cache.
- Compressed Lossless Cache.
- Adaptive Cache Selection.
- Cache Color Grading dan Saturation.
- Cache background video yang berulang.
- Cache static image dan overlay.
- Cache Adjustment dan Filter.
- Cache segmen Fade In, Reusable Cycle, dan Fade Out.
- Penggunaan kembali cache pada render berikutnya.
- Pemanfaatan cache background ketika durasi output berubah dan konfigurasi visual tetap sama.
- Verifikasi otomatis kualitas piksel dan integritas cache.
- Pemulihan otomatis apabila cache rusak atau tidak kompatibel.

## 🎨 Color Grading & Filter

- Penambahan 200 preset Filter.
- Dedicated Filter Track pada timeline.
- Dukungan Filter pada Editor dan MasterLoop.
- Pengaturan durasi Filter secara independen.
- Adjustment otomatis mengikuti durasi proyek.
- Advanced Color Grading.
- Temperature, Tint, Gamma, Exposure, Highlights, Shadows, Whites, Blacks, RGB Gain, dan HDR Look.
- Reset seluruh parameter Color Grading.
- Optimasi pemrosesan Filter dan Adjustment statis.

## 🔷 Professional Shape Mask

Tersedia 11 bentuk mask:

- Horizontal
- Vertical
- Mirror
- Circle
- Rectangle
- Rounded Rectangle
- Heart
- Star
- Diamond
- Triangle
- Draw Mask

Fitur Shape Mask:

- Pengeditan langsung pada Live Preview.
- Drag and Move.
- Resize horizontal dan vertical.
- Resize proporsional.
- Rotation Control.
- Feather Control.
- Roundness Control.
- Invert Mask.
- Custom Draw Mask dengan titik polygon yang dapat diedit menggunakan mouse.
- Menambahkan dan menghapus titik Draw Mask.
- Penyempurnaan lengkungan Circle, Rounded Rectangle, dan Heart.
- Directional Feather khusus Horizontal, Vertical, dan Mirror.
- Penyimpanan konfigurasi Mask pada proyek.

## 🎵 Audio Spectrum & Visualizer

- Total 302 pilihan Spectrum Style.
- Peningkatan performa pemrosesan Spectrum.
- Penyempurnaan kontrol warna dan gradient.
- Peningkatan kompatibilitas Spectrum dengan teks dan overlay.
- Optimalisasi Playlist dan audio visualizer.

## 🕌 Quran Caption & AI Subtitle

- Dukungan pembuatan Quran Caption untuk beberapa source audio.
- Pemisahan track teks Arab dan terjemahan.
- Pengaturan font, warna, ukuran, dan posisi secara independen.
- Arabic Verse Number Style.
- Pilihan format nomor ayat.
- Penyempurnaan tampilan teks Arab dan RTL.
- Wide Area Quran Translation.
- Review Segments dengan pencarian dan pengaturan timing.
- Peningkatan akurasi sinkronisasi subtitle.
- Optimasi rendering subtitle statis dan animasi Fade.
- Peningkatan pemrosesan AI Subtitle untuk multiple audio.

## 📁 Export & Output

- Informasi source otomatis dalam file TXT setelah export.
- Informasi nama dan lokasi source audio.
- Informasi source background image dan video.
- Audio Tracklist dengan timestamp dan judul otomatis.
- Peningkatan akurasi durasi video dan audio.
- Optimalisasi penggabungan audio.
- Penyempurnaan Render Report.
- Informasi penggunaan cache dan performa rendering.
- Diagnostik kompatibilitas hardware acceleration.

## 🖥️ UI & User Experience

- Penyempurnaan tampilan Inspector.
- Layout Playback yang lebih rapi dan presisi.
- Penyeragaman ukuran input dan dropdown.
- Penyempurnaan Clip Timing.
- Perbaikan layout Shape Mask.
- Penyempurnaan kontrol Transform.
- Peningkatan pengelolaan track Adjustment dan Filter.
- Penyempurnaan navigasi timeline.
- Peningkatan kompatibilitas proyek versi sebelumnya.
- Berbagai perbaikan bug, stabilitas, dan responsivitas aplikasi.

## 📊 Performance Benchmark

Pengujian pada AMD Ryzen 7 5700X, RAM 32 GB, dan NVIDIA RTX 3060 Ti 8 GB:

- Resolusi: Full HD 1920 × 1080.
- Output: 60 FPS.
- Video bitrate: sekitar 10 Mbps.
- Reusable Cycle: hingga 762,8 FPS aktual.
- Encoding dengan Color Grading dan cache aktif: rata-rata 615,4 FPS aktual.
- Render video berdurasi 41 menit menggunakan Cycle Reuse: sekitar 11 detik pada konfigurasi yang kompatibel.

*Kecepatan render bergantung pada hardware, konfigurasi proyek, efek yang digunakan, dan kondisi cache.*

**Faster Rendering • Advanced Editing • Professional Visual Control**

Update ke v2.5.75 untuk mendapatkan seluruh peningkatan fitur, performa, dan stabilitas terbaru.
