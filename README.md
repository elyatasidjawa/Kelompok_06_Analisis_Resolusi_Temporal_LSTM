# Kelompok 06 — Analisis Pengaruh Resolusi Temporal Data terhadap Akurasi dan Waktu Komputasi LSTM dalam Prediksi Volume Pengisian Kendaraan Listrik

## Deskripsi

Repository ini berisi kode dan dataset yang digunakan dalam penelitian mengenai analisis pengaruh resolusi temporal data terhadap akurasi dan waktu komputasi Long Short-Term Memory (LSTM) dalam prediksi volume pengisian kendaraan listrik.

Penelitian menggunakan dataset UrbanEV dari Shenzhen, Tiongkok, yang mencakup 275 zona pengisian kendaraan listrik pada periode 1 September 2022 hingga 28 Februari 2023.

Eksperimen membandingkan dua resolusi temporal data, yaitu 1 jam dan 5 menit, menggunakan model LSTM dengan optimizer Adam dan Stochastic Gradient Descent (SGD).

Evaluasi dilakukan menggunakan Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), dan waktu pelatihan model.

## Struktur Repository

```text
Kelompok_06_Analisis_Resolusi_Temporal_LSTM/
├── README.md
├── dataset/
│   ├── volume_1_jam.csv
│   └── volume_5_menit.csv
└── kode/
    └── eksperimen_lstm_urbanev.ipynb
```

## Sumber Dataset

Dataset yang digunakan adalah UrbanEV, yaitu dataset permintaan pengisian kendaraan listrik perkotaan yang berasal dari Shenzhen, Tiongkok.

Dataset mencakup data dari 275 zona pengisian kendaraan listrik dengan resolusi temporal 5 menit dan 1 jam.

Sumber dataset:

- [UrbanEV Dataset - Dryad](https://datadryad.org/dataset/doi:10.5061/dryad.np5hqc04z)

## Cara Menjalankan

### 1. Clone repository atau unduh repository ini

```bash
git clone https://github.com/elyatasidjawa/Kelompok_06_Analisis_Resolusi_Temporal_LSTM.git
```

### 2. Buka folder repository menggunakan Visual Studio Code

### 3. Pastikan Python dan ekstensi Jupyter telah terpasang di VS Code

### 4. Install dependensi yang dibutuhkan melalui terminal VS Code:

```bash
python -m pip install numpy pandas matplotlib tensorflow scikit-learn
```

### 5. Buka file notebook berikut:

`kode/eksperimen_lstm_urbanev.ipynb`

### 6. Pilih Python Interpreter atau Kernel yang telah terpasang dependensi, kemudian jalankan setiap cell notebook secara berurutan menggunakan VS Code

### 7. Pastikan dataset tersedia pada direktori sesuai dengan path yang digunakan dalam kode

## Dependensi

| Library | Kegunaan |
|---|---|
| NumPy | Operasi numerik dan pengolahan array |
| Pandas | Pembacaan dan pengolahan dataset |
| Matplotlib | Visualisasi hasil eksperimen |
| TensorFlow | Pembangunan dan pelatihan model LSTM |
| Scikit-learn | Normalisasi data dan evaluasi model |

Library bawaan Python yang digunakan:

- `os`
- `random`
- `time`
- `pathlib`

Library bawaan tersebut tidak memerlukan instalasi tambahan.
