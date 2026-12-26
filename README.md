# Student Risk Prediction

Prediksi dini siswa berisiko gagal/rendah nilainya berdasarkan dataset **UCI Student Performance (`student-mat.csv`, 395 baris, 33 kolom)** menggunakan `01-prediksi-siswa-berisiko.ipynb`.

## Definisi Target
- `at_risk = 1` jika `G3 < 10` (berisiko)
- `at_risk = 0` jika `G3 >= 10` (aman)

## Ringkasan Hasil Metrik
Baseline model: `LogisticRegression` dengan `OneHotEncoder` (`test_size=0.2`, `stratify=y`, `random_state=42`).

| Skenario Fitur | Accuracy | Recall (Kelas 1: Berisiko) | ROC-AUC |
| :--- | :---: | :---: | :---: |
| Dengan `G1` & `G2` | [isi angka] | [isi angka] | [isi angka] |
| Tanpa `G1` & `G2` (deteksi awal) | [isi angka] | [isi angka] | [isi angka] |

## Catatan Data Leakage (`G1` / `G2`)
- `G3` wajib dibuang dari fitur (`X`) karena merupakan target akhir.
- `G1` dan `G2` adalah nilai periode sebelumnya yang berkorelasi kuat dengan `G3`. Memasukkannya membuat metrik terlihat tinggi, tetapi tidak realistis untuk intervensi awal semester saat nilai formatif belum keluar.
- Untuk portofolio yang lebih jujur, laporkan pembanding **dengan** dan **tanpa** `G1`/`G2`, lalu prioritaskan **Recall** kelas `at_risk = 1` agar siswa berisiko tidak terlewat.

## Cara Menjalankan
1. Buka `01-prediksi-siswa-berisiko.ipynb` di Google Colab.
2. Jalankan sel secara berurutan dari pengambilan dataset hingga evaluasi model.
