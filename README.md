# UTS_DEEPLEARNING

Klasifikasi Digit Tulisan Tangan dengan CNN dan Transfer Learning :
Proyek ini mendemonstrasikan dan membandingkan dua pendekatan Deep Learning untuk klasifikasi citra digit tulisan tangan:
A. Model A: Membangun Convolutional Neural Network (CNN) sederhana dari nol (scratch).
B. Model B: Menggunakan teknik Transfer Learning dengan arsitektur MobileNetV2 yang telah dilatih sebelumnya (pre-trained).
Kedua model dilatih menggunakan dataset MNIST dan kemudian dievaluasi kinerjanya pada data digit tulisan tangan kustom yang dibuat sendiri untuk menguji kemampuan generalisasi model pada data dunia nyata.

Daftar Isi :
-Prasyarat
-Instalasi
-Cara Menjalankan
-Struktur Proyek
-Hasil dan Analisis Singkat

1. Prasyarat
Proyek ini ditulis dalam Python menggunakan Jupyter Notebook. Pustaka utama yang digunakan adalah:
-TensorFlow / Keras
-NumPy
-Matplotlib
-OpenCV (cv2)
Proyek ini dirancang untuk berjalan optimal di Google Colab, terutama karena adanya fitur unggah file interaktif untuk data kustom.

2.Instalasi
Jika Anda menjalankannya di lingkungan lokal, pastikan Anda telah menginstal dependensi yang diperlukan: pip install tensorflow numpy matplotlib opencv-python

3. Cara Menjalankan

Menggunakan Google Colab (Direkomendasikan)
-Buka Google Colab.
-Pilih tab GitHub dan masukkan URL repositori ini.
-Pilih file UTS_Benaya.ipynb untuk membukanya.
-Pastikan runtime diatur ke GPU untuk pelatihan yang lebih cepat:
-Pergi ke menu Runtime > Change runtime type.
-Pilih T4 GPU (atau GPU lain yang tersedia) pada Hardware accelerator.
-Jalankan sel-sel notebook secara berurutan dari atas ke bawah.
Penting: Pada bagian "UPLOAD 30 GAMBAR TULISAN TANGAN ANDA", notebook akan meminta Anda untuk mengunggah file gambar. Siapkan 30 gambar digit tulisan tangan Anda (format .jpeg disarankan) dan ikuti instruksi di layar untuk mengunggahnya.

4. Struktur Proyek
- UTS_Benaya.ipynb: Notebook utama berisi seluruh kode pelatihan, evaluasi, dan visualisasi.
- README.md: Dokumen ini, berisi informasi dan panduan penggunaan proyek.

5. Hasil dan Analisis Singkat
Berdasarkan eksperimen, Model A (CNN dari nol) cenderung memberikan hasil yang jauh lebih baik dan stabil untuk kasus dataset MNIST yang sederhana ini dibandingkan Model B (Transfer Learning MobileNetV2).
- Model A mencapai akurasi validasi ~99% dan mampu mengenali digit tulisan tangan kustom dengan sangat baik (akurasi 100% pada percobaan).
- Model B, meskipun menggunakan arsitektur canggih, kurang optimal untuk data beresolusi rendah dan sederhana seperti MNIST, dengan akurasi validasi sekitar ~64% dan kesulitan mengenali beberapa digit kustom (akurasi ~33%).
Hal ini menunjukkan bahwa untuk tugas yang spesifik dan sederhana, model yang lebih kecil dan terfokus seringkali lebih efektif daripada model besar yang kompleks.
