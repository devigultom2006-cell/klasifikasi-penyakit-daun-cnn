# Klasifikasi Penyakit Daun Tanaman Menggunakan CNN

## Deskripsi Proyek
Proyek ini bertujuan untuk mengklasifikasikan penyakit pada daun tanaman tomat, kentang, dan jagung menggunakan metode Deep Learning dengan algoritma Convolutional Neural Network (CNN).

## Identitas Mahasiswa
- Nama: Devi Saurina S.Gultom
- NIM: 2502050094
- Kampus: Universitas HKBP Nommensen Pematangsiantar


## Dataset
Dataset yang digunakan adalah PlantVillage yang diperoleh dari Kaggle.

- Jumlah gambar: 24.164
- Jumlah kategori: 17 kelas
- Objek penelitian: Daun tomat, kentang, dan jagung.

## Metode dan Algoritma
- Jenis pembelajaran: Supervised Learning
- Metode: Deep Learning
- Algoritma: Convolutional Neural Network (CNN)
- Ukuran gambar: 128 x 128 piksel
- Pembagian data: 80% training dan 20% testing
- Epoch: 10

## Hasil Pengujian
Akurasi model pada data testing sebesar **89,57%** dengan loss sebesar **0,2978**.

## Contoh Hasil Prediksi

| Tanaman | Hasil Prediksi | Kepercayaan Model |
|---|---|---|
| Tomat | Septoria Leaf Spot | 99,74% |
| Kentang | Early Blight | 100% |
| Jagung | Common Rust | 100% |

Ketiga contoh prediksi tersebut berhasil sesuai dengan label sebenarnya.

## Tools yang Digunakan
- Python
- Google Colab
- Kaggle
- TensorFlow dan Keras
- Gradio
- GitHub

## Aplikasi Prediksi
Aplikasi digunakan untuk mengunggah gambar daun dan mendapatkan hasil klasifikasi penyakit menggunakan model CNN.

## Kesimpulan
Model CNN berhasil digunakan untuk mengklasifikasikan penyakit daun tanaman tomat, kentang, dan jagung dengan akurasi pengujian sebesar 89,57%.


## Link Aplikasi Prediksi

Aplikasi klasifikasi penyakit daun tanaman dapat dicoba melalui link berikut:

https://d548805f0ce93f54ce.gradio.live/
