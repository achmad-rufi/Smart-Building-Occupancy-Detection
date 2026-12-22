# Smart Building Occupancy Detection (Machine Learning)

Proyek analisis data eksploratif (EDA) dan klasifikasi keberadaan manusia di dalam ruangan (*room occupancy detection*) menggunakan data sensor lingkungan dengan algoritma **Random Forest Classifier**.

---

## Dataset & Fitur

Notebook mengunduh dataset publik **UCI Machine Learning Repository — Occupancy Detection** (`occupancy_data.zip` / `datatraining.txt`) yang memiliki fitur sensor:
* `Temperature` (Suhu ruangan, °C)
* `Humidity` (Kelembapan relatif, %)
* `Light` (Intensitas cahaya, Lux)
* `CO2` (Kadar karbon dioksida, ppm)
* `HumidityRatio` (Rasio kelembapan)
* **Target:** `Occupancy` (`0` = Kosong, `1` = Ada Orang)

---

## Alur Analisis & Pemodelan

1. **Eksplorasi & Visualisasi Data:**
   * *Correlation Heatmap* antar variabel sensor dan `Occupancy`.
   * Plot *time-series* dinamika lonjakan `CO2` terhadap status keberadaan orang.
   * Histogram distribusi (`Temperature`, `CO2`, `Light`) berdasarkan kelas `Occupancy`.
   * *3D Scatter Plot* (`Temperature` × `CO2` × `Light`).
2. **Pelatihan & Evaluasi Model:**
   * Pembagian data latih/uji `80% / 20%` (`random_state=42`).
   * Klasifikasi menggunakan **`RandomForestClassifier(n_estimators=100, random_state=42)`**.
   * Evaluasi memakai `accuracy_score`, *Confusion Matrix*, dan `classification_report`.

---

## Struktur Repositori

```text
Smart-Building-Occupancy-Detection/
├── notebooks/
│   └── smart_building_occupancy_detection.ipynb
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

---

## Cara Menjalankan

```bash
pip install -r requirements.txt
jupyter notebook notebooks/smart_building_occupancy_detection.ipynb
```

> Catatan: Sel pertama notebook mengunduh dataset menggunakan `wget` dan `unzip` (cocok dijalankan langsung di Google Colab atau lingkungan Linux/WSL).

---

## Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE).
