---
title: Are Hospital Stay Predictions Equally Calibrated Across Payers and Races?
summary: Predicting long hospital stays from 500,000 New York admissions, then checking whether the predicted risks are equally accurate across payers and races.
date: 2026-12-16
tags: [python, machine learning, calibration, fairness, healthcare]
thumbnail: ./thumbnail.png
links:
  - label: Code
    url: https://github.com/iherman10/hospital-stay-calibration
  - label: Paper
    url: https://github.com/iherman10/hospital-stay-calibration/blob/main/paper/paper.pdf
---

## TL;DR

Hospitals can use predicted risks of a long stay to plan beds and staff, but if those risks are too low for one group of patients, that group's needs will be under-planned. This project predicts whether an unplanned hospital admission will last more than seven days, then checks whether the predictions are equally calibrated for Medicaid and commercially insured patients, and for Black and White patients. Using a random sample of 500,000 stays from New York's public hospital discharge records (SPARCS) for 2023 and 2024, I compared logistic regression, lasso, a decision tree, and XGBoost, recalibrating each on held-out data and scoring it once on 100,000 test stays. XGBoost ranked stays best (AUC 0.789) and showed no detectable calibration difference between either pair of groups, though a small underprediction for Medicaid patients can't be ruled out. The decision tree looked just as well calibrated overall, yet it underpredicted long stays for Medicaid patients by 1.6 percentage points relative to commercial patients, and for Black patients by 1.4 points relative to White patients. Good overall calibration is therefore no substitute for checking each group. This was my final project for ESE 5420 (Statistics for Data Science) at Penn in Fall 2026.

## Motivation

