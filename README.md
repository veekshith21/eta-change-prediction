# Predicting In-Flight ETA Changes: A Machine Learning Approach

**Group 12 — ADTA 5940 Analytics Capstone Experience, Section 001**  
Veekshith Reddy Ravula · Revanth Reddy Male · Sai Sarayu Reddy Lankala

---

## Overview

This project addresses a critical and underexplored problem in airline operations: **predicting changes to a flight's Estimated Time of Arrival (ETA) after it has departed**. While most prior research focuses on pre-departure delay forecasting, this study targets the dynamic, post-departure window — the period most relevant to connection management, gate assignment, and crew scheduling decisions.

Using a large-scale operational dataset provided by **American Airlines** (~2.74 million flight records from Dallas/Fort Worth International Airport), we built and compared two model families:

- **Random Forest** (with and without weather features)
- **LSTM (Long Short-Term Memory)** neural network

The best-performing model (Random Forest, no weather) achieved:
- **MAE: 6.33 minutes**
- **R²: 0.424**
- **±10-minute accuracy: 80.3%**

---

## Repository Structure

```
.
├── Group_12_weater+eta_final.ipynb     # Main analysis notebook
├── Group12_Final_Paper_ETA_Prediction.docx  # Full research paper
├── Group12_finalppt.pptx               # Presentation slides
├── .gitignore                          # Excludes data files from version control
└── README.md
```

> **Note:** Raw data files (`eta.csv`, `airport_project.csv`, `airport_project.xlsx`) are **not included** in this repository. See [Data Access](#data-access) below.

---

## Methods

### Data
- **Flight data:** American Airlines operational hub records for DFW-originating flights. Includes scheduled/actual timestamps, ETD updates, delay variance, cancellation/diversion indicators.
- **Weather data:** NOAA Integrated Surface Database (WBAN 03927, DFW station) — hourly wind speed, visibility, and temperature.

### Feature Engineering
| Feature | Description |
|---|---|
| `LEG_DEP_VARNCE_MIN_QTY` | Departure variance in minutes |
| `ETD_DELAY` | Estimated departure delay |
| `MINS_TO_SCHD_DEP_QTY` | Minutes to scheduled departure |
| `DEP_HOUR` / `DEP_DAY` | Temporal features |
| `SCHEDULED_DURATION` | Scheduled flight duration |
| `delay_ratio` | Ratio of delay to scheduled duration |
| `CANCEL_IND` / `DIVERT_IND` | Operational disruption indicators |
| `wind_speed`, `visibility`, `temperature` | NOAA weather features (weather model only) |

### Models
- **Random Forest** — 100 estimators, max depth 10, time-ordered 80/20 split
- **Random Forest + Weather** — same config with 3 additional NOAA features
- **LSTM** — sequence length 5, 50 units, 5 epochs, trained on flights with >5 update records

### Key Results

| Model | MAE (min) | R² | ±10-min Accuracy |
|---|---|---|---|
| Random Forest (no weather) | **6.33** | **0.424** | **80.3%** |
| Random Forest (with weather) | 6.59 | 0.403 | 80.2% |
| LSTM | 17.73 | — | — |

The two most predictive features — `LEG_DEP_VARNCE_MIN_QTY` and `ETD_DELAY` — together accounted for ~97% of the Random Forest's feature importance, confirming that pre-departure operational status is the dominant signal for post-departure ETA behavior.

---

## How to Run

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
```

### Steps
1. Clone this repository
2. Obtain the data files (see [Data Access](#data-access) below)
3. Place data files in the paths referenced in the notebook:
   - `eta.csv` → used in Cell 9 (update path as needed)
   - NOAA weather CSV → used in Cell 55 (update path as needed)
4. Open and run `Group_12_weater+eta_final.ipynb` top to bottom

> The notebook processes the flight data in chunks (300,000 rows at a time) to manage memory. Full runtime is approximately 10–15 minutes depending on hardware.

---

## Data Access

The raw datasets used in this study are **not publicly available** in this repository for the following reasons:
- The flight operations data was provided by **American Airlines** under a data sharing agreement and contains proprietary operational records.
- The NOAA weather data, while publicly available, is reproduced here in a processed form tied to the proprietary dataset.

**To request access**, email:

📧 **ravulaveekshithreddy@gmail.com**

Please include the following in your request:
- Your full name and institutional affiliation
- Intended use of the data (research, education, replication, etc.)
- Confirmation that you will not redistribute the data

Requests will be reviewed and responded to within a few business days.

---

## Research Questions

1. Can we predict whether a flight's arrival time will change after departure?
2. How accurately can we estimate the magnitude and direction of ETA change?
3. What operational factors are most strongly associated with post-departure ETA changes?
4. How do different modeling approaches (RF vs LSTM) compare on this task?
5. How does the timing of operational updates relate to subsequent ETA changes?
6. What is the impact of cancellations and diversions on ETA change magnitude?

---

## Citation

If you use this work, please cite:

> Ravula, V. R., Male, R. R., & Lankala, S. S. R. (2025). *Predicting In-Flight Estimated Time of Arrival Changes: A Machine Learning Approach Using American Airlines Operational Data.* ADTA 5940 Analytics Capstone Experience, Section 001.

---

## License

This repository is shared for academic and educational purposes. The code is available under the [MIT License](https://opensource.org/licenses/MIT). The underlying data is proprietary and subject to the data access terms described above.
