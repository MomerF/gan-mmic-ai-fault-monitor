# Ultra-Low-Power AI-Based Fault Monitor for GaN HEMT MMIC UAV Electronics

End-to-end **VLSI Testing & TinyML** pipeline for chip-level **Stuck-at-0 (SA0) and Stuck-at-1 (SA1)** fault detection, classification, and sub-block localization in **GaN HEMT MMIC** RF payloads deployed on UAV platforms.

![GaN HEMT MMIC ML Comparison](mmic_ml_comparison.png)

---

## System Architecture

1. **RTL Fault Injection & Dataset Generation (Icarus Verilog):**
   - Behavioral Verilog RTL model of 6 GaN HEMT MMIC sub-blocks (Input Match, LNA, PA, Bias Circuit, T/R Switch, Power Detector) with **11 internal fault-injection nets**.
   - Systematic SA0/SA1 fault injection via Verilog `force`/`release` generating a balanced **2,208-sample dataset** (`23 classes × 96 samples/class`).
2. **Three-Tier Hierarchical AI Classification (`mmic_fault_ml.py`):**
   - **Tier 1 — Binary Fault Detection (Random Forest):** `89.1%` accuracy, **`94.3%` F1-score**, **zero false negatives** (`90.7%` 5-fold CV F1).
   - **Tier 2 — Fault Type Classification (RBF SVM):** Classifies `FAULT_FREE` / `SA0` / `SA1` (`70.5%` F1-score).
   - **Tier 3 — Sub-Block Fault Localization (1D-CNN):** **`81.9%` accuracy** across 7 functional sub-block groups (`G_INPUT`, `G_BIAS`, `G_TXEN`, `G_RXEN`, `G_SWCTRL`, `G_FREE`).
3. **Ultra-Low-Power TinyML Deployment (Arduino Nano 33 BLE Sense / nRF52840):**
   - Quantized to **TFLite INT8** (`mmic_fault_cnn_int8.tflite`) — **81.4 KB** (8% of 1 MB flash; 80% size reduction from FP32).
   - Duty-cycled operation (`100 ms` active @ `3.5 mA` every `5 s`, `15 µA` deep sleep) yields **`85 µA` average current** and **`0.12 mW` average power** (~98 days on a 200 mAh LiPo cell).

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `mmic_fault_ml.py` | Full training, evaluation, 1D-CNN TFLite FP32/INT8 quantization, and C-header export pipeline |
| `mmic_fault_dataset.csv` | 2,208-sample labeled SA0/SA1 fault dataset (19 columns, 23 classes) |
| `mmic_fault_cnn_int8.tflite` | Quantized INT8 TensorFlow Lite model for microcontroller inference |
| `mmic_fault_model.h` | C byte-array header for TFLite Micro deployment on Arduino Nano 33 BLE Sense |
| `mmic_scaler_params.h` | Feature standardization mean/scale constants for on-device preprocessing |
| `mmic_ml_comparison.png` | Confusion matrices, training curves, feature importance, and class distribution |

---

## Quick Start

```bash
pip install numpy pandas scikit-learn tensorflow matplotlib seaborn
python mmic_fault_ml.py
```

*Course: VLSI Testing and Testability (`MLVS205A`), M.Tech VLSI Design & Embedded Systems, DSCE Bengaluru.*