Hospital beds are a finite resource, and how long patients stay determines how many are free. Unplanned admissions are the hardest to plan for because they arrive with little or no notice, so their length of stay has to be predicted. Length-of-stay models have been proposed for exactly this kind of capacity planning ([Stone et al., 2022](https://doi.org/10.1371/journal.pdig.0000017)).

For planning, it isn't enough for a model to rank patients correctly from lowest to highest risk. The probabilities themselves need to be right. If a model gives 100 patients a 30% risk of a long stay, about 30 of them should have one. A model with this property is _calibrated_, and a hospital can add up its predicted risks to estimate how many long stays to expect.

A model can be calibrated on average and still be wrong for particular groups, if risks that are too low for one group are offset by risks that are too high for another. This has been seen in practice: an audit of hospital readmission models found better calibration for White patients than for Black patients, and for higher-income patients than for lower-income ones ([Wang et al., 2024](https://doi.org/10.2196/47125)).

Calibration within groups is only one definition of fairness. Another common one asks for equal error rates across groups, but when groups have different underlying rates of the outcome, an imperfect model generally can't satisfy both ([Kleinberg et al., 2017](https://doi.org/10.4230/LIPIcs.ITCS.2017.43)). That is the case here: 21.2% of Medicaid stays are long compared to 16.0% of commercial stays, and 26.7% of Black patients' stays compared to 22.5% of White patients'.

## Data

The data comes from the New York State Department of Health's Statewide Planning and Research Cooperative System (SPARCS), which publishes de-identified records of inpatient hospital stays. I combined the [2023](https://health.data.ny.gov/d/46xm-urtu) and [2024](https://health.data.ny.gov/d/sf4k-39ay) files, which together hold about 4.3 million stays. Each row is one stay, with details such as the patient's age band, race, insurance, hospital, and diagnosis.

**Cohort.** I kept emergency, urgent, and trauma admissions, and dropped newborns, records with the hospital redacted, and stays at facilities that mostly provide rehabilitation or life support. This leaves 3,192,140 unplanned stays.

**Outcome.** A stay is long if its recorded length is eight days or more. By this definition, 23.1% of stays are long.

**Sample and split.** I drew a random sample of 500,000 stays and split it into three sets: 360,000 for training and cross-validation, 40,000 for recalibration, and 100,000 for testing.

**Features.** Every model uses the same 17 categorical features, covering demographics, insurance, location, hospital, type of admission, and diagnosis. After one-hot encoding, with rare levels pooled together, these become just over 600 columns.

### Avoiding Leakage

SPARCS records are completed at discharge, so many fields describe things nobody would know when the patient arrives. I excluded every field that reflects how the stay unfolded, including total charges, procedures, severity of illness, and where the patient went afterward. Using them would make the model look better than it could ever be in practice.

The one exception is diagnosis. SPARCS only has the diagnosis coded at discharge, but a hospital would normally have a working diagnosis at admission, so I kept the final one as a stand-in. The two don't always agree: in one study of patients admitted to internal medicine through the emergency department, they differed substantially for about one in eight ([Hautz et al., 2019](https://doi.org/10.1186/s13049-019-0629-z)). To see how much this choice matters, I also refit the baseline model without any diagnosis features, which I return to in the results.

## Approach

### Models

I compared four models, from simplest to most complex:

- **Logistic regression**, with no penalty, as the baseline
- **Lasso logistic regression**, chosen over ridge and elastic net, which performed almost identically
- **A decision tree**, pruned to limit overfitting
- **XGBoost**, a gradient-boosted ensemble of trees

I tuned the last three with 5-fold cross-validation on the training set, choosing the settings with the best average AUC, then refit each on the full training set.

### Recalibration

A model's raw probabilities can be systematically too high or too low, even when it ranks patients well. Recalibration corrects this by learning a map from predicted risk to observed outcomes on data the model hasn't seen. I tried two common methods on the 40,000 recalibration stays: Platt scaling, which fits a logistic curve with two parameters, and isotonic regression, which fits a more flexible step function. I made Platt scaling the primary method because it preserves the ranking of patients, and so leaves AUC unchanged.

Both methods apply the same map to every patient. If a model's risks are too low for one group and too high for another, a single map can't correct both, so recalibration can fix the overall curve and leave the group differences in place.

### Measuring Calibration by Group

For each group $g$, I calculated the gap between what happened and what the model predicted:

$$
\text{gap}_g = \text{observed long-stay rate}_g - \text{mean predicted risk}_g
$$

A positive gap means the model underpredicts long stays for that group. I then compared the gaps for two pairs of groups, Medicaid minus commercial and Black minus White. A difference of zero means the model is equally well calibrated, on average, for both groups in the pair.

I settled on these comparisons, and how I would interpret them, before using the test set, which I scored only once. The 95% confidence intervals come from 1,000 bootstrap resamples of the test stays.

## Results

### Overall Performance

| Model | AUC (95% CI) | Brier score | Largest error, raw | Largest error, Platt |
| --- | --: | --: | --: | --: |
| Logistic regression | 0.773 (0.770, 0.777) | 0.145 | 0.9 | 0.7 |
| Lasso | 0.774 (0.770, 0.777) | 0.145 | 0.7 | 0.6 |
| Decision tree | 0.760 (0.756, 0.763) | 0.147 | 2.6 | 0.7 |
| **XGBoost** | **0.789 (0.786, 0.793)** | **0.140** | **0.8** | **0.7** |

*Performance on 100,000 test stays. AUC and Brier score use Platt-scaled predictions. "Largest error" is the biggest difference between observed and predicted long-stay rates across ten equal-sized risk bins, in percentage points.*

XGBoost ranks stays best, 0.016 AUC above the baseline. The lasso's gain over the baseline is negligible, and the decision tree does worse than plain logistic regression. The Brier score, which rewards both ranking and calibration (lower is better), follows the same order.

Overall calibration tells the models apart much less. Both logistic models and XGBoost were well calibrated even before recalibration. The decision tree wasn't, but Platt scaling cut its largest error from 2.6 points to 0.7, in line with the others. Isotonic regression did no better overall.

![Four calibration plots, one per model, of observed against predicted long-stay rate by risk decile for raw, Platt and isotonic predictions. Nearly all points sit on the diagonal. The main exception is the decision tree's raw predictions, which are about 3 points too high in the top decile and move onto the diagonal after Platt scaling.](./calibration-curves.png)

*Calibration curves on the test set, before and after recalibration*

Judged by these curves alone, any of the four models would look safe to use for planning.

### Calibration by Group

Splitting the results by group changes that picture for one of the models.

![Dot plot of the difference in calibration gap for each model, with 95% intervals. For logistic regression, lasso and XGBoost, the Medicaid minus commercial difference is about +0.5 points and the Black minus White difference is about 0, and every interval includes zero. For the decision tree, the differences are +1.6 and +1.4 points, and both intervals exclude zero.](./group-contrasts.png)

*Difference in calibration gap between groups, after Platt scaling*

For XGBoost, the Black–White difference is almost exactly zero (−0.01 points, 95% CI: −0.61 to 0.60). The Medicaid–commercial difference is +0.58 points, and its interval (−0.01 to 1.22) only just includes zero. I found no clear evidence that XGBoost is calibrated differently for these groups, but a small underprediction for Medicaid patients relative to commercial patients can't be ruled out. Both logistic models give similar results.

The decision tree is different. It underpredicts long stays for Medicaid patients by 1.58 points relative to commercial patients (95% CI: 0.95 to 2.21), and for Black patients by 1.38 points relative to White patients (95% CI: 0.75 to 2.02). Platt scaling fixed its overall curve but not these differences, and neither did isotonic regression.

Looking at each group separately shows where the tree's differences come from. The payer difference is mostly the tree overpredicting for commercial patients (a gap of −1.1 points) rather than underpredicting for Medicaid patients (+0.5). The race difference is mostly underprediction for Black patients (+1.0, compared to −0.4 for White patients).

![Eight line charts of the calibration gap by risk decile, one column per model, with payer groups on top and race groups below. Most gaps stay within about 2 points of zero. The decision tree stands out: its gap for commercial patients falls to about −3.6 points at the highest risks, and its gap for Black patients is above zero in every decile.](./group-gaps-by-decile.png)

*Calibration gap by risk decile within each group, after Platt scaling*

The two differences also have different shapes. The tree's overprediction for commercial patients is largest at the highest risks, reaching 3.6 points in the top bin, while its underprediction for Black patients appears in every decile. Each bin holds only a tenth or so of a group's stays, so the individual points are noisy, but XGBoost shows no similar pattern.

### Robustness

**Without the diagnosis.** Removing the diagnosis features drops the baseline's cross-validated AUC from 0.773 to 0.648. Much of the model's ranking ability therefore comes from information that is only approximately known at admission. A model using a real working diagnosis would probably land somewhere between the two.

**One year later.** I also trained the baseline and XGBoost on 2023 stays only, then tested them on stays from both years. XGBoost's AUC slipped from 0.786 on 2023 stays to 0.779 on 2024 stays, a small drop that is only just statistically significant. The baseline's drop was within noise, and neither model's overall calibration changed detectably.

## Conclusion

XGBoost was the best model for this task: it ranked stays most accurately, and I found no clear evidence that its risks are calibrated differently for Medicaid and commercial patients or for Black and White patients. The decision tree shows why that check matters. After recalibration, its overall calibration was in line with the other models', yet it still underpredicted long stays for Medicaid and Black patients relative to commercial and White patients. A hospital that looked only at the overall curve would have missed this.

## Limitations and Future Work

- **Diagnosis:** The models use the diagnosis coded at discharge, so their performance here is probably better than a hospital could achieve at admission. The group comparisons could also change with a working diagnosis, which I couldn't test.
- **Small differences:** The intervals for XGBoost rule out differences larger than about 1.2 points by payer and 0.6 points by race, but not smaller ones.
- **Repeat admissions:** SPARCS has no patient identifier, so I treated every stay as independent. If the same patients appear many times, the intervals may be too narrow.
- **Scope:** The results come from one state over two years, and the data has no vital signs, lab results, or triage information, which a hospital's own model could use.

The natural next step is to fit a separate recalibration map for each group and test whether that removes the decision tree's differences. It would also be worth repeating the analysis on hospital records that include the working diagnosis at admission, since that is the information a real planning model would have.
