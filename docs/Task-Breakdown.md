# Task Breakdown — AI

> Repo: **ai/**. Penanggung jawab utama: **Anggota 2 (AI — Model Regresi & Vision)**.
> Timeline AI: Coaching 10, 13, 16 Juli; Final Presentation 21 Juli (paling awal — prioritaskan!).

---

## Legenda: 🔴 P0 wajib · 🟡 P1 penting · 🟢 P2 opsional

---

## Fase 1: Persiapan & Dataset (Hari 1–2)

| ID | Task | Prioritas | Est. | Dependensi |
|----|------|-----------|------|------------|
| AI-T01 | Setup environment (Colab/Jupyter, requirements) | 🔴 P0 | 1j | - |
| AI-T02 | Download & eksplorasi dataset irigasi | 🔴 P0 | 2j | AI-T01 |
| AI-T03 | Download & eksplorasi dataset vision (PlantVillage + ripeness) | 🔴 P0 | 2j | AI-T01 |
| AI-T04 | Tentukan kelas final (ripeness & disease untuk cabai) | 🔴 P0 | 1j | AI-T03 |

## Fase 2: Model Regresi Irigasi (Hari 2–4)

| ID | Task | Prioritas | Est. | Dependensi |
|----|------|-----------|------|------------|
| AI-T05 | EDA dataset irigasi (distribusi, korelasi, outlier) | 🔴 P0 | 3j | AI-T02 |
| AI-T06 | Data preparation (cleaning, scaling) | 🔴 P0 | 2j | AI-T05 |
| AI-T07 | Feature engineering (interaksi, waktu hari) | 🔴 P0 | 2j | AI-T06 |
| AI-T08 | Train baseline Linear Regression | 🔴 P0 | 1j | AI-T07 |
| AI-T09 | Train Random Forest Regressor + tuning | 🔴 P0 | 3j | AI-T08 |
| AI-T10 | Evaluasi (MSE/RMSE/R²) + plot predicted vs actual | 🔴 P0 | 2j | AI-T09 |
| AI-T11 | Export model + scaler (joblib) | 🔴 P0 | 1j | AI-T10 |
| AI-T12 | Tulis fungsi `predict_irrigation` sesuai kontrak | 🔴 P0 | 2j | AI-T11 |

## Fase 3: Model Computer Vision (Hari 4–7)

| ID | Task | Prioritas | Est. | Dependensi |
|----|------|-----------|------|------------|
| AI-T13 | EDA citra (distribusi kelas, contoh visual) | 🔴 P0 | 2j | AI-T03 |
| AI-T14 | Data prep: resize, normalisasi, split | 🔴 P0 | 2j | AI-T13 |
| AI-T15 | Setup augmentasi data | 🔴 P0 | 2j | AI-T14 |
| AI-T16 | Train model ripeness (transfer learning MobileNetV2) | 🔴 P0 | 4j | AI-T15 |
| AI-T17 | Train model disease (transfer learning) | 🟡 P1 | 4j | AI-T15 |
| AI-T18 | Evaluasi kedua model (Accuracy/F1/confusion matrix) | 🔴 P0 | 2j | AI-T16,17 |
| AI-T19 | Export model (.h5 / TFLite) | 🔴 P0 | 1j | AI-T18 |
| AI-T20 | Tulis fungsi `predict_vision` sesuai kontrak | 🔴 P0 | 2j | AI-T19 |
| AI-T21 | (Opsional) Bandingkan dengan Roboflow API | 🟢 P2 | 2j | AI-T20 |

## Fase 4: Integrasi & Health Score (Hari 7–9)

| ID | Task | Prioritas | Est. | Dependensi |
|----|------|-----------|------|------------|
| AI-T22 | Implement `compute_health_score` (kontrak §5) | 🔴 P0 | 1j | AI-T20 |
| AI-T23 | Integrasi model ke backend FastAPI (load saat startup) | 🔴 P0 | 3j | AI-T12,20 |
| AI-T24 | Uji endpoint `/predict/irrigation` & `/predict/vision` | 🔴 P0 | 2j | AI-T23 |
| AI-T25 | Uji dengan citra nyata dari ESP32-CAM (end-to-end) | 🔴 P0 | 2j | AI-T24 |

## Fase 5: Dokumentasi & Finalisasi (Hari 9–11)

| ID | Task | Prioritas | Est. | Dependensi |
|----|------|-----------|------|------------|
| AI-T26 | Rapikan notebook (narasi lengkap EDA→eval) | 🔴 P0 | 3j | semua |
| AI-T27 | Pastikan reproducibility (seed, runtime clean) | 🟡 P1 | 1j | AI-T26 |
| AI-T28 | Rekam video demo notebook | 🔴 P0 | 1j | AI-T26 |
| AI-T29 | Siapkan slide penjelasan model & hasil | 🔴 P0 | 2j | AI-T26 |
| AI-T30 | Rapikan repo + README + link dataset | 🟡 P1 | 1j | semua |

---

## Milestone

| Milestone | Target | Kriteria |
|-----------|--------|----------|
| M1 | Akhir Hari 2 | Dataset siap, kelas ditentukan. |
| M2 | Akhir Hari 4 | Model regresi jadi + evaluasi. |
| M3 | Akhir Hari 7 | Model vision jadi + evaluasi. |
| M4 | Akhir Hari 9 | Integrasi ke backend berfungsi. |
| M5 | Akhir Hari 11 | Notebook final + video + slide. |

---

## Catatan Penting

- **Prioritaskan regresi dulu** (lebih cepat, risiko rendah) agar ada hasil solid lebih awal.
- **Vision** lebih berisiko waktu → jika mepet, cukup 1 model (ripeness) dulu, disease jadi P1.
- **Jangan copy-paste notebook publik** — tulis/modifikasi sendiri (syarat wajib).
- Deadline AI **paling awal (21 Juli)** — jangan tunda.
