# Proyek-Akhir-PSD---Klasifikasi-Suara-Kucing-dan-Anjing-dengan-Convolutional-Neural-Network-CNN-
Proyek ini mengklasifikasikan suara hewan (kucing dan anjing) menggunakan Convolutional Neural Network (CNN). Audio .wav diproses menjadi fitur seperti MFCC dan spectrogram (STFT), lalu dilatih dengan split data train/test untuk memprediksi label suara kucing atau anjing.

## Deskripsi
Proyek klasifikasi audio untuk membedakan suara **kucing** dan **anjing** menggunakan **Convolutional Neural Network (CNN)**.

## Dataset
- Format audio: `.wav`
- Kelas: `cat` dan `dog`

## Proses
1. Preprocessing audio (cleaning & validasi file)
2. Ekstraksi fitur (MFCC / FFT)
3. Konversi ke spectrogram (STFT)
4. Training CNN
5. Evaluasi akurasi

## Tools
- Python
- Librosa
- Numpy / Pandas
- Matplotlib
- TensorFlow / Keras

## Output
- Model klasifikasi suara (cat/dog)
- Grafik akurasi training & validasi
- Visualisasi spectrogram
