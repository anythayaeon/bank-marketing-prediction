# Bank Marketing: Prediksi Nasabah Deposito Berjangka

Model machine learning untuk memprediksi nasabah yang akan membuka deposito berjangka, supaya tim telemarketing bank bisa menelepon nasabah yang tepat.

## Masalah Bisnis
Bank Portugal menelepon puluhan ribu nasabah untuk menawarkan deposito, tapi hanya ±12% yang bersedia. Sebagian besar telepon terbuang. Tujuan proyek ini adalah memprioritaskan nasabah yang paling berpeluang bilang "ya".

## Dataset
- Sumber: UCI Machine Learning Repository, Bank Marketing (Moro et al., 2014)
- 45.211 nasabah, 16 fitur, target: ambil deposito (yes/no)
- Data timpang: ±88% "no", ±12% "yes"
- Kolom `duration` dibuang karena baru diketahui setelah telepon selesai (data leakage)

## Insight Utama (EDA)
1. Mahasiswa (±29%) dan pensiunan (±23%) paling sering ambil deposito, sedangkan blue-collar paling rendah (±7%).
2. Pendidikan tertiary punya tingkat ambil deposito tertinggi (±15%), hampir 2× lipat primary (±9%).
3. Usia membentuk pola U: usia 60+ (±40%) dan 18–25 (±24%) jauh di atas usia 26–60 (±10%).

## Model & Hasil
| Model | ROC-AUC | Recall (yes) | Precision (yes) |
|---|---|---|---|
| Logistic Regression | 0.77 | 0.62 | 0.27 |
| Random Forest (threshold 0.5) | 0.79 | 0.41 | 0.48 |
| Random Forest (threshold 0.25) | 0.79 | 0.67 | 0.30 |

Dengan threshold 0.25, model menemukan 706 dari 1.058 calon nasabah (sebelumnya 432) dengan menelepon hanya 26% nasabah. Tingkat sukses per telepon ±30%, atau 2,5× lebih efisien dibanding menelepon acak.

## Rekomendasi untuk Bank
- Prioritaskan segmen mahasiswa, pensiunan, dan pendidikan tinggi.
- Gunakan skor model untuk mengurutkan daftar telepon.
- Sesuaikan threshold dengan kapasitas call center dan biaya per telepon.

## Struktur Repo
- `notebooks/01_eda.ipynb`: eksplorasi data dan insight
- `notebooks/02_modeling.ipynb`: preprocessing, model, dan threshold tuning
- `requirements.txt`: daftar library

## Cara Menjalankan
1. Clone repo ini
2. Buat virtual env, lalu jalankan `pip install -r requirements.txt`
3. Jalankan notebook secara berurutan

## Tentang Saya
Anindya Athaya Priyanti, mahasiswa Data Science semester 5.
[LinkedIn](https://www.linkedin.com/in/anindya-athaya)