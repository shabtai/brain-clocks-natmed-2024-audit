# Data and analysis defects in the deposited materials of Moguilner et al. (2024)

**Target of this report**

Moguilner, S. et al. *Brain clocks capture diversity and disparities in aging and dementia across geographically diverse populations.* **Nature Medicine** 30, 3646–3657 (2024).
DOI [10.1038/s41591-024-03209-x](https://doi.org/10.1038/s41591-024-03209-x) · PMID 39187698 · PMC11645278
Deposited code and data: OSF [8zjf4](https://osf.io/8zjf4/), `analysis_v2.zip`.

Compiled 2026-08-28. All quantities below were computed from the deposited files.

---

## Abstract

We examined the deposited data (19 tables) and analysis code (5 notebooks and `permtest.py`) of a
2024 brain-age study covering 15 countries. We report 27 defects, ordered by their effect on the
published conclusions. Seven are major, one of which is confined to a single figure.

The central quantitative claims of the paper rest on four country-level constants regressed at
participant grain. The regression table carries no country identifier, and its 2,152 rows collapse to
38 distinct feature vectors. Under whole-country hold-out the disparity block scores R² = −0.1694,
worse than predicting the sample mean. Eighty-eight per cent of the reported model fit is
attributable to a single binary diagnosis flag; a five-level diagnosis label alone outperforms the
published full model. One country constant — Turkey's gender-inequality value — is a score from a
different index measured in the opposite direction, and it is the single value that decouples
gender inequality from geography. Both deposited EEG cross-regional prediction files reconcile with
no cohort in the release, and contradict their own diagonal counterparts.

The claim that brain-age gap tracks neurocognitive disorder is untouched by every finding and is
strengthened by the variance decomposition. The claims that link brain-age gap to socioeconomic and
gender inequality are not supported by the deposited data.

---

## 1. Materials

| item | content |
|---|---|
| Regression tables | `gini_regression.csv` (2,152 rows), `gii_regressiomn_data.csv` (2,140 rows) |
| Cohort tables | `eeg_bag(_graphs).csv`, `fmri_bag(_graphs).csv`, `*_nlnl_graphs.csv`, `*_laclac_graphs.csv` |
| Cross-regional predictions | eight files `hc_<trained>_<tested>_<modality>.csv` |
| Scanner metadata | `scanners.xlsx` (2,739 rows) |
| Code | `gini_regression.ipynb`, `GII_regression.ipynb`, `Regression.ipynb`, `Group_diff.ipynb`, `Combat_alternative.ipynb`, `permtest.py` |

**Notation.** BAG = brain-age gap = `Pred − Age`, verified to hold exactly in both cohort tables
(max |difference| = 0.000000). `MD` = binary dementia flag (1 for AD / MCI / bvFTD, 0 for healthy
control). `LAC` = Latin America indicator. HC = healthy control.

## 2. Reproduction baseline

Every before-and-after quantity in this report is measured against a reproduction of the published
pipeline, ported without correcting any defect. The four published models reproduce as follows.

| model | published R² / F | reproduced |
|---|---|---|
| gini, all subjects | 0.41 / 304.25 | 0.4143 / 303.72 |
| gini, LAC | 0.37 / 138.78 | 0.3701 / 138.78 |
| gini, non-LAC | 0.41 / 135.91 | 0.4147 / 135.91 |
| GII, all subjects | 0.40 / 352.54 | 0.3978 / 352.63 |

Cross-regional MDE and RMSE reproduce to two decimal places. Two deviations from the notebooks are
deliberate and apply equally to both arms of every comparison: a single hyperparameter search supplies
fixed parameters reused across all variants, so paired runs differ only by the fix under test; and SHAP
values use the tree-path-dependent explainer, which shifts absolute magnitudes but not ranks.

---

## 3. Findings

### Summary

| # | finding | severity |
|---|---|---|
| B1 | Country-level predictors regressed at participant grain | Major |
| D1 | Turkey's gender-inequality constant is taken from a different index | Major |
| B4 | The reported model fit is 88–92 % diagnosis | Major |
| C1 | Both EEG cross-regional prediction files match no deposited cohort | Major |
| B6 | The HC south–north gap size is determined by the scoring convention | Major |
| A3c | Group-difference confidence intervals use the wrong standard error | Major |
| E2 | Sign-split per-scanner rescaling destroys the compared quantity | Major (one figure) |
| B2 | EEG and fMRI pooled with no modality covariate | Moderate |
| B3 | `GINI` denotes two different variables in the same column | Moderate |
| B5 | The patient south–north gap is largely diagnosis composition | Moderate |
| C2 | A paired comparison analysed with an unpaired test | Moderate |
| D2 | Country constants of uncertain provenance and mixed vintage | Minor |
| A1 | *F*-test uses the sample size as numerator degrees of freedom | Negligible |
| A2 | Adjusted R² over pooled CV repeats; pre-split scaling; tuning on evaluation rows | Negligible |
| A3a | Permutation *p*-value can return exactly 0 | Negligible |
| A3b | Exact-enumeration branch unreachable | Negligible |
| A4 | One regression arm runs untuned | Negligible |
| C3 | Duplicate subject inflates a cohort count | Negligible |
| C4 | 30 rows carry a BAG with no chronological age | Negligible |
| C5 | 10 rows dropped for a blank column whose sibling is populated | Negligible |
| C6 | Two regression tables share a non-key index (latent) | Negligible |
| D3 | Sub-threshold MMSE among healthy controls | Negligible |
| D4 | Two prediction columns, one saturating, choice unrecorded | Negligible |
| D5 | Identifier collisions and a null join key | Negligible |
| D6 | Empty-string missingness sentinels | Negligible |
| E1 | Missing sex silently coded female | Negligible |
| E3 | Scanner metadata cannot verify the analysis it supports | Negligible |

---

### 3.1 Major

#### B1 — Country-level predictors regressed at participant grain

**Observation.** `gini_regression.csv` contains 11 columns and **no country identifier**. The fitted
design matrix is `Noncomm_dis, Comm_dis, GINI, Polution_conc, MD`. Four of these are country
constants; `MD` is a binary diagnosis flag. There is no participant-level continuous variable in the
model — no age, no sex, no education. The model is *(which country) × (sick or not)*.

**Evidence.**

| quantity | value |
|---|---|
| rows | 2,152 |
| distinct feature vectors the model can distinguish | 38 |
| rows sharing the largest single vector | 548 |
| R² ceiling of a group-mean lookup over those vectors | 0.4318 |
| published gradient-boosting R² | 0.4143 |
| mean SD of BAG *within* one feature vector | 6.11 y |

The published model sits within 0.018 of the ceiling of a 38-entry lookup table. Because
`KFold(shuffle=True)` splits on rows, members of the same feature vector appear in both training and
test folds, so the group mean is available at prediction time.

`Polution_conc` takes 15 distinct values, one per country, and is therefore a **complete country
label**. `Noncomm_dis` and `Comm_dis` add nothing over it — the group-mean R² ceiling is 0.1024 for
pollution alone and 0.1024 for all three together, across the same 15 groups.

**Consequence.** Two distinct problems follow, and they require different responses.

*A counting error, with a correct version.* Significance is reported as though there were 2,152
independent observations. The effective number of independent units is 15 (8 for the fMRI regional
contrast). Corrected inference:

| variable | as published | randomisation | cluster-robust | country grain |
|---|---|---|---|---|
| `GINI` | p = 0.0028 | 0.166 | 0.062 | 0.576 |
| `Gender_ineq` | p = 0.015 | — | 0.216 | — |

Under `GroupKFold` by country, the disparity block scores **R² = −0.1694** — worse than predicting the
sample mean.

*A design limit, with no correct version in this sample.* Inequality and region are nearly collinear
across these 15 countries. Adding the paper's own `LAC` dummy takes the Gini coefficient from
**+0.179 to +0.010 (p = 0.757)**.

This is not an argument that 15 units are too few. Fifteen units can support a country-level claim
when the effect is large and stable under every partition of the data. This effect is not: the sign
**reverses inside Latin America**, signed SHAP is flat and non-monotone across the 40–55 Gini band
where most observations lie, and the whole-country hold-out is negative. Those are three independent
failures of stability, not a verdict about sample size.

*What `GINI` measures instead.* Decomposing the variable as an ordered quantity versus as bare
labels, at person grain (n = 2,152):

| feature set | as an ordered quantity (linear) | as labels (group means) |
|---|---|---|
| `GINI` | R² 0.0224 | R² 0.1926 |
| all four disparity variables | R² 0.0306 | R² 0.1931 |

About **84 %** of the disparity block's explanatory power is label information. A boosted tree splits
at arbitrary thresholds and never evaluates whether 41 exceeds 30, so the published R² is the label
quantity. Where the ordering *is* used — the linear association — it does not survive adjustment. At
country grain (15 units):

| | r | p |
|---|---|---|
| `GINI` vs mean BAG, unadjusted | +0.678 | 0.0055 |
| after removing % dementia | +0.486 | 0.067 |
| after removing life expectancy | +0.236 | 0.398 |

At country grain the strongest predictor of mean BAG is not a country trait at all. It is the
**proportion of recruits who are dementia patients (R² = 0.765)**, ahead of life expectancy (0.606),
Latin America (0.581), non-communicable disease burden (0.521), and `GINI` fifth (0.459).

---

#### D1 — Turkey's gender-inequality constant is taken from a different index

**Observation.** Turkey's `Gender_ineq` is stored as **0.638**. Turkey's UNDP Gender Inequality Index
for 2021 is **0.272** (HDR 2021/22 statistical annex, Table 5). The value 0.638 is Turkey's **WEF
Global Gender Gap 2021 score**, rank 133 of 156 — a different instrument whose own legend reads
"0.00 = imparity / 1.00 = parity", the inverse direction of the GII. The paper's Methods cite the WHO
page serving the UNDP index and give the UNDP definition, so the stored value contradicts the paper's
declared source.

**Evidence.** All 15 distinct `Gender_ineq` values were compared against the full UNDP GII series
1990–2023 (5,067 country-year records).

- Fourteen of 15 fall within **0.007** of a genuine UNDP value for that country. The United Kingdom
  matches exactly; Colombia, Brazil, USA, Greece, Japan and Italy fall within 0.001.
- Turkey's 0.638 exceeds its own 34-year maximum of 0.602. No year in the series approaches it.
- The other 14 cannot be WEF scores: that scale does not fall below approximately 0.44 even for the
  lowest-ranked country, so values such as Italy 0.057 or Ireland 0.072 are impossible on it.

A systematic wrong-column import is therefore ruled out. One cell originates elsewhere, and it is
the cell carrying the most leverage. Turkey's value is the only one in the range where the two scales
overlap, which is why it does not appear anomalous on inspection.

**Consequence.** The value affects 162 of 2,140 rows. Correcting it and nothing else moves the
association from **p = 0.0151 to p = 0.2356**. Excluding Turkey instead: coefficient +2.684 → +0.539,
p = 0.810.

The finding is not merely one wrong constant. **Turkey is the only observation that separates gender
inequality from geography, and it is coded North.** Sorted by `Gender_ineq` with Turkey removed, the
EEG countries separate perfectly — every southern country (0.190–0.392) above every northern one
(0.057–0.120), with no overlap. Gender inequality would then be a re-spelling of region.

| correlation between `Gender_ineq` and South | pooled | EEG only |
|---|---|---|
| excluding Turkey | +0.716 | +0.770 |
| as deposited | +0.233 | −0.243 (sign reverses) |

Two factors compound the leverage: 96 of Turkey's 162 rows are Alzheimer's disease, a group with
large gaps by construction; and at 63 % beyond the next-highest value, Turkey sits at the extreme of
the axis.

Country-level inference fails independently of the wrong value: p = 0.235 clustered, 0.341
randomisation, 0.989 at country grain, and disparity-only whole-country hold-out R² = **−0.5768**.

A secondary observation: vintage is mixed here as in D2. Nearest-year matches for the 14 correct
values spread across 2014–2023. Magnitudes are a few thousandths and nothing turns on it. Note that
UNDP revises its back-series with each edition, so nearest-year matching is not a reliable vintage
fingerprint.

---

#### B4 — The reported model fit is 88–92 % diagnosis

**Observation.** The paper frames roughly 40 % explained variance in brain-age gap as a disparity
result. Measured directly, the fit is carried by the diagnosis flag.

**Evidence.** BAG medians by group: HC north 1.6, HC south 4.3, MCI 11.0, bvFTD 15.5, AD 16.1.

| model | cross-validated R² |
|---|---|
| `MD` (binary dementia flag) alone | 0.3658 |
| **`Group` (5-level diagnosis) alone, no disparity variables** | **0.4152** |
| published gini model (`MD` + 4 disparity variables) | 0.4143 |

`MD` alone reaches 88.3 % of the gini model's R² and 92.0 % of the GII model's. A group-mean ceiling
decomposition agrees: `MD` alone 0.3671, the four country constants alone 0.1931, all five 0.4318.

**Consequence.** Knowing only the diagnosis label outperforms the published full model. The total
disparity contribution is ΔR² = 0.032–0.049 in-sample and negative out-of-country. The statement
"disparity factors explain ~40 % of brain-age gap variance" is, measured on the deposited data,
"having dementia explains ~37 % of brain-age gap variance" — a restatement of the study's step 1, not
a disparity result.

---

#### C1 — Both EEG cross-regional prediction files match no deposited cohort

**Observation.** The eight `hc_<trained>_<tested>_<modality>.csv` files form a 2 × 2 per modality: a
model trained in one region, applied to the healthy controls of one region. The diagonal is the
within-region control; **the off-diagonal is the transfer claim**. The deposited EEG healthy-control
cohorts are `eeg_nlnl_graphs.csv` (147 northern HC) and `eeg_laclac_graphs.csv` (89 southern HC),
both spanning ages 50–75.

**Evidence.**

| | tested on North HC (n = 147) | tested on South HC (n = 89) |
|---|---|---|
| North-trained | BAG +1.07, n = **147** — reconciles exactly | BAG +5.24, n = **96** — no match |
| South-trained | BAG −2.34, n = **194** — no match | BAG +5.34, n = **89** — reconciles exactly |

The two diagonal files match their cohorts exactly on both the `Age` multiset and the prediction
multiset. The two off-diagonal EEG files match no table in the release; prediction overlap is 0/96
and 0/194. All four fMRI cells reconcile. The defect is EEG-only.

`hc_north_south_eeg` spans ages 31–83 in a study whose EEG cohorts never leave 50–75. Twelve of its
distinct age values (31, 32, 34, 35, 37, 38, 39, 41, 42, 43, 45, 48) appear in no row of any cohort
table; seven of these lie below the EEG dataset minimum of 40 and account for 15 rows. Thirty-eight
of its 96 rows (39.6 %) fall outside the 50–75 band.

*The decisive test is containment between two deposited files, not absence.* The release demonstrably
omits participants it analyses (see §4), so "these people are not in the release" would not establish
that the rosters are wrong. The naming convention means two files sharing the *tested* token must hold
the same test set. fMRI confirms the convention: `hc_north_north_fmri` and `hc_south_north_fmri` carry
identical `Age` multisets, as do the southern pair. EEG violates it, and not by containment:

| tested on | file A | file B | is the smaller a subset of the larger? |
|---|---|---|---|
| North HC | `hc_north_north_eeg` n = 147, ages 50–75 | `hc_south_north_eeg` n = 194, ages 51–80 | **No** — at 6 ages the *smaller* file holds more people |
| South HC | `hc_south_south_eeg` n = 89, ages 50–75 | `hc_north_south_eeg` n = 96, ages 31–83 | **No** — 16 such ages |

Both files are deposited. A file that was never uploaded cannot cause two uploaded files to disagree
about the membership of one cohort.

The orphan row counts (194, 96) coincide with the fMRI cohort sizes, but the contents do not: against
the fMRI files of the same size, age multisets share only 144/194 (74 %) and 51/96 (53 %). The size
match is coincidental.

**Consequence.** Every EEG cross-regional quantity reported by the paper — north-trained BAG on the
South (+5.24), south-trained BAG on the North (−2.34), MDE 6.02 / 4.54, RMSE 7.23 / 5.69 — is computed
from a file that reconciles with nothing in the release. These files reproduce the published values to
the reported precision (5.243 / 7.226 against 5.24 / 7.23; −2.345 / 5.686 against −2.34 / 5.69), so
the analysis consumed these rosters; a packaging error does not fit.

Where the transfer result is quoted as a correlation it is additionally inflated by test-cohort age
spread. Restricting `hc_north_south_eeg` to the 50–75 band that every real EEG cohort occupies moves
**R² 0.891 → 0.686** while RMSE barely changes (7.23 → 7.46) — range attenuation, with the closed-form
prediction and the empirical restriction in agreement.

**What is and is not claimed.** The identity of the 194 and 96 individuals is unknown, and the audit
does not assert that the rosters are factually wrong. What is established is narrower and sufficient:
the EEG transfer result cannot be reproduced or checked from anything in the release, and the release
is internally inconsistent about who was tested.

---

#### B6 — The HC south–north gap size is determined by the scoring convention

**Observation.** The published gap differences two models' own-cohort calibration offsets. Each
regional model is calibrated on its own cohort, so the difference confounds the between-region effect
with two calibration constants.

**Evidence.** The same subjects yield **+4.17 to +7.68 years** (EEG) and **+2.48 to +5.69 years**
(fMRI) depending only on which model scores them. The south models over-age their own healthy
controls by **+5.34** (EEG) and **+3.18** (fMRI) years — each larger than the gap being reported.

Read as calibration, the per-country healthy-control BAGs show the pattern directly:

| EEG HC north | BAG | | EEG HC south | BAG |
|---|---|---|---|---|
| Greece | −0.87 | | Argentina | +4.33 |
| Turkey | +1.07 | | Brazil | +4.35 |
| Ireland | +1.26 | | Chile | +4.64 |
| Italy | +1.72 | | Colombia | +5.03 |
| UK | +2.98 | | Cuba | +10.96 |

The clock reads near zero where it was trained and high elsewhere. fMRI behaves the same way with
smaller magnitudes.

**Consequence.** The direction survives country-level randomisation for EEG (p = 0.0079),
leave-one-country-out, and removal of the sub-threshold-MMSE controls (D3). The fMRI gap does not:
exact country randomisation gives p = 0.0536, and dropping Argentina alone costs 35 % of the effect.
**No single number should be quoted for the size of this gap.** This finding is independent of C1: B6
concerns the scoring convention, C1 concerns the roster.

A related property of the clock itself: within healthy controls, slope(BAG ~ Age) is **−0.175** (EEG)
and **−0.048** (fMRI), the regression-to-the-mean signature of age prediction. In the full sample the
slope reverses to +0.320 / +0.156 because age tracks diagnosis.

---

#### A3c — Group-difference confidence intervals use the wrong standard error

**Observation.** `compare_bags` constructs the interval as
`norm.interval(1−α, loc=mean_diff, scale=sem(np.concatenate([x, y])))`. The scale is the standard
error of the *pooled sample*, not of a *difference of means*, which requires
`sqrt(sem(x)² + sem(y)²)`.

**Evidence.** Recomputation over the four natural pairings of the deposited `hc_*` files:

| comparison | difference | deposited CI | correct CI | ratio | crosses zero? |
|---|---|---|---|---|---|
| fMRI north HC, north- vs south-scored | 3.211 | [2.37, 4.06] | [1.55, 4.87] | 1.97 | no |
| **fMRI south HC, north- vs south-scored** | 2.424 | [1.03, 3.82] | **[−0.34, 5.19]** | 1.99 | **yes** |
| EEG HC north vs south, own models | −4.263 | [−5.22, −3.31] | [−6.28, −2.25] | 2.11 | no |
| **fMRI HC north vs south, own models** | −2.481 | [−3.60, −1.36] | **[−5.09, 0.13]** | 2.33 | **yes** |

Intervals are **1.97–2.33× too narrow**. In the balanced equal-variance case the factor is provably
exactly 2.

**Consequence.** **Two** comparisons change conclusion, not one. The second is the fMRI
healthy-control south–north gap — a headline comparison. As deposited its interval excludes zero;
computed correctly it includes zero. This agrees independently with B6, which places the same
comparison at country-randomisation p = 0.0536. In the first flipped comparison, that figure's own
permutation *p* already reports non-significance, so the interval and the test disagree within the
same panel.

*Caveat.* The notebook invocation cells are empty (see D4), so the exact argument pairs passed to
`compare_bags` cannot be confirmed. The four pairings above are the natural pairings of the deposited
files.

---

#### E2 — Sign-split per-scanner rescaling destroys the compared quantity

*Scope: confined to one figure, which feeds nothing else.*

**Observation.** `minmax_by_scanner` scales positive BAG values to (0.05, 0.95) and negative values to
(−0.95, −0.05) **within each scanner**. Every scanner's extreme value therefore maps to exactly ±0.95
regardless of magnitude: a 2-year gap and a 30-year gap become the same number. The resulting axis is
still labelled "prediction error". The code additionally overwrites `Scanner_type = 1` for all China
and Japan rows.

**Evidence.** Emulating the transform destroys **98 %** of the true between-group difference:
+2.244 years → +0.037 unitless. The transformed variable is a within-scanner rank, not a prediction
error. The same cell runs 16 uncorrected pairwise permutation tests on the rescaled values, using the
`permtest` implementation that carries the A3a floor defect.

**Consequence.** No quantity read off this axis is interpretable in years, and no between-group
difference computed on it is comparable across scanners.

---

### 3.2 Moderate

#### B2 — EEG and fMRI pooled with no modality covariate

709 EEG and 1,443 fMRI rows share one design matrix with no modality indicator. Median bvFTD BAG is
9.3 (EEG) versus 19.0 (fMRI). Several countries are modality-exclusive, so modality loads onto the
country coefficients.

Adding a modality dummy raises the GII model's R² by **6.2 %**, and the dummy ranks **3rd of 6**
predictors — above three of the four disparity variables. It also produces F = 253.28, which resolves
an otherwise unexplained F = 253.39 reported in a figure caption.

#### B3 — `GINI` denotes two different variables in the same column

**Each cohort table carries two Gini columns, and the names are crossed.**

| | fine-grained column | country-constant column |
|---|---|---|
| `eeg_bag_graphs.csv` | **`GINI`** (2–3 values/country) | `GINI.1` (1/country) |
| `fmri_bag_graphs.csv` | `GINI_country` (6–10 values/country) | **`GINI`** (1/country) |

Taking "the column named `GINI`" from each table therefore pairs the EEG *varying* column with the
fMRI *constant* one. The `.1` suffix is the automatic rename applied to a duplicate header, written
into the file itself, so an upstream merge produced two columns both named `GINI`.

`GINI.1` is the correct partner and is unused. Across the three countries present in both modalities,
`fMRI.GINI == EEG.GINI.1` in 3 of 3 cases (Argentina 40.7, Chile 43.0, Colombia 54.8) and
`fMRI.GINI == EEG.GINI` in 0 of 3.

**The EEG variation tracks collection batch, not inequality.** Grouping a country's rows by `GINI`
splits them cleanly by subject-ID prefix — Turkey into `EUROLAD_IUEFM_RS` / `TUR_IUEFM_1,2` /
`TUR_MED`; Ireland into `IRL_1` / `IRL_2`; the UK into `UK_SAD` / `UK_O`. The differences are far below
the resolution of any inequality statistic: Argentina's two values differ by 0.037 points and the UK's
by 0.085, on groups of 32/29 and 4/6 people.

**Was the sub-country variation intentional?** Partly, but not as applied. The constant column equals
the current World Bank Gini for 6 of 6 countries checked, so the correct value was available. And
`fmri_bag_graphs.GINI_country` carries up to 10 values per country consistent with a World Bank year
series, so a time-matched variable was built deliberately. But it is applied to one modality only —
the model takes the fine-grained column for EEG and the constant for fMRI, discarding `GINI_country`
entirely — and **all seven sibling disparity variables hold exactly one value per country**. A
deliberate two-level design would appear in its siblings and in both arms.

**What the sub-country groups actually are: diagnosis cohorts.**

| country | `GINI` | n | diagnosis | mean BAG |
|---|---|---|---|---|
| Turkey | 41.032 | 96 | 100 % AD | +16.24 |
| Turkey | 41.572 | 53 | 100 % HC | +0.62 |
| Turkey | 41.984 | 13 | 100 % HC | +2.92 |
| Brazil | 52.608 | 32 | 100 % HC | +4.35 |
| Brazil | 52.730 | 76 | 100 % AD | +15.84 |

In **270 of 2,152 rows (12.5 %)** the inequality value is a perfect diagnosis label. Because the model
has no country column (B1), it cannot know that 41.032 and 41.572 are the same country: it sees two
places, one with a 15.6-year higher gap across a 0.95-point spread in "inequality". The splits also
carry no consistent direction — Turkey's *lowest* Gini carries its *highest* gap while Brazil's
*highest* does. Ordering cannot produce that; diagnosis can.

**Effect.** Harmonising `GINI` to one value per country: R² −5.5 % (0.4143 → 0.3916), GINI SHAP −19 %
(1.125 → 0.908), GINI MDI −39 % (0.169 → 0.103). The column drops from 25 distinct values to 14, and
the model's distinct feature vectors from 38 to 24.

**B3 alone overturns nothing and should not be quoted as though it does.** On the pooled data
(`BAG ~ GINI + MD`, n = 2,122) the coefficient moves +0.1660 → +0.1502 and the association remains
highly significant even clustered by country (p = 0.00056 → 0.0022). Its significance is as one term
in a sequence with B1 and B4: `GINI`'s apparent importance is assembled from quantities that are not
inequality — batch here, region in B1, diagnosis in B4. It is also the least costly correction
available; the correct column is in the same file.

#### B5 — The patient south–north gap is largely diagnosis composition

Within `MD = 1`, the north arm is 30.6 % MCI against 10.6 % in the south, and the south is bvFTD/AD-heavy.
Within-diagnosis south–north medians are AD +2.6, MCI +0.9, bvFTD −0.8.

Standardising the south to the north diagnosis mix moves the gap from **+2.851 to +1.813 years** — 36 %
of the effect is composition — and the bvFTD contrast reverses sign.

#### C2 — A paired comparison analysed with an unpaired test

`hc_north_north_fmri` and `hc_south_north_fmri` hold the **same 194 subjects**, scored by two different
models, and are compared as independent groups. The correct analysis is paired. Combined with A3c, the
interval for this comparison is 1.97× too narrow; the related south-cohort comparison crosses zero when
computed correctly.

---

### 3.3 Minor

#### D2 — Country constants of uncertain provenance and mixed vintage

Four country facts do not correspond to a published value for the stated country and year. Two are
consumed by the models.

| constant | stored | problem |
|---|---|---|
| China PISA | 1605 | Macao's 2022 three-domain sum. Mainland China did not sit PISA 2022. |
| Cuba Gini | present | The World Bank has no Gini for Cuba at all (66 null year-slots). |
| Greece HDI 2021 | 0.9235 | The published 2021 value is 0.887 and the series maximum is 0.908, so 0.9235 is not attainable. |
| Turkey `GINI.1` | 43.33 | Not a published single-year World Bank value. |

Vintage is mixed across countries throughout the disparity block: nearest-year matches for
`Comm_dis` spread across 2015–2020, and for `Gender_ineq` across 2014–2023. Where these constants are
consumed, correcting them **strengthens** the paper's reported associations rather than weakening
them. Rated Minor for that reason, not because the values are acceptable.

---

### 3.4 Negligible

These defects are confirmed but do not change a published number. They are recorded because several
indicate upstream process problems, and because two of them (C4, D5) mark data that is missing rather
than merely mis-stated.

**A1 — *F*-test uses the sample size as numerator degrees of freedom.** The overall-model *F* test is
evaluated as `f.sf(F, n, n−p−1)` with n = 2,152 instead of p = 5. At a null-level R² = 0.003 it returns
p = 1.6 × 10⁻⁹ where the correct value is 0.265. Every reported model *F*-p is anti-conservative.
Correct values are 3.9e-246, 7.0e-116, 5.9e-109 and 3.0e-233; the break-even R² moves 0.0025 → 0.0051.
Because the published R² sit 40–80× above both thresholds, no published significance claim changes.

**A2 — Adjusted R² over pooled CV repeats; pre-split scaling; tuning on evaluation rows.** Adjusted R²
is computed with n = 19,368 (9 pooled cross-validation repeats of ~2,152 rows). The scaler is fit on
the full matrix before cross-validation, and `BayesSearchCV` tunes on 80 % before the model is
re-cross-validated on 100 %. At these sample sizes the leakage effects are within cross-validation
noise and the adjusted-R² inflation is in the fourth decimal.

**A3a — Permutation *p*-value can return exactly 0.** `permtest` applies no +1 correction, so an
all-extreme draw returns 0.0 rather than < 1/n_perm. A *p* of exactly zero is reported where the
resolution of the test does not support it.

**A3b — Exact-enumeration branch unreachable.** The lexicographic exact branch cannot trigger at the
cohort sizes used, so it never affects a published number.

**A4 — One regression arm runs untuned.** The hyperparameter search is applied to the LAC arm but not
the non-LAC arm. Confirmed by reproduction: F = 135.91 reproduces only with the untuned estimator.
The two arms are therefore not directly comparable.

**C3 — Duplicate subject inflates a cohort count.** `COL_sub-100016` appears twice; the stated n = 89
is 88 distinct subjects.

**C4 — 30 rows carry a BAG with no chronological age.** BAG is defined as `Pred − Age`, so a BAG
without an age cannot be computed from the deposited row; the age exists upstream but is not shipped.
All 30 are South-cohort rows and all are AD or bvFTD — the groups carrying the disparity claims. They
are exactly the rows that disappear between files (`eeg_bag` 714 → 708, `fmri_bag` 1,448 → 1,424).
Completeness filters applied to `GINI` and `Sex` never screen the outcome's own inputs.

**C5 — 10 rows dropped for a blank column whose sibling is populated.** The rows are removed on a
blank macro column while the equivalent value is present in the sibling column.

**C6 — Two regression tables share a non-key index (latent).** `gini_regression` (2,152 rows) and the
GII table (2,140) are the same cohort re-ordered from row 839, minus 12 rows; index-based alignment
would scramble roughly 60 % of rows. **Not realised in the deposited code**: a search for `pd.merge`,
`.merge(`, `.join(`, `.align(` and `.reindex(` across all five notebooks and `permtest.py` returns zero
occurrences, and each notebook reads only its own CSV. Recorded as a hazard for any reuse of these
tables, not as a defect in the published results.

**D3 — Sub-threshold MMSE among healthy controls.** Three subjects with MMSE 15, 22 and 23 are labelled
healthy control. All three are in the south arm; there are none in the north. Removing them does not
overturn the EEG healthy-control gap.

**D4 — Two prediction columns, one saturating, choice unrecorded.** `fmri_nlnl_graphs.csv` carries both
`Pred` and `Predicted`. `Predicted` **saturates**: 103 distinct values for 194 rows, with 18 rows pinned
to exactly 81.844101, covering all eight largest disagreements. It nonetheless fits chronological age
*better* than the column actually used (MAE 6.48 vs 6.90). The notebook invocation cells are empty, so
no record states which column produced the published RMSE and scatter plots.
*Magnitude:* on the cohort tables the maximum absolute difference between the columns is **0.47 y**
(EEG, n = 708) and **1.68 y** (fMRI, n = 1,424), with only 4 of 1,424 fMRI rows differing by more than
1 year. Both columns correlate with BAG at ≥ 0.9998. The defect is therefore the unrecorded column
choice and the saturation, not a large numerical discrepancy.

**D5 — Identifier collisions and a null join key.** Nineteen `Country_ID` values collide across rows
with contradictory demographics; `sub-100040` appears twice as two different people (Age 53 / MMSE 15
versus Age 57 / MMSE 28). `fmri_nlnl_graphs.csv` has 194 rows but only 122 distinct ids. Separately,
the fMRI arm keys on a lowercase `id` column that is **absent from 381 of 1,424 rows**, including every
Japanese and Chinese row. Identifiers are also whitespace-padded, though the padding is applied
uniformly and does not itself collapse distinct keys.

**D6 — Empty-string missingness sentinels.** Missing values are encoded as empty strings in 11 of 19
files, so affected columns load as object dtype under a naive read. Extent includes 77 of 714 blank
`eeg_bag.Educ`, and in `fmri_bag` 12 blank `Sex`, 24 blank `Age` and 69 blank `years_education`. The
columns parse numerically under a default `read_csv`, so the risk is to downstream reuse rather than to
the published models, which do not read these tables.

**E1 — Missing sex silently coded female.** `gender = 'male' if row['gender'] == 0 else 'female'` — the
`else` branch swallows NaN, because `NaN == 0` is False. Three rows are visible in the deposited data
labelled "HC north female"; `fmri_bag_graphs.csv` holds 11 further sex-NaN rows that would be mislabelled
the same way. The affected rows are removed upstream by C5 before reaching any regression.

**E3 — Scanner metadata cannot verify the analysis it supports.** `scanners` holds 2,739 rows with **no
subject key** and 1,327 duplicate rows (48 %). The header reads `eyes(1=open, 0=closed)` but the values
are 1.0 (n = 1,154) and 2.0 (n = 1,262) plus 323 blanks, with **no zeros** — 46 % of rows carry a value
the header declares impossible. The header reads `Sex (female=1)` but values are again 1.0/2.0. The
diagnosis vocabulary (CN/FTD) does not match the cohort tables (HC/bvFTD/MCI). The paper reports an
eyes-open/eyes-closed sensitivity analysis with exact group sizes that cannot be reproduced from this
file.

---

## 4. Additional defects, unrated

These affect reproducibility and the interpretation of the findings above, but are not assigned a
severity because their effect on a published number cannot be determined from the deposit.

1. **The release omits participants it analyses.** `eeg_nlnl_graphs.csv` holds 42 of its 147 IDs absent
   from `eeg_bag_graphs.csv` (TUR 21, IRL 14, UK 6, GRE 1); `eeg_laclac_graphs.csv` holds 12 more
   (COL 6, BRA 3, CHI 2, CALI 1); `fmri_laclac_graphs.csv` holds 6. The northern fMRI count cannot be
   measured because `id` is null for 72 of its 194 rows (D5). The cohort tables also disagree on
   healthy-control counts: `eeg_bag_graphs` labels 118 north / 117 south against the 147 / 89 the
   cohort files carry. This constrains how C1 must be read.
2. **A further, unshipped model fit sits behind the regression tables.** BAG values in the regression
   tables have **zero** overlap with any of the eight `hc_*` files (0/118, 0/112, 0/144, 0/144) even
   though the group means align.
3. **`Combat_alternative.ipynb` reads an input that was never deposited** (`fmri_scanners.csv`). That
   analysis cannot be reproduced.
4. **Invocation cells are empty** in `Regression.ipynb` and `Group_diff.ipynb`; both contain only
   function definitions. Nothing on record states which arguments produced the published figures.
5. **A `Scanner_type` collision between China and Japan** cannot be assessed, because it requires the
   undeposited `fmri_scanners.csv`.

---

## 5. Effect on the published claims

| claim | status | driving findings |
|---|---|---|
| Socioeconomic inequality (Gini) is among the most influential predictors of brain-age gap | **Not supported** | B1, B3, B4 |
| Larger gender inequality is associated with higher brain-age gaps | **Not supported** | D1, B1 |
| The models explain ~40 % of brain-age gap variance (as a disparity result) | **Not supported** | B4 |
| EEG cross-regional generalisation figures | **Cannot be checked from the release** | C1 |
| Quantities read off the harmonised axis | **Not supported** | E2 |
| Brain-age gap tracks neurocognitive disorder | **Supported**, and strengthened | B4 |
| Brain-age models transfer across regions with bounded error (MDE / RMSE) | **Supported** | — |
| Healthy controls in the Global South show larger brain-age gaps (EEG) | **Supported in direction only**; size unidentified | B6, C1 |
| Patient south–north gap | **Weakened** — one third is diagnosis composition | B5 |
| Reported confidence intervals on group differences | **Not supported** — 1.97–2.33× too narrow, two flip across zero | A3c, C2 |

**The two failures are of different kinds, and the remedies differ.** The Gini claim fails by
**confounding**: inequality is nearly the region variable in this sample, and adding the paper's own
`LAC` dummy zeroes the coefficient. Only a different sample — more countries, or within-country
variation in inequality — can address it. The gender-inequality claim fails by a **wrong value**: the
one country that made the variable look independent of region carries a number from a different index.
Correcting D1 disposes of the second; it does nothing for the first.

**What the deposited data still supports.** As description, the regional observation holds: brain-age
gaps are larger in these southern cohorts, and for EEG this survives country-level randomisation
(p = 0.0079). What the data cannot support is the causal reading — that inequality is the driver.
Nothing in the deposit distinguishes inequality from any other quantity that differs between wealthy
northern countries and Latin America: healthcare access, education, air quality, scanner hardware,
recruitment, and volunteer selection. The position taken here is that the association is
**unidentified**, not that it is false.

---

## 6. Limitations

1. **Correcting the grain does not validate the significance test.** Country-grain inference yields an
   honest *p*-value; it does not remove the confounding described in B1. Several surviving *p*-values
   sit near their randomisation floors (0.0040 EEG, 0.0179 fMRI) because there are not enough countries
   to produce a smaller value. That is a floor imposed by the design, not a measure of strength.
2. **This is not a sample-size objection.** See B1. The verdict rests on three independent failures of
   stability — sign reversal within Latin America, flat non-monotone SHAP, negative whole-country
   hold-out — not on the count of 15.
3. **Two deliberate deviations from the notebooks** are described in §2. They apply identically to both
   arms of every paired comparison.
4. **Argument pairs for `compare_bags` cannot be confirmed** because the invocation cells are empty
   (D4). The A3c pairings are the natural pairings of the deposited files.
5. **Where a defect implies a value is wrong, the correct value is not always recoverable** from the
   deposit — notably the identity of the C1 rosters and the provenance of the D2 constants.

---

## References

1. Moguilner, S. et al. Brain clocks capture diversity and disparities in aging and dementia across
   geographically diverse populations. *Nature Medicine* **30**, 3646–3657 (2024).
   doi:10.1038/s41591-024-03209-x
2. Deposited code and data. OSF, https://osf.io/8zjf4/ (`analysis_v2.zip`).
3. UNDP. *Human Development Report 2021/22*, statistical annex Table 5 (Gender Inequality Index):
   Turkey 0.272.
4. World Economic Forum. *Global Gender Gap Report 2021*: Turkey 0.638, rank 133/156.
5. UNDP HDR composite indices, Gender Inequality Index time series 1990–2023 (5,067 country-year
   records), via https://ourworldindata.org/grapher/gender-inequality-index-from-the-human-development-report
6. World Bank. `SI.POV.GINI` (Gini index) and `SH.DTH.COMM.ZS` (cause of death, communicable diseases).
7. OECD. *PISA 2022 Results*, Macao (China) and China participation.
