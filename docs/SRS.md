# SRS — Software Requirements Specification (AI)

> Repo: **ai/** — Smart Greenhouse + Marketplace.
> Referensi induk: `shared/PRD.md`, `shared/data-contracts.md`, `shared/Architecture.md`.

---

## 1. Pendahuluan

### 1.1 Tujuan
Mendefinisikan kebutuhan untuk dua model AI:
1. **Model Regresi Irigasi** — memprediksi kebutuhan air (durasi/volume) dari data lingkungan.
2. **Model Computer Vision** — mengklasifikasikan kematangan & kesehatan tanaman dari citra.

Serta notebook dokumentasi (syarat wajib bootcamp AI) dan integrasi model ke backend (AI Inference Service).

### 1.2 Ruang Lingkup
- Pengembangan, pelatihan, evaluasi kedua model (di notebook).
- Ekspor model terlatih (`.pkl`, `.h5`/TFLite) untuk di-serve backend.
- **Model dilatih sendiri oleh tim** (bukan hanya memanggil API pihak ketiga).

### 1.3 Definisi
Lihat `shared/glossary.md`.

---

## 2. Deskripsi Umum

### 2.1 Perspektif Produk
AI adalah "otak" pengambilan keputusan: menentukan kebutuhan irigasi & menilai kualitas panen. Output dikonsumsi backend untuk aktuasi & pengisian `health_score`.

### 2.2 Karakteristik Data
- **Regresi:** data tabular (suhu, kelembapan udara, kelembapan tanah, intensitas cahaya, dsb).
- **Vision:** citra tanaman (cabai) dari ESP32-CAM saat produksi; dataset publik saat pelatihan.

### 2.3 Batasan
- Timeline ~10 hari → utamakan model yang cepat dilatih & divalidasi.
- Wajib: dataset nyata, feature engineering, evaluasi metrik (syarat bootcamp).
- Tidak boleh copy-paste notebook publik mentah.

---

## 3. Kebutuhan Fungsional

### 3.1 Model Regresi Irigasi
| ID | Kebutuhan | Prioritas |
|----|-----------|-----------|
| AI-FR-01 | Melakukan EDA pada dataset irigasi/pertanian. | Wajib |
| AI-FR-02 | Melakukan data preparation (cleaning, scaling). | Wajib |
| AI-FR-03 | Melakukan feature engineering (mis. suhu×kelembapan udara, kelembapan tanah×intensitas cahaya, waktu hari). | Wajib |
| AI-FR-04 | Melatih model regresi (baseline Linear → Random Forest). | Wajib |
| AI-FR-05 | Mengevaluasi dengan MSE, RMSE, R². | Wajib |
| AI-FR-06 | Mengekspor model terlatih (joblib/pickle). | Wajib |
| AI-FR-07 | Menyediakan fungsi prediksi: input fitur lingkungan → output durasi irigasi (detik). | Wajib |

### 3.2 Model Computer Vision
| ID | Kebutuhan | Prioritas |
|----|-----------|-----------|
| AI-FR-08 | Melakukan EDA citra (distribusi kelas, contoh visual). | Wajib |
| AI-FR-09 | Data preparation: resize 224×224, normalisasi, split. | Wajib |
| AI-FR-10 | Augmentasi data (rotasi, flip, brightness). | Wajib |
| AI-FR-11 | Melatih model transfer learning (MobileNetV2) untuk klasifikasi. | Wajib |
| AI-FR-12 | Mengevaluasi: Accuracy, Precision, Recall, F1, confusion matrix. | Wajib |
| AI-FR-13 | Mengekspor model (.h5 / TFLite). | Wajib |
| AI-FR-14 | Menyediakan fungsi prediksi: input citra → ripeness_class, disease_class, confidence. | Wajib |
| AI-FR-15 | (Opsional) Bandingkan dengan Roboflow API sebagai pelengkap. | Opsional |

### 3.3 Integrasi (AI Inference Service)
| ID | Kebutuhan | Prioritas |
|----|-----------|-----------|
| AI-FR-16 | Model di-load di backend FastAPI (in-process). | Wajib |
| AI-FR-17 | Endpoint `/predict/irrigation` sesuai `data-contracts.md §4.3`. | Wajib |
| AI-FR-18 | Endpoint `/predict/vision` sesuai `data-contracts.md §4.5`. | Wajib |
| AI-FR-19 | Menyediakan formula `health_score` (data-contracts §5) untuk backend. | Wajib |

### 3.4 Dokumentasi
| ID | Kebutuhan | Prioritas |
|----|-----------|-----------|
| AI-FR-20 | Notebook lengkap: EDA → prep → FE → modeling → evaluasi, dengan narasi. | Wajib |
| AI-FR-21 | Notebook dapat di-demo saat presentasi + video demo. | Wajib |

---

## 4. Kebutuhan Non-Fungsional

| ID | Kebutuhan |
|----|-----------|
| AI-NFR-01 | **Reproducibility:** set random seed; notebook bisa dijalankan ulang. |
| AI-NFR-02 | **Latensi inferensi:** prediksi < 2 detik per request (agar closed-loop responsif). |
| AI-NFR-03 | **Ukuran model:** vision cukup ringan (MobileNet/TFLite) agar cepat dimuat di backend. |
| AI-NFR-04 | **Orisinalitas:** kode ditulis/dimodifikasi sendiri, dataset publik hanya sumber data. |
| AI-NFR-05 | **Maintainability:** pipeline modular (fungsi terpisah untuk load, preprocess, train, eval). |

---

## 5. Dataset

### 5.1 Regresi Irigasi
| Dataset | Tautan |
|---------|--------|
| Intelligent Irrigation System (utama) | https://www.kaggle.com/datasets/harshilpatel355/autoirrigationdata |
| Crop Recommendation | https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset |
| Predicting Watering the Plants | https://www.kaggle.com/datasets/nelakurthisudheer/dataset-for-predicting-watering-the-plants |
| Smart Farming Sensor Data | https://www.kaggle.com/datasets/atharvasoundankar/smart-farming-sensor-data-for-yield-prediction |
| Smart Agriculture Dataset | https://www.kaggle.com/datasets/chaitanyagopidesi/smart-agriculture-dataset |

> **Catatan revisi sensor:** Set sensor final proyek adalah suhu, kelembapan udara (DHT11), kelembapan tanah (Capacitive Soil Moisture Sensor v1.2), dan intensitas cahaya (BH1750) — **tanpa** tekanan udara maupun kadar gas. Dataset publik di atas umumnya menyediakan kolom tekanan/gas yang **tidak dipakai**; prioritaskan dataset yang punya kolom soil moisture & light/solar radiation (mis. "Smart Farming Sensor Data", "Smart Agriculture Dataset"), dan buang/abaikan kolom yang tidak relevan (pressure, gas) saat data preparation (AI-T06).

### 5.2 Computer Vision
| Dataset / Model | Tautan |
|-----------------|--------|
| PlantVillage (penyakit daun, dilatih sendiri) | https://www.kaggle.com/datasets/emmarex/plantdisease |
| Fruits Ripeness Classification | https://www.kaggle.com/datasets/asadullahprl/fruits-ripeness-classification-dataset |
| Fruit Ripeness (Roboflow, pelengkap API) | https://universe.roboflow.com/fruitectives-team/fruit-ripeness-unjex |

> **Catatan cabai:** Jika dataset kematangan cabai spesifik terbatas, gunakan dataset kematangan buah umum sebagai proxy + PlantVillage (kelas cabai/pepper tersedia) untuk penyakit. Sesuaikan kelas saat implementasi.

---

## 6. Kriteria Penerimaan

- [ ] Notebook regresi lengkap dengan evaluasi MSE/RMSE/R².
- [ ] Notebook vision lengkap dengan Accuracy/F1/confusion matrix.
- [ ] Kedua model diekspor & dapat di-load backend.
- [ ] Fungsi prediksi mengembalikan output sesuai kontrak data.
- [ ] Formula `health_score` terdefinisi & konsisten dengan backend.

---

## 7. Ketertelusuran ke Rubrik AI

| Kebutuhan | Kriteria Rubrik |
|-----------|-----------------|
| AI-FR-01..05, 08..12 | Implementasi AI & Teknikal (20%), Pemahaman masalah (20%) |
| Model dilatih sendiri (AI-NFR-04) | Kreativitas metodologi (15%) |
| health_score → transparansi | Kebaruan & dampak sosial/bisnis (15%) |
| Notebook + demo | Pitching & Teamwork (15%), Kesesuaian output (15%) |
