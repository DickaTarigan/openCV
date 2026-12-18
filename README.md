# Sistem Presensi Wajah Otomatis (OpenCV + Gradio)

Prototipe sistem absensi mahasiswa berbasis pengenalan wajah yang dijalankan di lingkungan **Jupyter Notebook** menggunakan **Python**, **OpenCV (Haar Cascade + LBPH)**, dan antarmuka web interaktif **Gradio**.

## Fitur Utama
- **Face Detection (Haar Cascade):** Mendeteksi posisi wajah secara cepat dan lokal tanpa memerlukan unduhan model eksternal.
- **Face Recognition (LBPH):** Mengenali identitas wajah berdasarkan histogram tekstur lokal (*Local Binary Patterns Histograms*) menggunakan `cv2.face`.
- **Visualisasi Border & Label:** Menampilkan kotak *border* bersudut beserta label nama, skor jarak LBPH, dan kode warna status (biru saat deteksi, hijau saat dikenali, merah saat *Unknown*).
- **Pendaftaran Wajah (*Enrollment*) Fleksibel:** Mendukung pengambilan foto langsung dari webcam (*cekrek*) maupun penambahan foto manual ke folder `dataset/`.
- **Log Kehadiran Otomatis:** Mencatat waktu, ID/NIM, nama, dan skor LBPH ke berkas CSV (`data_wajah/riwayat_absensi.csv`) dengan jeda pencatatan (*cooldown*) 60 detik per orang.

## Teknologi yang Digunakan
- **Python 3**
- **OpenCV (`opencv-contrib-python` 5.1.0):** Haar Cascade Classifier & LBPH Face Recognizer
- **NumPy:** Pengolahan array citra
- **Gradio:** Antarmuka web 2 tab (*Cekrek Enroll & Dataset* dan *Face Recognition*)

## Struktur Direktori
~~~text
proyek_absensi/
├── absensi_opencv.ipynb        # Notebook utama (Setup, Inti Haar+LBPH, UI Gradio)
├── dataset/                    # Foto wajah mentah per mahasiswa (format: ID_Nama/)
│   └── 101_Budi/
│       └── cekrek_20261218.jpg
├── data_wajah/                 # Hasil pelatihan & log absensi
│   ├── lbph_model.yml          # Model LBPH terlatih
│   ├── label_map.json          # Pemetaan label ke ID & Nama
│   └── riwayat_absensi.csv     # Catatan kehadiran otomatis
└── README.md
~~~

## Instalasi
Pasang dependensi yang dibutuhkan melalui terminal atau sel Jupyter:
~~~bash
pip install opencv-contrib-python numpy gradio
~~~
*(Jika sebelumnya terpasang `opencv-python` biasa dan muncul error `cv2.face`, jalankan `pip uninstall -y opencv-python` lalu pasang ulang `opencv-contrib-python` dan restart kernel).*

## Cara Penggunaan

### 1. Menjalankan Sistem di Jupyter Notebook
1. Buka berkas `absensi_opencv.ipynb` di Jupyter Notebook / JupyterLab.
2. Jalankan sel secara berurutan dari atas ke bawah:
   - **Sel 1 (Setup):** Membuat folder `dataset/` dan `data_wajah/` serta mengecek versi paket.
   - **Sel 2 (Inti Haar Cascade + LBPH):** Memuat detektor wajah, fungsi *border*, dan model LBPH. Pastikan muncul pesan `Model dan fungsi berhasil dimuat!`.
   - **Sel 3 (UI Gradio):** Menjalankan antarmuka web.
3. Setelah Sel 3 berjalan, buka tautan lokal atau tautan publik `https://xxxx.gradio.live` yang muncul di output (disarankan buka di tab baru agar akses kamera tidak terblokir), lalu klik **Allow / Izinkan** saat browser meminta izin kamera.

### 2. Mendaftarkan Wajah Mahasiswa (Tab 1: Cekrek Enroll & Dataset)
**Cara A — Langsung lewat Webcam:**
1. Buka tab **1. Cekrek Enroll & Dataset**.
2. Isi kolom **ID / NIM** (contoh: `2026001`) dan **Nama** (contoh: `Budi Santoso`).
3. Ambil foto wajah melalui komponen **Kamera Cekrek** (pastikan hanya ada 1 wajah dan pencahayaan cukup).
4. Klik tombol **Deteksi & Simpan**.
5. Jika berhasil, gambar hasil deteksi dengan kotak **border biru** akan muncul, foto mentah tersimpan di `dataset/ID_Nama/`, dan model LBPH otomatis dilatih ulang. *(Disarankan mengambil 3–5 foto per orang dengan sedikit variasi ekspresi/sudut agar pengenalan lebih akurat).*

**Cara B — Menambah Foto Secara Manual:**
1. Buat folder baru di dalam `dataset/` dengan format `ID_Nama` (contoh: `dataset/2026002_Siti/`).
2. Unggah satu atau beberapa foto wajah (`.jpg`, `.jpeg`, atau `.png`) ke dalam folder tersebut.
3. Kembali ke **Tab 1** di Gradio, lalu klik tombol **Sinkron Ulang Folder dataset/ (Foto Manual)** untuk melatih ulang model LBPH.

### 3. Melakukan Presensi Wajah (Tab 2: Face Recognition)
1. Pindah ke tab **2. Face Recognition**.
2. Aktifkan kamera pada kolom **Kamera**.
3. Arahkan wajah ke kamera:
   - Jika *streaming* berjalan otomatis, hasil deteksi akan langsung muncul di panel **Hasil Deteksi & Border**.
   - Jika *streaming* tertahan oleh browser, jepret/ambil foto lalu klik tombol **Jepret & Kenali Wajah**.
4. Perhatikan warna *border* dan keterangan pada **Log Kehadiran**:
   - **Border Hijau (`Nama (skor)`):** Wajah dikenali (skor $\le 85.0$) dan status kehadiran otomatis tercatat.
   - **Border Merah (`Unknown (skor)`):** Wajah tidak dikenali (skor $> 85.0$).

### 4. Melihat Rekap Data Kehadiran
Buka berkas `data_wajah/riwayat_absensi.csv` untuk melihat atau mengunduh daftar presensi. Format data yang tersimpan meliputi:
- `waktu` (tanggal dan jam presensi)
- `user_id` (ID / NIM mahasiswa)
- `nama` (nama mahasiswa)
- `skor_lbph` (nilai jarak kemiripan saat dikenali)

## Parameter Awal LBPH
| Parameter | Nilai | Keterangan |
| :--- | :--- | :--- |
| Ukuran citra wajah | $200 \times 200$ px | Citra *grayscale* + *histogram equalization* |
| `scaleFactor` Haar | `1.1` | Faktor skala deteksi multi-ukuran |
| `THRESHOLD_LBPH` | `85.0` | Batas jarak maksimum (semakin kecil = semakin mirip) |
| Cooldown absen | `60` detik | Mencegah duplikasi pencatatan dalam waktu singkat |

> **Catatan:** Pada algoritma LBPH, skor yang ditampilkan adalah **nilai jarak (*distance*)**, bukan persentase kemiripan. Skor lebih kecil dari `85.0` (misalnya `40–75`) menandakan kecocokan tinggi, sedangkan skor di atas `85.0` ditandai sebagai `Unknown`.
