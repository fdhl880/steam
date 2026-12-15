# HazeLens v2.0 — Zero-Sensor Smartphone Optical PM₂.₅ & Karhutla Air-Quality Estimator

**Sampoerna Academy IGNITE Innovation: STEAM Competition 2027 (Track B: Engineering Design)**  
**Student:** Fadhil Muhammad Syafiq Lubis (Grade 10)  
**Teacher / Coach:** Putra Laksmana Tanjung

## Overview
HazeLens turns any standard smartphone camera (**Rp 0 extra hardware**, **100% offline on-device**) into a physics-guided optical PM₂.₅ air-quality estimator grounded in:
- **Koschmieder Atmospheric Scattering Law (1924)**
- **He, Sun & Tang Dark Channel Prior & $O(N)$ Edge-Preserving Guided Image Filter** (*IEEE TPAMI*, 2011; 2013)
- **Cloud-Peak Rejection & Cloud-Free Mid-Horizon Dark-Anchor ROI**
- **Malm & Day (2001) / Hänel Tropical Hygroscopic Growth Correction** $f(\text{RH}) = (1 - \text{RH}/100)^{-0.42}$
- **Permen LHK No. P.14/2020** official Indonesian ISPU 5-tier health & school activity advisories

## Verified Benchmark Results (4-Fold Leave-One-Scene-Out CV · 48 Scenes · 3.07M Pixels)
- **MAE:** `88.98` (v1.0) → **`9.61 µg/m³`** (v2.0) — **`-89.2%`** ($t = -14.064, p < 10^{-14}$)
- **RMSE:** `96.60` → **`13.74 µg/m³`** (`-85.8%`)
- **$R^2$:** `-0.255` → **`0.975`**
- **Official Indonesia ISPU 5-Class Accuracy:** `22.9%` → **`91.7%`** (44/48 exact matches)
- **Real Smartphone Field Verification (Coastal Sky, 74% RH, 3.0 km):** v1.0 false alert `73.3 µg/m³` (*Tidak Sehat*) → v2.0 **`9.9 µg/m³`** (*Baik*)

## Native Android APK
Download the compiled native Kotlin + Jetpack Compose APK directly from the web interface (`/downloads/HazeLens-v2.0-Android.apk`, 16.28 MB, Android 8.0+ API 26–35).

## Deploy on Vercel
Static zero-build deployment: import this repository directly into Vercel with Framework Preset = **Other** and Root Directory = `./`.
