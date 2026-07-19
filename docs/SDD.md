# SDD — System Design Document (AI)

> Repo: **ai/**. Referensi: `shared/Architecture.md`, `shared/data-contracts.md`, `ai/SRS.md`.

---

## 1. Gambaran Desain

Dua pipeline AI independen + lapisan serving yang diintegrasikan ke backend FastAPI.

```
┌──────────────────────────────────────────────────────────────┐
│                    PENGEMBANGAN (Notebook)                    │
│  ┌────────────────────┐        ┌────────────────────────┐    │
│  │ Pipeline Regresi   │        │ Pipeline Vision        │    │
│  │ EDA→Prep→FE→       │        │ EDA→Prep→Augment→      │    │
│  │ Train→Eval→Export  │        │ TransferLearn→Eval→    │    │
│  │ → irrigation.pkl   │        │ Export → vision.h5     │    │
│  └────────────────────┘        └────────────────────────┘    │
└──────────────────────────┬───────────────────────────────────┘
                           │ model artifacts
                           ▼
┌──────────────────────────────────────────────────────────────┐
│          SERVING (di dalam Backend FastAPI @ Railway)         │
│  load model saat startup                                      │
│  ┌────────────────────┐   ┌────────────────────────┐          │
│  │ predict_irrigation │   │ predict_vision         │          │
│  │ (fitur→durasi)     │   │ (citra→kelas+conf)     │          │
│  └────────────────────┘   └────────────────────────┘          │
│  compute_health_score(ripeness, disease) → 0..100             │
└──────────────────────────────────────────────────────────────┘
```

---

## 2. Pipeline Regresi Irigasi

### 2.1 Tahapan
1. **Load & EDA:** distribusi fitur, korelasi, deteksi outlier/missing.
2. **Preparation:** imputasi missing, scaling (StandardScaler).
3. **Feature Engineering:**
   - `temp_humidity_interaction = temperature * humidity`
   - `soil_light_interaction = soil_moisture * light_intensity`
   - `time_of_day` (pagi/siang/sore) one-hot
   - rolling average (jika data time-series)
4. **Modeling:**
   - Baseline: `LinearRegression`
   - Utama: `RandomForestRegressor`
   - (Opsional) hybrid / GradientBoosting
5. **Evaluasi:** MSE, RMSE, R²; plot predicted vs actual.
6. **Export:** `joblib.dump(model, "irrigation_model.pkl")` + simpan scaler.

### 2.2 Kontrak Fungsi
```python
def predict_irrigation(features: dict) -> dict:
    """
    Input : {"temperature":29.5,"humidity":72.3,"soil_moisture":45.0,"light_intensity":850.0,"hour":8}
    Output: {"recommended_duration_sec":180,"confidence":0.87}
    """
```
> Output durasi dipetakan ke command aktuator oleh backend (lihat data-contracts §1.2).

---

## 3. Pipeline Computer Vision

### 3.1 Tahapan
1. **Load & EDA:** jumlah gambar/kelas, contoh visual, cek imbalance.
2. **Preparation:** resize 224×224, normalisasi [0,1], split train/val/test (mis. 70/15/15).
3. **Augmentasi:** rotasi ±20°, horizontal flip, brightness/contrast jitter (ImageDataGenerator / tf.data).
4. **Modeling (Transfer Learning):**
   - Base: `MobileNetV2(weights="imagenet", include_top=False)`
   - Head: GlobalAveragePooling → Dense → Softmax
   - Freeze base awal, lalu fine-tune sebagian layer akhir.
   - **Dua tugas:** dapat dibuat 2 model terpisah (ripeness & disease) atau 1 model multi-output. Rekomendasi: **2 model terpisah** agar sederhana & dataset jelas.
5. **Evaluasi:** Accuracy, Precision, Recall, F1 per kelas, confusion matrix.
6. **Export:** `model.save("vision_model.h5")` atau konversi TFLite untuk ukuran ringan.

### 3.2 Kontrak Fungsi
```python
def predict_vision(image_bytes: bytes) -> dict:
    """
    Input : bytes JPEG
    Output: {"ripeness_class":"ripe","disease_class":"healthy","confidence_score":0.94}
    """
```

### 3.3 Kelas Target (default, cabai)
- **ripeness_class:** `unripe` (hijau), `ripe` (merah), `overripe`.
- **disease_class:** `healthy`, `<penyakit dari PlantVillage untuk pepper/cabai>`.

---

## 4. Lapisan Serving

- Model di-load **sekali saat startup** backend (hindari reload tiap request).
- Modul `ai_service.py` di backend meng-import fungsi `predict_irrigation` & `predict_vision`.
- `compute_health_score` mengikuti formula `data-contracts.md §5`.

```python
def compute_health_score(ripeness: str, disease: str,
                         w1: float = 0.4, w2: float = 0.6) -> float:
    ripeness_map = {"ripe":100,"unripe":60,"overripe":40}
    disease_map  = {"healthy":100}  # selain healthy → 30
    r = ripeness_map.get(ripeness, 60)
    d = disease_map.get(disease, 30)
    return round(w1*r + w2*d, 1)
```

---

## 5. Penanganan Edge Case

| Kondisi | Penanganan |
|---------|------------|
| Citra buram/gelap | confidence rendah → backend tandai "perlu foto ulang". |
| Fitur regresi di luar rentang training | clamp ke rentang wajar; log warning. |
| Model gagal load | backend fallback ke aturan sederhana (mis. threshold suhu/kelembapan) + log. |
| Kelas tidak dikenal | map ke default aman (unripe / diseased). |

---

## 6. Strategi Pengujian

| Level | Uji |
|-------|-----|
| Unit | Fungsi preprocess, compute_health_score dengan input dummy. |
| Model | Metrik pada test set memenuhi ambang minimal (mis. R²>0.7; F1>0.8). |
| Integrasi | Endpoint `/predict/*` dipanggil backend → output sesuai kontrak. |
| Sistem | Citra nyata dari ESP32-CAM → prediksi masuk akal. |

---

## 7. Struktur Folder Repo `ai/`

```
ai/
├── notebooks/
│   ├── 01_irrigation_regression.ipynb
│   └── 02_crop_vision.ipynb
├── src/
│   ├── irrigation/
│   │   ├── preprocess.py
│   │   ├── train.py
│   │   └── predict.py
│   ├── vision/
│   │   ├── preprocess.py
│   │   ├── train.py
│   │   └── predict.py
│   └── health_score.py
├── models/                 # artifacts (.pkl, .h5) — pertimbangkan Git LFS
├── data/                   # dataset (di-.gitignore; sertakan link/README)
├── docs/                   # SRS, SDD, Task, CLAUDE, Architecture
└── README.md
```

---

## 8. Catatan Integrasi ke Backend

- Backend meng-import dari `ai/src/` (atau salin modul + models ke repo backend saat deploy).
- Karena backend & AI sama-sama Python → tidak perlu jembatan antar bahasa.
- Model artifacts (`models/`) harus ikut ter-deploy ke Railway (perhatikan ukuran; TFLite lebih ringan).
