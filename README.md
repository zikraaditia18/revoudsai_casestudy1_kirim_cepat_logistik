# Case Study 1 — Kirim Cepat Courier Reliability Analysis

Analysis of on-time delivery performance across three courier partners for Kirim Cepat, a
last-mile logistics company. The goal is to identify the most reliable courier and locate where
delivery performance is weakest, to support an operational decision.

## Business Question
Which courier is most reliable, and where is delivery performance weakest enough to act on?

## Key Result
Kilat Express is the most reliable courier (75.5% on-time). The main weakness is specific: Antar
Jaya drops to 58.6% on-time in Surabaya while performing normally elsewhere. The recommendation is
to shift Antar Jaya's Surabaya volume to Kilat Express and review that operation.

See [`decision_brief.md`](decision_brief.md) for the full decision summary.

## Repository Structure

```
.
├── data/
│   ├── raw/                 # Original dataset (as received)
│   │   └── kirim_cepat_delivery_events.csv
│   └── processed/           # Cleaned dataset (output of the notebook)
│       └── kirim_cepat_clean.csv
├── docs/
│   └── data_dictionary.md
├── notebooks/
│   └── casestudy1_kirim_cepat_analysis.ipynb
├── decision_brief.md
├── README.md
└── .gitignore
```


## Data
- **Source:** `kirim_cepat_delivery_events.csv` (synthetic, provided for the case study).
- **Period:** 1 June – 30 August 2026 (13 weeks).
- **Size:** 27,387 raw rows → 26,949 after cleaning.
- **Grain:** one row = one delivery order.
- See [`docs/data_dictionary.md`](docs/data_dictionary.md) for column definitions.

## Method
1. **Data cleaning & validation** — remove duplicates, drop orders without a delivery scan,
   standardize city names, derive delivery time, on-time flag, and week. All steps tracked in a
   reconciliation log.
2. **Exploratory data analysis** — on-time rate by courier, by city, courier × city crosstab,
   delivery-time distribution, and weekly trend.
3. **Inferential test** — two-proportion z-test comparing the on-time rate of the best and worst
   courier, with effect size and 95% confidence interval.

## Key Definitions
- **On-time:** actual_time ≤ promised_time (strict, no grace period).
- **Blank actual_time:** dropped (cannot be evaluated for on-time status).
- **Week:** assigned from promised_time.

## How to Run
1. Open `notebooks/casestudy1_kirim_cepat_analysis.ipynb` in Google Colab.
2. Run **Runtime → Restart session and run all**.
3. The notebook reads the raw CSV directly from this repository, so no manual upload is needed.

## Tools
Python (pandas, numpy, matplotlib, seaborn, scipy, statsmodels), Google Colab.

## AI-Use Note
AI was used as an explainer and critic to speed up mechanical work and check reasoning. All code was
written and run by the author, and every analytical choice is understood and defensible without AI.
