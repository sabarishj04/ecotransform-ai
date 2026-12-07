# 🌱 EcoTransform AI — Multimodal Waste-to-Wealth Intelligence Engine

[![Live Demo](https://img.shields.io/badge/Live_Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://ecotransform-ai.onrender.com/)
[![Demo Video](https://img.shields.io/badge/Watch_Demo-Google_Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/18eofKtPhIOnWC-D1X38wZypJy2D1inYF/view?usp=sharing)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Web_App-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Gemini AI](https://img.shields.io/badge/Google-Gemini_Multimodal-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![Impact Model](https://img.shields.io/badge/Impact_Model-CPCB_%7C_TERI_%7C_EPA_WARM-2E7D32?style=for-the-badge)](https://www.epa.gov/warm)

**EcoTransform AI** turns discarded items into circular-economy assets. By fusing multimodal computer vision, OCR packaging analysis, barcode resolution, and Indian + EPA WARM environmental accounting, it classifies items into **India SWM 2016 waste streams**, generates step-by-step **Waste-to-Wealth upcycling blueprints with ROI and scrap value estimates in ₹ INR**, and routes materials to localized recycling and drop-off centers.

> **Live App:** [ecotransform-ai.onrender.com](https://ecotransform-ai.onrender.com/) *(Note: Hosted on Render free tier—initial cold start may take 30–60 seconds.)*

---

## 🎯 Problem & Innovation (Why EcoTransform AI?) 

Most recycling apps stop at binary sorting ("trash vs. recycle"), which fails when packaging has mixed resins, local municipal rules differ, or the item retains high upcycling value. EcoTransform AI closes the loop across five pillars:

1. **Multimodal Evidence Fusion (Online + Offline Resilience):** Combines **Google Gemini Vision** with an offline heuristic analyzer, packaging **OCR**, and **barcode lookups** (supporting image uploads up to **10 MB**) so classification degrades gracefully even when APIs or barcodes are unavailable.
2. **Actionable Economics (Waste-to-Wealth in ₹ INR):** Converts raw waste identification into DIY and micro-enterprise upcycling blueprints complete with material bills, difficulty tiers, estimated market resale value, and local scrap value in **Indian Rupees (₹ INR)** across **3 diversion pathways** (*recycling, reuse, and upcycling*) with editable item weights (`g` / `kg`).
3. **Built-In Hazardous Material Safety Overrides:** Automatically detects hazardous waste (such as batteries and chemical containers) and locks DIY upcycling recipes to prevent unsafe handling, routing users strictly to certified **Black/Safe Bin** disposal facilities.
4. **Hyper-Local Compliance & Routing:** Maps items to **India Solid Waste Management (SWM) Rules 2016** (`Blue`, `Green`, `Red`, and `Black/Safe` bins) and connects users to verified local collection/drop-off centers (`centers_service.py`).
5. **Bilingual Accessibility (`EN / தமிழ்`):** Full interface localization in **English and Tamil** (`static/translations.js`) to make circular-economy guidance accessible across communities.

---

## 🏗️ System Architecture & Evidence Pipeline

EcoTransform AI processes every scan through a modular 4-stage pipeline in `intelligence_engine.py`:

1. **Input & Signal Extraction**
   * `gemini_service.py` — Multimodal visual inspection of object geometry, surface texture, and material composition.
   * `ocr_service.py` — Extracts resin identification codes (RIC #1–#7), disposal symbols, and packaging text.
   * `barcode_service.py` — Resolves product SKU metadata and packaging material profiles.
2. **Classification & Confidence Scoring (`intelligence_engine.py`, `gemini_service.py`)**
   * Fuses visual, OCR, and barcode signals across supported material categories (**PET #1, HDPE #2, PVC #3, LDPE #4, PP #5, PS #6, Paper/Cardboard, Steel/Metals, E-Waste, Organic**) and maps them via `classify_indian_waste_stream()` into the **4 India SWM 2016 streams**:
     * 🔵 **Dry (Blue Bin)** — Recyclable plastics, paper, cardboard, metals, glass
     * 🟢 **Wet (Green Bin)** — Biodegradable and organic waste
     * 🔴 **Sanitary (Red Bin)** — Sanitary and hygiene waste
     * ⚫ **Special-Care / Domestic Hazardous (Black/Safe Bin)** — Batteries, e-waste, bulbs, chemical containers
   * Falls back to deterministic local heuristics if external model calls fail.
3. **Impact & Economic Quantification (`impact_calculator.py`)**
   * Computes **CO₂e avoided (kg)**, **energy saved (kWh)**, and **water conserved** using Indian agency factors (**CPCB, TERI, CEEW, AAI, IPMA, and AIGMF**) alongside **EPA WARM** benchmarks.
   * Evaluates **3 diversion pathways** (*recycling, reuse, upcycling*) with user-editable item weight (`g` / `kg`), local scrap value in **₹ INR**, and step-by-step **Waste-to-Wealth Blueprints** with cost-to-build vs. resale ROI projections.
4. **Localization, Routing & Persistence (`centers_service.py`, `database.py`, `static/translations.js`)**
   * Surfaces India SWM 2016 segregation guidance, bilingual **English / Tamil (`EN / தமிழ்`)** UI labels, and nearest drop-off facilities.
   * Logs user scans, cumulative carbon savings, and blueprint history to the sustainability dashboard.

---

## 🎥 Product Walkthrough & Demo

[![Watch the EcoTransform AI Demo](https://img.shields.io/badge/▶_Watch_Demo_Video-Google_Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/18eofKtPhIOnWC-D1X38wZypJy2D1inYF/view?usp=sharing)

* **1. Multimodal Scan & 1-Click Demo Presets:** Upload or capture an item (up to **10 MB**) in **English or Tamil (`EN / தமிழ்`)**—or test instantly with built-in presets (*Plastic Bottles, Aluminum Soda Cans, Cardboard Boxes, Batteries*)—to inspect detected resin codes, confidence scores, and India SWM 2016 bin routing.
* **2. Waste-to-Wealth Blueprint & ₹ INR ROI Card:** Adjust item weight (`g`/`kg`), compare **recycling vs. reuse vs. upcycling** pathways, view local scrap value in **₹ INR**, and follow step-by-step transformation instructions—with automatic safety locks for hazardous items.
* **3. Sustainability Impact Dashboard:** Track cumulative **CO₂e** prevented, energy/water saved, items diverted, and local recycling drop-off points.

---

## 📊 Benchmarks & Validation

All core pipelines are verified against automated regression and performance suites. Full metrics are documented in [`benchmark_report.md`](./benchmark_report.md) and [`benchmark_results.json`](./benchmark_results.json).

| Evaluation Dimension | Suite / Artifact | Highlights |
| :--- | :--- | :--- |
| **End-to-End Pipeline** | `test_e2e_full_verification.py`, `test_pipeline.py` | Verifies full scan → fusion → impact math → blueprint flow |
| **Intelligence & Fallback** | `test_intelligence_engine.py` | Validates multi-signal fusion and offline heuristic fallback accuracy |
| **OCR & Barcode Resolution** | `test_ocr_packaging.py`, `test_barcode_service.py` | Tests resin code extraction, noisy label handling, and SKU lookup |
| **Impact & ₹ INR Calculations** | `test_impact_calculator.py` | Verifies CPCB/TERI/CEEW/AAI/IPMA/AIGMF & EPA WARM factors, 3 pathways, and ₹ INR scrap/ROI math |
| **India SWM Localization** | `test_india_localization.py` | Confirms 4-bin SWM 2016 stream classification and local center lookup |
| **Latency & Accuracy** | `benchmark_test_suite.py` | Tracks inference latency and classification precision across material classes *(see `benchmark_report.md`)* |

---

## 📂 Repository Structure

```text
ecotransform-ai/
├── app.py                          # Flask application entry point & REST routes
├── intelligence_engine.py          # Core multimodal fusion & classification orchestrator
├── gemini_service.py               # Google Gemini Vision integration & 4-stream SWM classifier
├── ocr_service.py                  # Packaging text & resin code OCR extractor
├── barcode_service.py              # Product barcode lookup & material resolver
├── impact_calculator.py            # CPCB/TERI/EPA WARM impact math, 3 pathways & ₹ INR ROI engine
├── centers_service.py              # India SWM 2016 rules & recycling center locator
├── database.py                     # Scan history & user impact persistence
├── templates/                      # Frontend Jinja2 HTML views
├── static/                         # CSS, client JS, and bilingual translations (translations.js)
├── benchmark_test_suite.py         # Automated accuracy & latency benchmark runner
├── benchmark_report.md             # Detailed benchmark findings
├── benchmark_results.json          # Raw benchmark telemetry
├── test_e2e_full_verification.py   # End-to-end integration test suite
├── test_pipeline.py                # Pipeline integration tests
├── test_intelligence_engine.py     # Fusion & fallback unit tests
├── test_ocr_packaging.py           # OCR & resin code tests
├── test_barcode_service.py         # Barcode resolution tests
├── test_impact_calculator.py       # Impact factor & ₹ INR ROI unit tests
├── test_india_localization.py      # Localization & center routing tests
├── Dockerfile                      # Container deployment configuration
├── render.yaml                     # Render infrastructure blueprint
└── requirements.txt                # Python dependencies
```

---

## 👥 Contributors

- [Sabarish J](https://github.com/sabarishj04)
- [Sujith Srinivasa D G](https://github.com/Sujith-Srinivasa)
- [Ashwin P M](https://github.com/ashwinpm24109-art)

---

## 🚀 Quick Start (Local Setup)

```bash
pip install -r requirements.txt
# Optional: enable live Gemini multimodal inference (falls back to offline heuristics if unset)
# PowerShell: $env:GEMINI_API_KEY="your-gemini-api-key"
python app.py

```

Open `http://127.0.0.1:8000` in your browser, or run the test suite with:

```bash
python -m unittest discover -p "test_*.py"
```
