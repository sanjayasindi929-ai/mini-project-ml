# Titanic Survival Prediction — Mini Project ML

Proyek mini *machine learning* untuk memprediksi keselamatan penumpang Titanic menggunakan data penumpang, alur *preprocessing* dan *feature engineering*, model tersimpan berformat `.joblib`, serta aplikasi web interaktif dengan Streamlit.

## Struktur Repositori

- `p12_2401100058_sindisanjaya.ipynb` — *Notebook* proses analisis data, rekayasa fitur, pelatihan, dan evaluasi model.
- `model_titanic (1).joblib` — *Pipeline* / model terlatih yang disimpan menggunakan `joblib`.
- `app_streamlit (1).py` — Aplikasi web berbasis Streamlit untuk melakukan prediksi secara interaktif.

## Instalasi Dependensi

Pastikan Python sudah terpasang, lalu instal *library* utama yang dibutuhkan:

```bash
pip install streamlit pandas scikit-learn joblib
