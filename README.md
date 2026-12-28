# botlulus

Ide: Bot ini adalah pembuatan server untuk mencari kalau ada yang membuang sampah sembarangan.

1. Deteksi Otomatis via Kamera/CCTV: Memantau area publik secara *real-time* untuk mendeteksi tindakan membuang sampah sembarangan menggunakan teknologi *Computer Vision*.
2. Notifikasi & Peringatan Instan: Mengirimkan laporan otomatis beserta bukti tangkapan layar ke server (seperti Discord atau Telegram) saat pelanggaran terdeteksi.
3. Pencatatan Lokasi & Waktu: Menyimpan data waktu kejadian, titik koordinat/lokasi kamera, dan tingkat pelanggaran ke dalam basis data server.
4. Dashboard Pemantauan: Menyediakan tampilan ringkasan untuk melihat area mana yang paling sering terjadi pelanggaran kebersihan.

Tools:
1. Bahasa Pemrograman: Python
2. Computer Vision & AI: OpenCV, YOLOv8 (deteksi objek & tindakan membuang sampah)
3. Integrasi Bot: Discord.py / Python-Telegram-Bot
4. Database: SQLite / PostgreSQL (menyimpan log waktu, lokasi kamera, dan bukti gambar)
5. Dashboard: Streamlit atau Flask

Commands:
1. `/start` — Memulai bot dan menampilkan panduan penggunaan.
2. `/status` — Mengecek status koneksi kamera/CCTV yang sedang aktif memantau.
3. `/laporan` — Menampilkan ringkasan pelanggaran terbaru beserta bukti tangkapan layar.
4. `/lokasi` — Melihat daftar titik lokasi kamera dan area dengan pelanggaran terbanyak.
5. `/alert [on/off]` — Mengaktifkan atau menonaktifkan notifikasi peringatan instan ke server.
