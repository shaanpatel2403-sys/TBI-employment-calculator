# Competitive Employment after TBI — Admission Predictor

A self-contained web calculator that estimates the probability of **return to competitive employment one year after traumatic brain injury (TBI)** from fourteen variables available at rehabilitation admission. It runs in the browser, stores nothing, and transmits nothing.

**Live calculator:** https://shaanpatel2403-sys.github.io/TBI-employment-calculator/

> **Research use only.** This tool has not undergone independent external validation and must not be used to guide individual clinical care. Predictions describe population-level probabilities, not certainties, and should never be used to withhold rehabilitation or vocational support from any patient.

---

## What it does

Enter the admission-available inputs and the calculator returns the **predicted probability** of one-year competitive employment against the cohort average (34.5%), together with a **per-patient factor breakdown** showing how each input moves the estimate.

**Inputs (14):** pre-injury employment, years of education, age, injury cause, Glasgow Coma Scale, post-traumatic amnesia, time to follow commands, time to rehabilitation admission, acute-care length of stay, admission FIM motor, admission FIM cognitive, admission Disability Rating Scale, ICD-derived comorbidity burden, and prior-TBI history.

**Race and insurance are excluded by design** and are not entered or used.

## Model

| Property | Value |
|---|---|
| Source | TBI Model Systems National Database (injury years 1989-2022) |
| Population | working-age adults (16-64 y), not retired before injury |
| Analytic cohort | 12,582 (4,345 employed; 34.5%) |
| Algorithm | monotonically constrained gradient-boosting ensemble (184 trees), globally recalibrated |
| Discrimination | cross-validated AUROC 0.797 |
| Calibration | slope 1.02; intercept 0.01; integrated calibration index 0.014 |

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
