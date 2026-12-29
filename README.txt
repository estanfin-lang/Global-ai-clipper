GLOBAL AI CLIPPER — Prototype 0.1

ISI:
- index.html: aplikasi utama
- manifest.webmanifest: metadata PWA
- sw.js: cache offline dasar

CARA PALING MUDAH DI ANDROID:
1. Ekstrak ZIP.
2. Upload tiga file ke repository GitHub baru bernama global-ai-clipper.
3. Di GitHub buka Settings > Pages.
4. Pada Build and deployment pilih Deploy from a branch.
5. Pilih branch main dan folder /(root), lalu Save.
6. Tunggu URL GitHub Pages muncul.
7. Buka URL tersebut di Chrome Android > menu ⋮ > Add to Home screen / Install app.

CATATAN:
- Fitur clipper merekam rentang yang diputar melalui MediaRecorder; dukungan captureStream berbeda antar browser Android.
- Hasil ekspor prototype berupa WebM, bukan MP4.
- Video Maker membuat video kartu teks/gambar dengan animasi sederhana, bukan AI text-to-video generatif.
- Caption Assistant menggunakan template lokal, bukan model AI.
- File video diproses di browser. Jangan tutup tab atau kunci layar saat ekspor.
- Untuk video besar, RAM HP dan batas browser dapat menyebabkan proses gagal.
- Jangan mengunggah video yang bukan milik Anda atau yang tidak memiliki izin.
