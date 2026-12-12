# Prediksi Nilai Akhir Siswa — Tugas Besar Machine Learning (Part 3)

- **Nama:** Muhammad Daihan Harruwansyah
- **NPM:** 202343501436
- **Program Studi:** Teknik Informatika - Universitas Indraprasta PGRI
- **Link Google Colab:** https://colab.research.google.com/drive/1Ps-2v6FaaIlHDA3cTmg5DcLQznLQEK6p?usp=sharing

---

## Deskripsi Singkat
Aplikasi web untuk memprediksi nilai akhir siswa (`Exam_Score`, rentang 0–100) berdasarkan 19 fitur dari dataset *Student Performance Factors* menggunakan model terbaik Part 2 (**Ridge Regression `alpha=1`**).

Model sudah disertakan langsung ke dalam source code dalam dua format:
- `models/ridge_model.pkl` (`scikit-learn` Pipeline)
- `models/ridge_model.pth` (PyTorch Linear Model)

## Stack Teknologi
- **Backend:** FastAPI + Uvicorn + Pydantic
- **Frontend:** Vue.js 3 + Tailwind CSS
- **Machine Learning:** `scikit-learn`, `PyTorch`, `pandas`, `numpy`, `joblib`

## Cara Menjalankan Aplikasi

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Jalankan server:
   ```bash
   uvicorn backend.main:app --reload --port 8000
   ```
3. Buka browser dan akses:
   - Aplikasi Web (UI): `http://127.0.0.1:8000/`
   - Dokumentasi API (Swagger): `http://127.0.0.1:8000/docs`

4. (Opsional) Jalankan pengujian otomatis:
   ```bash
   python -m pytest -v
   ```
