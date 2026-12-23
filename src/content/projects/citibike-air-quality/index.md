---
title: Does Moderate Air Pollution Keep New Yorkers Off Citi Bikes?
summary: A matched observational study of more than a decade of Citi Bike trips, comparing days with Moderate PM2.5 to similar days with Good air.
date: 2026-12-17
tags: [r, causal inference, matching, observational study]
thumbnail: ./ridership-over-time.png
links:
  - label: Code
    url: https://github.com/iherman10/citibike-air-quality
  - label: Paper
    url: https://github.com/iherman10/citibike-air-quality/blob/main/analysis/paper/paper.pdf
---

## TL;DR

This project estimates the effect of Moderate PM2.5, relative to Good, on daily Citi Bike ridership in New York City from 2015 to 2026. Air quality is confounded with both weather and the calendar, so I designed a matched observational study with the day as the unit of analysis. I used optimal full matching on weather covariates with a propensity score caliper, and restricted matches to days of the same type (weekday or weekend) within 21 days of each other to control for seasonality and long-term growth in ridership. After trimming Moderate days with no comparable controls, the final match includes 763 Moderate (treated) and 1,322 Good (control) days, with all absolute standardized mean differences below 0.1. I found no statistically significant reduction in ridership: the estimated average treatment effect on the treated (ATT), for the Moderate days retained, is a 0.0% change in daily trips (95% CI: −2.7% to 2.9%). A sensitivity analysis suggests that a small reduction is possible under modest hidden bias, but a large one is unlikely. This was my final project for STAT 5900 (Observational Studies) at Penn in Fall 2026.

## Motivation

This project continues my interest in air quality and public health. In an [earlier project](/projects/aqi-geo-experiments/), I borrowed a geo experiment framework from marketing to test whether AQI spikes increase respiratory emergency department visits in NYC. That analysis relied on a single three-day natural experiment and was inconclusive. A course in observational studies gave me a better set of tools for this kind of question, so here I return to air quality with a different outcome and a more careful design.

