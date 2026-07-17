# CLAUDE.md — Panduan untuk Claude Code (Repo AI)

> Konteks untuk Claude Code saat mengerjakan repo **ai/**.
> Baca juga: `docs/SRS.md`, `docs/SDD.md`, `docs/Architecture.md`, `docs/data-contracts.md`.

---

## Tentang Proyek

**Smart Greenhouse + Marketplace** — Final Project Bootcamp TETI 2026 (AI × IoT × Mobile).
Repo ini = **subsistem AI**: dua model (regresi irigasi + computer vision kematangan/kesehatan) + integrasi ke backend.

**Tanaman fokus:** cabai (dapat berubah — cek `docs/SRS.md §5`).

---

## Peran Repo Ini

- **Model 1 (Regresi):** prediksi durasi irigasi dari data lingkungan → dipakai backend untuk command aktuator.
- **Model 2 (Vision):** klasifikasi kematangan (`unripe/ripe/overripe`) & penyakit (`healthy/diseased`) → dipakai untuk `health_score` di marketplace.
- Menyediakan fungsi prediksi & formula `health_score` untuk backend.

**Backend, IoT, Mobile ada di repo terpisah.**

---

## Stack Teknologi

- **Bahasa:** Python 3.
- **Regresi:** scikit-learn, pandas, numpy, joblib.
- **Vision:** TensorFlow/Keras (MobileNetV2 transfer learning), Pillow.
- **Eval/Viz:** matplotlib, seaborn, scikit-learn metrics.
- **Serving:** fungsi di-import backend FastAPI (Python juga → tanpa jembatan bahasa).
- **Notebook:** Jupyter / Google Colab.

---

## Konvensi Kode

- **Notebook** = dokumentasi utama (syarat wajib). Struktur: EDA → Data Prep → Feature Engineering → Modeling → Evaluasi, dengan **narasi markdown** tiap tahap.
- **Modul `src/`** = kode produksi (fungsi reusable), dipisah dari notebook eksplorasi.
- **Reproducibility:** set `random_state`/`seed` di semua tempat (train_test_split, model, augmentasi).
- **Penamaan:** snake_case (Python standard).
- **Output kontrak:** fungsi prediksi HARUS mengembalikan format persis `docs/data-contracts.md §4`.

---

## Aturan Penting (JANGAN dilanggar)

1. **JANGAN copy-paste notebook publik mentah** — kode ditulis/dimodifikasi sendiri (syarat bootcamp & orisinalitas). Dataset publik boleh, kode tidak.
2. **Wajib ada:** feature engineering (regresi) & augmentasi (vision) — ini dinilai eksplisit.
3. **Wajib evaluasi metrik:** regresi (MSE/RMSE/R²), vision (Accuracy/Precision/Recall/F1/confusion matrix).
4. **Roboflow API** hanya PELENGKAP/pembanding, bukan pengganti model yang dilatih sendiri. Jelaskan eksplisit jika dipakai.
5. **Format output prediksi** harus sesuai kontrak — jangan ubah nama kelas (`unripe/ripe/overripe`, `healthy`).
6. **health_score** dihitung sesuai formula `data-contracts.md §5` (bobot w1=0.4, w2=0.6).

---

## Cara Menjalankan

```bash
pip install -r requirements.txt
# Notebook regresi
jupyter notebook notebooks/01_irrigation_regression.ipynb
# Notebook vision
jupyter notebook notebooks/02_crop_vision.ipynb

# Latih via script
python src/irrigation/train.py
python src/vision/train.py
```

---

## Prioritas Saat Ini

Lihat `docs/Task-Breakdown.md`. Deadline AI **paling awal (21 Juli)**.
1. Regresi dulu (cepat, risiko rendah): AI-T05..12.
2. Vision: AI-T13..20 (jika mepet, ripeness dulu; disease P1).
3. Integrasi + health_score: AI-T22..25.

---

## Ambang Kualitas Model (target minimal)

- Regresi: R² > 0.7 (idealnya > 0.85).
- Vision: F1 > 0.8 per kelas.
- Jika di bawah ambang: utamakan proses & dokumentasi yang benar (rubrik menilai pemahaman, bukan hanya akurasi).

---

## Yang TIDAK Dikerjakan di Repo Ini

- Firmware sensor/aktuator (repo `iot/`).
- UI aplikasi (repo `mobile/`).
- Setup MQTT/deployment Railway (tim backend) — repo ini hanya sediakan model & fungsi prediksi.
