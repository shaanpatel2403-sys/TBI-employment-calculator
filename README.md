# Competitive Employment after TBI: Admission Predictor

A self-contained web calculator that estimates the probability of **return to competitive employment one year after traumatic brain injury (TBI)** from seven variables available at rehabilitation admission. It runs in the browser, stores nothing, and transmits nothing.

**Live calculator:** https://shaanpatel2403-sys.github.io/TBI-employment-calculator/

> **Research use only.** This tool has not undergone independent external validation and must not be used to guide individual clinical care. Predictions describe population-level probabilities, not certainties, and should never be used to withhold rehabilitation or vocational support from any patient.

---

## What it does

Enter the admission-available inputs and the calculator returns the **predicted probability** of one-year competitive employment against the cohort average (34.5%), a **bootstrap 95% band** (20 refits), a **conformal reliability verdict** (90% coverage, threshold set at the most stringent racial/ethnic group so coverage holds in every group without collecting race; it abstains where a confident answer is not warranted), and a **per-patient factor breakdown** showing how each input moves the estimate.

**Inputs (7):** pre-injury employment, post-traumatic amnesia (days), years of education, age, injury cause, time to rehabilitation admission (days), and admission FIM motor score. Pre-injury employment is required; other inputs may be left blank, and the reliability verdict appears once at least five of the seven are entered.

**Race and insurance are excluded by design** and are not entered or used.

## Model

| Property | Value |
|---|---|
| Source | TBI Model Systems National Database (injury years 1989-2022) |
| Population | working-age adults (16-64 y), not retired before injury |
| Analytic cohort | 12,582 (4,345 employed; 34.5%) |
| Algorithm | monotonically constrained gradient-boosting ensemble (179 trees), globally recalibrated |
| Discrimination | cross-validated AUROC 0.790 (seven-input bedside model; full 43-predictor model 0.797) |
| Calibration | Platt recalibration on out-of-fold predictions |

The model runs entirely client-side; the exported tree ensemble is included as [`model.json`](model.json) for transparency.

## Deploy your own copy (GitHub Pages)

No build step is required.

1. Create a new public repository named `TBI-employment-calculator`.
2. Upload `index.html`, `model.json`, `.nojekyll`, and this `README.md`.
3. Go to **Settings -> Pages**, set **Source** to *Deploy from a branch*, branch **main**, folder **/ (root)**, and **Save**.
4. After a minute the calculator is live at `https://<your-username>.github.io/TBI-employment-calculator/`.

To run locally, open `index.html` in any browser.

## Citation

Patel S, et al. *Predicting one-year return to competitive employment after traumatic brain injury: development, temporal validation, and equity of a clinical prediction model.* (Manuscript in preparation.)

## License

Released under the MIT License (see [`LICENSE`](LICENSE)). The underlying TBI Model Systems data are governed separately by the TBIMS National Data and Statistical Center.