PM2.5 is fine particulate matter 2.5 µm or less in diameter, small enough to enter the lungs and bloodstream. The EPA has concluded that exposure causes cardiovascular and respiratory effects, and the evidence for mortality shows no threshold below which exposure is safe ([U.S. EPA, 2019](https://www.epa.gov/isa/integrated-science-assessment-isa-particulate-matter)). Yet at Moderate concentrations, official guidance only advises unusually sensitive people to reduce prolonged or heavy outdoor exertion. Whether the broader public responds at this level is an open question.

Bike-share ridership is a natural place to look for a response. Cycling is an optional outdoor activity, exactly the kind the EPA's advice targets, and Citi Bike publishes a record of every trip taken. I hypothesized that ridership would be lower on Moderate days than on comparable Good days.

## Data

The study combines three public data sources by calendar date, covering January 1, 2015 to May 31, 2026. The unit of analysis is the day, citywide.

**Treatment.** Daily PM2.5 comes from the [EPA's Air Quality System](https://aqs.epa.gov/aqsweb/airdata/download_files.html), averaged across one monitor in the Bronx and one in Queens. Using the EPA's current cutoffs, a day is Good (control) if its 24-hour mean is at most 9.0 µg/m³ and Moderate (treated) if it is between 9.1 and 35.4 µg/m³. The Good cutoff was lowered from 12.0 in 2024, but I apply the current one throughout so that treatment is defined consistently across years.

I define treatment by measured PM2.5 rather than by the reported Air Quality Index (AQI), which reflects whichever pollutant is worst that day. In summer that is often ozone, so a "Moderate AQI" day is not a single well-defined treatment. The cost of a binary treatment is that it discards information about dose, which likely reduces power. This matters here because roughly three quarters of Moderate days fall below 15 µg/m³, not far above the cutoff.

![Histogram of daily PM2.5 in New York City, 2015–2026 excluding 2020: Good days (9.0 µg/m³ or less) peak around 4–6, and Moderate days (9.1 to 35.4) form a right tail that thins quickly, with most below 15 and very few above 25.](./pm25-distribution.png)

*Distribution of daily PM2.5 by treatment group*

**Outcome.** The outcome is the number of trips started each day, counted from [Citi Bike's public trip records](https://citibikenyc.com/system-data). I analyze it on the log scale, so effects read as percent changes. Ridership grew more than fourfold between 2015 and 2025, which makes percent changes more comparable across years than absolute ones.

**Covariates.** Eight daily weather covariates come from the [NOAA](https://www.ncei.noaa.gov/) station at LaGuardia Airport: high temperature, dew point, rain, snowfall, snow on the ground, wind speed, cloud cover, and daylight. The calendar covariates are year, month, day of the week, and weekday or weekend. All are plausibly related to both air quality and ridership.

**Exclusions.** I exclude all of 2020 (COVID-19), federal holidays, 10 days when the system was closed for snowstorms, 17 days with no PM2.5 reading, and 7 wildfire smoke days above the Moderate range. After dropping 5 more Good days with missing weather data, the sample has 912 Moderate and 2,730 Good days.

## Confounding

Weather drives much of the day-to-day variation in PM2.5 ([Tai et al., 2012](https://doi.org/10.5194/acp-12-3131-2012)): pollution builds up in still air, wind disperses it, and rain washes it out. Weather also affects the decision to ride. Before matching, wind speed is by far the most imbalanced covariate, with a standardized mean difference (SMD) of −0.84, meaning Moderate days are much calmer than Good days. They are also warmer and more humid, with SMDs of 0.40 for both high temperature and dew point.

The calendar is a second source of confounding. Ridership follows a strong annual cycle on top of steady growth over the decade as the Citi Bike network expanded.

![Scatter plot of daily Citi Bike trips from January 2015 to May 2026 with a 28-day average: ridership peaks every summer or early fall and drops every winter, with the peak average rising from about 43,000 trips per day in 2015 to about 180,000 in 2025.](./ridership-over-time.png)

*Daily Citi Bike trips, 2015–2026*

Moderate days are not spread evenly over that same period. They make up 45% of study days in July but only 13% in October, and their share peaks at 34% in 2023, the year of the record Canadian wildfire smoke. A comparison that ignores the calendar would therefore confound the effect of air quality with season and network growth.

![Two bar charts of the share of study days with Moderate PM2.5, against an overall share of 25%. By month, the share is highest in July (45%) and lowest in October (13%), with a smaller winter peak from December to February. By year, it is about 20% from 2016 to 2019 and highest in 2023 (34%).](./moderate-days-calendar.png)

*Share of days that are Moderate, by month and by year*

## Matching

### Design

The target estimand is the ATT: the effect of Moderate air on the days that had it. Identification rests on three assumptions: no unmeasured confounding, overlap, and SUTVA. Only overlap can be checked in the data.

![Diagram of a made-up matching example: three Moderate days are linked to Good days of the same day type with similar temperature and rain, one of them to two Good days, while four Good days with no close match are faded out.](./matching-diagram.png)

*Illustration of the matching design*

I estimated a propensity score by logistic regression of treatment on the eight weather covariates plus year, month, and day of the week. Hansen's overlap rule then removed 2 Moderate and 86 Good days, leaving 910 and 2,644. The matching distance is a rank-based Mahalanobis distance on the weather covariates, with a soft caliper of half a pooled standard deviation on the logit propensity score.

To handle the calendar, I restricted which pairs can be matched at all. Each Moderate day can only be matched to Good days of the same type (weekday or weekend) that fall within 21 days before or after it. Because every comparison is between days close in time, the design largely controls for season and long-term growth nonparametrically.

Restricting comparisons to nearby days is an established idea in air pollution epidemiology, where case-crossover studies compare the air on the day of a health event, such as a death or hospital admission, with the air on nearby referent days ([Bateson and Schwartz, 1999](https://doi.org/10.1097/00001648-199909000-00013); [Janes et al., 2005](https://doi.org/10.1097/01.ede.0000181315.18836.9d)). This design is a matched sampling analogue of that referent selection, with a window that moves with each Moderate day rather than following fixed blocks of time.

![Two calendars of summer 2025 showing the days that two Moderate days could be matched to. Wednesday, June 25 has 16 eligible Good weekdays within 21 days. Saturday, July 26 has only 5 eligible Good weekend days, alongside 7 other Moderate weekend days.](./matching-window.png)

*The 21-day matching window for two Moderate days in summer 2025*

### Improving Balance

The main obstacle is the supply of controls. Moderate days cluster in time, so nearby ones compete for the same few Good days, as in the weekend example above. Accounting for covariates makes the shortage worse: 43% of Moderate days have an entire number (the inverse odds of treatment, $(1 - \hat{e})/\hat{e}$) below 1, meaning less than one comparable Good day each ([Pimentel et al., 2015](https://doi.org/10.1002/sim.6593)). Full matching suits this setting because Moderate days can share a control where Good days are scarce and use several where they are plentiful ([Hansen, 2004](https://doi.org/10.1198/016214504000000647)).

I reached the final design in four steps, each adding to the one before:

| Design | Moderate | Good | ESS | \|SMD\| > 0.1 | Logit SMD |
| --- | --: | --: | --: | --: | --: |
| Full matching, unrestricted | 910 | 2,510 | 1,004 | 4 | 0.50 |
| + half of Good days left out | 910 | 1,322 | 878 | 4 | 0.25 |
| + directional penalties | 910 | 1,322 | 854 | 1 | 0.22 |
| **+ Moderate days trimmed** | **763** | **1,322** | **788** | **0** | **0.08** |

*Matching designs compared. ESS is the effective sample size in matched pairs, and \|SMD\| > 0.1 counts the covariates, including the logit propensity score, that remain imbalanced. SMDs in the last row use the trimmed sample's standard deviations.*

Unrestricted full matching uses every Good day with a permitted match, however poor, so I first left out half of them, chosen to minimize the total distance within matched sets. Moderate days were still calmer, warmer, and more humid than their controls, so I added directional penalties ([Yu and Rosenbaum, 2019](https://doi.org/10.1111/biom.13098)), which increase the distance only for pairs mismatched in the direction of the remaining imbalance. That fixed the individual covariates but barely moved the logit SMD, because 147 Moderate days (16%) had no permitted Good day within the propensity score caliper. Dropping those days and matching again brought every covariate below 0.1. The calendar covariates are balanced as well, with a largest absolute SMD of 0.06.

![Dot plot of absolute standardized mean differences before and after the final match for eight weather covariates and the logit propensity score: wind speed falls from about 0.71 to near 0, high temperature and dew point from about 0.36 to 0.05 or less, and the logit propensity score from about 1.18 to 0.08. All are below 0.1 after matching.](./balance-weather.png)

*Covariate balance before and after the final match. The "before" values are for the trimmed sample, so they are smaller than the full-sample SMDs quoted earlier.*

### The Cost of Trimming

Trimming narrows the estimand to the effect on the 763 Moderate days that remain. The days I dropped were more polluted on average (14.9 vs. 13.1 µg/m³), calmer (3.1 vs. 3.9 m/s), and twice as likely to fall on a weekend (47% vs. 23%). The results therefore describe the milder, more typical Moderate days.

## Results

I tested the null hypothesis of no effect against the one-sided alternative that ridership falls, using a Huber m-test for full matching ([Rosenbaum, 2007](https://doi.org/10.1111/j.1541-0420.2006.00717.x)) to limit the influence of days with extreme ridership. The test finds no statistically significant reduction on Moderate days (one-sided $p = 0.09$).

| Estimate | Change in daily trips | 95% CI |
| --- | --: | --: |
| **Weighted difference (primary)** | **0.0%** | **(−2.7, 2.9)** |
| m-estimate | −1.2% | (−2.9, 0.5) |
| Matched-set regression | −2.1% | (−3.7, −0.5) |

*Estimated effect of Moderate air on daily ridership*

The primary estimate averages the Moderate-minus-Good difference in mean log trips within each matched set, weighted by the number of Moderate days in the set, which targets the ATT on the days retained. The other two are robustness checks. The m-estimate inverts the m-test and assumes a constant effect, so the p-value above corresponds to this estimate (−1.2%) rather than to the primary one. The matched-set regression adjusts for covariate imbalance that remains within sets.

Both robustness checks are negative, the direction I hypothesized, and the regression's interval excludes zero. This does not change the conclusion, since the regression was not the planned test, and unless the effect is constant, its weights target a different estimand than the ATT.

### Sensitivity to Hidden Bias

All of these estimates assume no unmeasured confounding. A Rosenbaum sensitivity analysis usually asks how much hidden bias, measured by $\Gamma$, would overturn a significant result. Here there is no significant result to overturn, but hidden bias could still be masking a real reduction, so I used it to ask which effects remain compatible with the data. At $\Gamma = 1.25$, equivalent to an unmeasured factor that doubles both the odds of Moderate air and the odds of lower (or higher) ridership than a matched day, the 95% sensitivity interval for the m-estimate runs from −4.7% to 2.6%. A small reduction is possible under modest hidden bias, but a large one is unlikely.

## Limitations and Future Work

Beyond unmeasured confounding and the narrower estimand, a few limitations stand out:

- **SUTVA:** Moderate air in winter and summer may represent different versions of treatment (e.g., pollution trapped by temperature inversions vs. wildfire smoke), and air quality on one day might affect ridership on the next.
- **Autocorrelation:** The confidence intervals do not account for autocorrelation in ridership between nearby days, so they may be too narrow.
- **Binary treatment:** Ignoring dose likely reduces the power to detect an effect.

A dose-response analysis would use the variation in PM2.5 that the binary treatment discards, and a test for effect modification could compare winter and summer. A separate study could also focus on severe smoke events, such as June 2023 in New York City. Moderate PM2.5 is a subtle exposure, and a more visible hazard might have a clearer effect on ridership.
