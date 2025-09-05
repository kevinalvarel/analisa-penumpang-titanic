# Analisis Data Penumpang Titanic

## Deskripsi Proyek
Proyek ini bertujuan untuk menganalisis data penumpang Titanic untuk memahami faktor-faktor yang mempengaruhi tingkat kelangsungan hidup (survival rate).

## Dataset
Dataset yang digunakan adalah dataset Titanic yang berisi informasi tentang:
- **PassengerId**: ID unik penumpang
- **Survived**: Status kelangsungan hidup (0 = tidak selamat, 1 = selamat)
- **Pclass**: Kelas tiket (1 = First, 2 = Second, 3 = Third)
- **Name**: Nama penumpang
- **Sex**: Jenis kelamin
- **Age**: Umur
- **SibSp**: Jumlah saudara kandung/pasangan di kapal
- **Parch**: Jumlah orang tua/anak di kapal
- **Ticket**: Nomor tiket
- **Fare**: Tarif tiket
- **Cabin**: Nomor kabin
- **Embarked**: Port embarkasi (C = Cherbourg, Q = Queenstown, S = Southampton)

## Struktur Folder
```
├── data/
│   ├── raw/                    # Data mentah
│   └── cleaned/               # Data yang sudah dibersihkan
├── notebooks/                 # Jupyter notebooks untuk analisis
├── src/                      # Source code Python
├── visualizations/           # Grafik dan visualisasi hasil
└── reports/                  # Laporan analisis
```

## Tujuan Analisis
1. **Exploratory Data Analysis (EDA)**: Memahami karakteristik data
2. **Data Cleaning**: Membersihkan dan mempersiapkan data
3. **Analisis Survival Rate**: Menganalisis faktor-faktor yang mempengaruhi kelangsungan hidup
4. **Visualisasi Data**: Membuat grafik untuk memvisualisasikan temuan
5. **Modeling** (opsional): Membuat model prediksi kelangsungan hidup

## Cara Menjalankan
1. Aktifkan virtual environment: `.venv\Scripts\Activate`
2. Install dependencies: `pip install -r requirements.txt`
3. Jalankan notebook analisis: `jupyter notebook notebooks/`
