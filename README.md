# Virtual Metrology for PVD Thin Films: Modeling AlCu and WTi Wafer Thickness Profiles Across Production Regimes

Can tool sensors track the deposited thickness of sputtered **AlCu** and **WTi** thin films across 17 wafer sites, and how well do sensor models generalize across unseen production stretches?

This project investigates thin film thickness variation and virtual metrology (VM) using industrial magnetron sputtering data from Infineon Technologies Austria (Mević et al., 2025) for **AlCu** (`3,672` wafers, `95` sensors) and **WTi** (`1,650` wafers, `108` sensors). Instead of relying on standard random splits (which let models interpolate between adjacent wafers in the same chamber run), this study tests how well tool sensors capture **mean thickness level versus spatial profile shape** across **contiguous production blocks** and **forward ordered stretches**, using paired block bootstrap confidence intervals and run to run (R2R) metrology lag simulations.

---

## Summary

- **Process and target decomposition:** Auditing `6,588` raw wafers identified `1,174` carried forward duplicate metrology reads (`24%`) in AlCu and near constant sensors spiking to `187,523 SD` across regime shifts. Decomposing standardized 17 site wafer thickness profiles separates a fast fluctuating **mean thickness level (`PC1`: `70.0%` AlCu, `90.1%` WTi)** from slower drifting **spatial uniformity modes (`PC2` to `PC4`)**, matching rapid plasma and power fluctuations versus gradual chamber and target wear.
- **Leakage controlled benchmarking:** Evaluated linear (`Ridge` with `[-5, 5]` spike clipping) and tree ensemble (`Random Forest`, `LightGBM`, `XGBoost`, plus 4 score `PCA` regressors) models across 5 seed random splits, an ordered forward split (final `20%`), and 5 fold leave one block out splits with `50` row boundary buffers and `1,000` paired `100` row block bootstrap resamples.

| Evaluation Regime | AlCu (`LightGBM`) | WTi (`LightGBM`) |
| :--- | :---: | :---: |
| **Random 80/20 split** *(interpolates adjacent wafers)* | $R^2 = 0.73$, NRMSE $= 0.50$ | $R^2 = 0.72$, NRMSE $= 0.52$ |
| **Held out production blocks** *(5 block leave one block out)* | $R^2 = 0.28$, NRMSE $= 0.78$ | $R^2 = 0.18$, NRMSE $= 0.82$ |
| **Forward split** *(train early ~80%, test final 20%)* | $R^2 = 0.13$, NRMSE $= 0.86$ | $R^2 = 0.19$, NRMSE $= 0.91$ |
| **R2R feedback on held out blocks** *(0 wafer / 10 wafer metrology lag)* | $R^2 = 0.54$ / $0.31$ | $R^2 = 0.63$ / $0.37$ |

*NRMSE = RMSE divided by each target's standard deviation, averaged across all 17 wafer sites (`1.0` matches predicting the training mean; lower is better).*

![Skill lost under shift](figures/step4_gap.png)

### Key Takeaways

1. **Random wafer shuffling overstates predictive skill roughly twofold.** Across unseen contiguous blocks, error reduction over the baseline mean drops from about 48 to 49% (random) to **21 to 23%** (blocks) and **13% (AlCu) / 27% (WTi)** on the forward stretch.
2. **Tool sensors track mean wafer thickness, not spatial profile shape.** On unseen stretches, models keep partial skill on `PC1` (and AlCu's primary spatial gradient `PC2`), while higher spatial modes (`PC3`, `PC4`) sit at or near zero skill. Predicting just 4 PCA scores matches 17 separate models within `0.02` NRMSE.
3. **Nonlinear tree ensembles outperform linear baselines under regime shift.** Paired 95% block bootstrap CIs show `LightGBM`, `XGBoost`, and `Random Forest` are tied within block variance, whereas `Ridge` ($\alpha=10$) loses all measurable skill on WTi blocks.
4. **Run to run (R2R) feedback recovers accuracy only when metrology lag is short.** Correcting predictions with the residual of the last 5 measured wafers raises held out block $R^2$ to `0.54` (AlCu) and `0.63` (WTi) at zero lag (`d0`), but most of that gain fades once metrology delay reaches `10` to `20` wafers.
5. **Signal concentrates in collinear sensors, but cross block drift prevents fixing a minimal sensor set.** Gain importance is moderately consistent across blocks (Spearman `0.83` AlCu, `0.73` WTi) and shared across near duplicate channels ($r = 0.95$ to $1.00$); the top 10 to 20 sensors match full set accuracy within block variance.

**Scope and non claims:** Uncalibrated sensors alone ($R^2 = 0.13$ to $0.28$ on unseen stretches) cannot replace physical metrology. Because sensor names, units, timestamps, and chamber IDs are missing from the public dataset, this work makes no physical root cause claims about individual sensor channels (see Section 9).

---

## Contents

1. [PVD Thin Film Background](#1-pvd-thin-film-background)
2. [The Dataset](#2-the-dataset)
3. [Data Audit, Cleaning & Robustness](#3-data-audit-cleaning--robustness)
4. [Target Structure: Mean Deposition Level vs. Spatial Profile](#4-target-structure-mean-deposition-level-vs-spatial-profile)
5. [Evaluation Design](#5-evaluation-design)
6. [Models](#6-models)
7. [Results](#7-results)
8. [Process Hypotheses & Negative Results](#8-process-hypotheses--negative-results)
9. [Limitations and What Is (Not) Claimed](#9-limitations-and-what-is-not-claimed)
10. [Reproduction & Repository Structure](#10-reproduction--repository-structure)
11. [References & License](#11-references--license)

---

## 1. PVD Thin Film Background

- **Sputter deposition physics:** In semiconductor metallization, thin metal films are deposited using magnetron physical vapor deposition (PVD), where plasma ions bombard a solid target in high vacuum and ejected atoms condense onto the wafer. Mean deposition rate and across wafer thickness uniformity depend on process settings (power, bias voltage, current, gas flow, chamber pressure, substrate temperature) as well as slower chamber wear such as target erosion ("racetrack" wear) and shield buildup (Mević et al., 2025).
- **AlCu vs. WTi thin films:** Aluminum copper (**AlCu**) alloys serve as low resistivity interconnect wiring (where thickness controls line resistance and electromigration margin), while tungsten titanium (**WTi**) alloys act as diffusion barrier and adhesion layers preventing aluminum and silicon from mixing in contact stacks. Because the public dataset omits device stack details, both materials are modeled separately without assuming specific film thicknesses.
- **Virtual metrology (VM) and run to run (R2R) control:** Physical multi point thickness measurement slows wafer throughput, so fabs physically measure only a subset of wafers. VM estimates wafer thickness from tool sensor summaries to flag process excursions or feed R2R controllers.
- **Why contiguous validation matters:** Wafers processed sequentially in the same chamber share thermal, vacuum, and target wear states. Random train and test shuffling places neighboring wafers across the split, rewarding local interpolation rather than true generalization to an unseen production campaign.

---

## 2. The Dataset

| | |
| :--- | :--- |
| **Source** | *Advanced Process Control and Statistical Process Control Data for Thickness Prediction of AlCu and WTi Metal Layer in Semiconductor Manufacturing*, Mević, Laber, Krivić (University of Sarajevo, Infineon Technologies Austria), Zenodo v1, 2025 |
| **DOI & License** | [10.5281/zenodo.16881338](https://doi.org/10.5281/zenodo.16881338) (CC BY 4.0) |
| **Period** | 2021 to 2023 (per the dataset authors' related paper) |
| **Files** | `X_pvd_AlCu.csv`, `Y_pvd_AlCu.csv`, `X_pvd_WTi.csv`, `Y_pvd_WTi.csv` (14.8 MB total) |
| **Related paper** | Mević, Laber, Krivić (2025), *Application of Multi-Output Regression and Feature Selection Methods in Semiconductor Manufacturing*, ECAI 2025, [doi:10.3233/FAIA251482](https://doi.org/10.3233/FAIA251482) |

- **Inputs (`X`):** Per wafer summary values of internal tool sensor traces (`Sensor_1 ... Sensor_N`, representing signals such as gas flows, temperatures, voltages, and currents per the Zenodo description). Sensors are anonymized and differ between AlCu and WTi, so materials are never pooled.
- **Targets (`Y`):** Measured film thickness at 17 wafer sites (`RAW_VALUE_t_1 ... RAW_VALUE_t_17`). Site coordinates and physical units are omitted, and columns appear scaled per site, so points are referenced by index (`1..17`) and errors are reported in dimensionless standard deviation units.
- **Raw size and missing metadata:** AlCu has `4,848 wafers x 97 sensors`; WTi has `1,740 wafers x 108 sensors`. Timestamps, wafer or lot IDs, chamber labels, and physical sensor names are omitted. While the authors' workshop paper ([Mević, 2025](https://ceur-ws.org/Vol-4017/paper_44.pdf)) describes fab data across 16 chambers and 6 PVD tools with maintenance cycles, its sample counts differ and these Zenodo files carry no chamber labels.
- **Row sequence and benchmark check:** `PC1` of the targets shows lag 1 autocorrelation of `0.53` (AlCu) and `0.73` (WTi) in file order versus `~0` when shuffled, confirming sequential wafer order; without timestamps, this repository uses `"row order"` and `"blocks"` rather than time. On a single 80/20 random split, Mević et al. (2025) report XGBoost $R^2$ of `~0.71` (AlCu) and `~0.67` (WTi), matching the `0.72` to `0.73` random split baselines here.

---

## 3. Data Audit, Cleaning & Robustness

Cleaning is executed per material in `notebooks/00_data_audit_{AlCu,WTi}.ipynb`:

| Step | Physical / Metrology Rationale | AlCu | WTi |
| :--- | :--- | :---: | :---: |
| Drop all zero target row | Zero thickness across all 17 sites indicates a failed metrology read | 1 row | 1 row |
| Drop consecutive duplicate `Y` rows | Identical 17 point thickness vectors across changing sensor rows indicate carried forward metrology values | **1,174 rows (24% of raw)** | 86 rows |
| Drop near constant sensors ($\ge 99\%$ single value) | Inactive or clamped channels carrying no process signal | 2 (`Sensor_58`, `Sensor_63`) | 0 |
| Drop isolated target outliers ($\|z\| > 5$ with normal sensors and no neighbor outliers) | Isolated metrology or entry glitches rather than real process excursions | 1 row | 3 rows |
| **Cleaned result** | | **3,672 x 95** | **1,650 x 108** |

About 29 AlCu rows repeat a *non adjacent* earlier thickness vector and were kept as plausible coincidences. Cleaning rules use unsupervised statistics applied before splitting.

**Robustness check (`clean/*_full.csv`, `[S11.1]`):** Because deduplication removes 24% of AlCu rows, main baselines were re run with only the all zero row removed (random split seed 0 / 5 block mean, error relative to `mean`):

| | random clean | random full | block clean | block full |
| :--- | :---: | :---: | :---: | :---: |
| AlCu `lgbm` | 0.56 | 0.57 | 0.77 | 0.79 |
| AlCu `ridge` | 0.62 | 0.71 | 0.84 | 0.88 |
| WTi `lgbm` | 0.55 | 0.57 | 0.79 | 0.83 |

Split rankings and tree over linear ordering are unchanged; retained repeated labels act as target noise and penalize linear `Ridge` most.

---

## 4. Target Structure: Mean Deposition Level vs. Spatial Profile

In `notebooks/01_profile_st_{AlCu,WTi}.ipynb`, each of the 17 standardized thickness sites was decomposed via PCA to separate wafer wide deposition rate fluctuations from across wafer spatial uniformity variations:

![PCA structure of the targets, AlCu](figures/AlCu_step1.png)
![PCA structure of the targets, WTi](figures/WTi_step1.png)

| Variance explained | PC1 (Mean Level) | PC2 | PC3 | PC4 | PC1 to PC4 | Slow variance share (PC1 / PC2 / PC3 / PC4) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **AlCu** | **70.0%** | 17.5% | 5.5% | 3.6% | **96.6%** | `0.15` / `0.41` / `0.70` / `0.76` |
| **WTi** | **90.1%** | 3.8% | 3.1% | 1.8% | **98.8%** | `0.35` / `0.45` / `0.55` / `0.64` |

- **Common deposition level (`PC1`):** All 17 loadings share the same sign and correlate with wafer mean thickness at `0.99` (AlCu) and `1.00` (WTi), showing that most wafer to wafer variance is uniform thickening or thinning across the entire wafer.
- **Spatial profile shape (`PC2` to `PC4`):** Higher modes capture across wafer spatial gradients (for example, sites `1` to `4` covarying partly independently in AlCu `PC2`).
- **Fast versus slow dynamics:** Measuring variance retained after a 50 row rolling average shows that mean thickness (`PC1`) fluctuates rapidly from wafer to wafer (`0.15` AlCu, `0.35` WTi), whereas spatial uniformity modes (`PC2` to `PC4`) evolve much more slowly (`0.41` to `0.76`), matching gradual geometric and chamber drift.

---

## 5. Evaluation Design

**Splits** (`notebooks/02_models_and_experiments.ipynb`, every contiguous split enforces a 50 row exclusion buffer between train and test rows, verified by assertion):

| Split | What it does | What it measures |
| :--- | :--- | :--- |
| **Random** (5 seeds, 80/20) | Shuffled train and test sets | Optimistic case: test wafers have immediate training neighbors |
| **Forward** (1 split) | Train on earliest ~80% of rows, test on final 20% (`735` rows AlCu, `330` WTi) | Closest to deployment: predict a later stretch from earlier runs |
| **Leave one block out** (5 contiguous blocks) | Each block is tested once; remaining blocks minus 50 buffer rows at each boundary train the model | Generalization to an unseen stretch (easier than strict forward prediction because later blocks can inform earlier ones) |

**Metric and leakage control:** Primary metric is **NRMSE** (site wise RMSE divided by each target's global standard deviation, averaged across all 17 sites, where `1.0` matches predicting the training mean and lower is better). Target standardization ($\mu, \sigma$) and PCA decompositions inside `*_pca4` models are fit strictly on training rows.

**Sensor step change clipping:** Certain sensors remain nearly constant during training (`Sensor_61` in AlCu: training SD `4.7e-6`, jumping to `187,523` SDs in the forward test set; `Sensor_46` in WTi: jumping to `5,487` SDs). Unclipped `Ridge` explodes (NRMSE `55` to `235`), so standardized inputs are clipped to `[-5, 5]` for linear models.

---

## 6. Models

| Name | Description |
| :--- | :--- |
| `mean` | Always predicts the training mean (zero skill baseline) |
| `ridge` | Standardize, clip to `[-5, 5]`, `Ridge(alpha=10)` |
| `ridge_a1000` | Same with `alpha=1000` (best inner CV value) |
| `rf` | Random Forest (200 trees), 17 sites jointly |
| `lgbm` | 17 separate LightGBM models (200 trees, learning rate `0.05`) |
| `xgb` | 17 separate XGBoost models (200 trees, depth `4`) |
| `lgbm_pca4`, `rf_pca4` | Predict the top 4 training PCA scores of `Y`, then inverse transform back to 17 sites |

Default settings with fixed seeds are used throughout (hyperparameter tuning failed to generalize across stretches; see Section 8).

---

## 7. Results

Every number below maps to a logged ID (`[S4.1]` to `[S16.1]`) in `results/results_log_{AlCu,WTi}.md` or `results/results_tables.md`.

### 7.1 Model comparison across splits `[S4.1, S4.3]`

![Skill lost under shift](figures/step4_gap.png)

**Table 1A: AlCu** (`random` = mean of 5 seeds, `block` = mean of 5 blocks, `forward` = last 20% stretch)

| Model | NRMSE random | NRMSE forward | NRMSE block | $R^2$ random | $R^2$ forward | $R^2$ block |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `mean` | 0.98 | 0.98 | 1.02 | 0.00 | -0.10 | -0.19 |
| `ridge` | 0.60 | 0.93 | 0.85 | 0.61 | -0.07 | 0.13 |
| `ridge_a1000` | 0.75 | 0.95 | 0.89 | 0.40 | -0.05 | 0.08 |
| `rf` | 0.54 | 0.89 | 0.80 | 0.69 | 0.08 | 0.25 |
| `lgbm` | **0.50** | **0.86** | **0.78** | **0.73** | 0.13 | **0.28** |
| `xgb` | 0.54 | **0.86** | **0.78** | 0.69 | 0.12 | **0.28** |
| `lgbm_pca4` | 0.51 | **0.86** | 0.79 | 0.72 | **0.14** | 0.27 |
| `rf_pca4` | 0.56 | 0.89 | 0.80 | 0.67 | 0.07 | 0.25 |

**Table 1B: WTi**

| Model | NRMSE random | NRMSE forward | NRMSE block | $R^2$ random | $R^2$ forward | $R^2$ block |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `mean` | 1.00 | 1.24 | 1.03 | 0.00 | -0.41 | -0.27 |
| `ridge` | 0.58 | 0.99 | 1.05 | 0.65 | 0.06 | -0.46 |
| `ridge_a1000` | 0.66 | 0.96 | 0.88 | 0.56 | 0.14 | 0.06 |
| `rf` | 0.54 | **0.86** | **0.80** | 0.71 | **0.28** | **0.22** |
| `lgbm` | **0.52** | 0.91 | 0.82 | 0.72 | 0.19 | 0.18 |
| `xgb` | 0.53 | 0.91 | 0.81 | 0.71 | 0.20 | 0.20 |
| `lgbm_pca4` | **0.52** | 0.89 | 0.81 | **0.73** | 0.23 | 0.19 |
| `rf_pca4` | 0.54 | **0.86** | **0.80** | 0.70 | 0.27 | 0.21 |

- **Relative error (`lgbm` vs `mean`, `[S4.3]`):** `0.51` random, `0.87` forward, `0.77` block in AlCu; `0.52` random, `0.73` forward, `0.79` block in WTi. WTi's forward ratio (`0.73`) reflects a downward thickness shift in the final stretch that degrades `mean` to NRMSE `1.24` ($R^2 = -0.41$).
- **Block to block variation (`[S4.4]`):** LightGBM relative error spans `0.71` to `0.87` across AlCu blocks and `0.65` to `0.98` across WTi blocks (near zero skill in WTi block 0).
- **Linear models:** `ridge` (`alpha=10`) loses all skill on WTi blocks; heavy regularization (`alpha=1000`) retains weak skill (`0.88` vs `1.03`) but still trails tree ensembles.

### 7.2 Confidence intervals on held out blocks `[S7.1, S7.2]`

Out of fold block predictions were resampled in contiguous 100 row chunks (1,000 paired resamples) to preserve serial wafer correlation:

**Table 3: Held out block NRMSE with 95% bootstrap CI**

| Material | Model | NRMSE | 95% CI | Paired Difference vs `lgbm` |
| :--- | :--- | :---: | :---: | :---: |
| AlCu | `mean` | 1.026 | `[0.978, 1.078]` | `-0.237 [-0.281, -0.192]` |
| AlCu | `ridge` | 0.864 | `[0.800, 0.921]` | `-0.075 [-0.111, -0.040]` |
| AlCu | `rf` | 0.813 | `[0.754, 0.870]` | `-0.023 [-0.042, -0.005]` |
| AlCu | `lgbm` | **0.790** | `[0.737, 0.843]` | |
| AlCu | `xgb` | 0.793 | `[0.740, 0.848]` | `-0.003 [-0.009, +0.002]` *(tied)* |
| WTi | `mean` | 1.046 | `[0.933, 1.144]` | `-0.211 [-0.314, -0.103]` |
| WTi | `ridge` | 1.104 | `[0.921, 1.265]` | `-0.267 [-0.415, -0.118]` |
| WTi | `rf` | **0.817** | `[0.702, 0.940]` | `+0.019 [-0.015, +0.049]` *(tied)* |
| WTi | `lgbm` | 0.835 | `[0.737, 0.936]` | |
| WTi | `xgb` | 0.827 | `[0.733, 0.917]` | `+0.008 [-0.009, +0.026]` *(tied)* |

*Note: Intervals capture sampling variation within these five blocks, not variance across alternative block boundaries or model seeds.*

### 7.3 Mean level vs. spatial profile shape `[S6.1]`

Projecting block predictions onto the PCA modes of Section 4 (error relative to `mean`, where `1.0` = zero skill):

| Held out blocks, `lgbm` | PC1 (Mean Level) | PC2 | PC3 | PC4 |
| :--- | :---: | :---: | :---: | :---: |
| AlCu | **0.70** | **0.74** | 1.00 | 1.04 |
| WTi | **0.73** | 0.99 | 1.27 | 0.94 |
| *Random split, AlCu* | *0.53* | *0.32* | *0.48* | *0.54* |
| *Random split, WTi* | *0.50* | *0.56* | *0.62* | *0.59* |

Random splits make across wafer profile shape look predictable (`0.32` to `0.62`), whereas held out stretches retain skill only on `PC1` (and AlCu's `PC2`). Predicting just 4 PCA scores (`lgbm_pca4`, `rf_pca4`) matches 17 separate models within `0.02` NRMSE at one quarter of the model count.

### 7.4 Wafer level thickness profiles

![Good, typical and poor wafers, AlCu](figures/step5_hero_AlCu.png)
![Good, typical and poor wafers, WTi](figures/step5_hero_WTi.png)

*Standardized actual versus predicted 17 site wafer profiles at the 10th, 50th, and 90th percentile of error (`lgbm`, held out blocks).*

### 7.5 Run to run (R2R) feedback & metrology delay `[S9, S10]`

1. **Static offset from the first $k$ wafers of a block (`[S9.1]`):** Subtracting the mean residual of the first $k$ wafers hurts on average (`lgbm` NRMSE at $k = [0, 5, 20, 50]$: `[0.788, 0.871, 0.831, 0.798]` in AlCu; `[0.825, 1.015, 0.829, 0.791]` in WTi). Early wafers fail to represent an entire campaign because `PC1` fluctuates continuously rather than shifting once per block.
2. **Rolling 5 wafer feedback with metrology lag (`[S10.1, S10.2]`):** Adds the mean residual of the 5 most recent measured wafers arriving with queue lag `dK` wafers (first 50 rows of each block excluded from scoring):

![Feedback delay](figures/step4_delay.png)

**Table 2: Held out block NRMSE ($R^2$)**

| Material, model | none | d0 | d5 | d10 | d20 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| AlCu `lgbm` | 0.79 (0.26) | **0.63 (0.54)** | 0.74 (0.38) | 0.77 (0.31) | 0.78 (0.30) |
| AlCu `rf` | 0.81 (0.24) | 0.68 (0.48) | 0.79 (0.29) | 0.82 (0.23) | 0.83 (0.22) |
| AlCu `ridge` | 0.84 (0.13) | **0.63 (0.54)** | 0.73 (0.38) | 0.77 (0.32) | 0.78 (0.30) |
| AlCu feedback only | 1.02 (-0.20) | 0.90 (0.08) | 1.03 (-0.20) | 1.06 (-0.28) | 1.08 (-0.31) |
| WTi `lgbm` | 0.82 (0.18) | 0.55 (0.63) | 0.66 (0.46) | 0.72 (0.37) | 0.77 (0.29) |
| WTi `rf` | 0.80 (0.23) | **0.54 (0.65)** | **0.65 (0.48)** | **0.71 (0.38)** | 0.77 (0.28) |
| WTi `ridge` | 1.05 (-0.45) | 0.63 (0.51) | 0.81 (0.20) | 0.87 (0.07) | 0.91 (0.00) |
| WTi feedback only | 1.03 (-0.24) | 0.73 (0.36) | 0.96 (-0.08) | 1.05 (-0.31) | 1.07 (-0.34) |

- `d0` represents an idealized upper bound assuming 100% inline metrology with zero queue lag; by `d10`, remaining NRMSE gain over uncalibrated `lgbm` drops to `0.017` (AlCu) and `0.109` (WTi) `[S10.3]`.
- Once feedback tracks mean level offset in AlCu, linear `ridge` matches `lgbm` (`0.63` vs `0.63`). In WTi, stronger `PC1` persistence allows feedback alone (`0.73`) to outperform uncalibrated sensors (`0.82`), while combining both reaches `0.54` to `0.55`.

### 7.6 Sensor importance & coverage limits `[S13]`

![Sensor importance, AlCu](figures/step6_importance_AlCu.png)
![Sensor importance, WTi](figures/step6_importance_WTi.png)
![Error vs number of sensors, AlCu](figures/step6_topk_AlCu.png)
![Error vs number of sensors, WTi](figures/step6_topk_WTi.png)

- **Stability and collinear channels (`[S13.1, S13.3]`):** Block level gain importance achieves Spearman `0.83` (AlCu) and `0.73` (WTi), with `66%` top 5 overlap. Top sensors include near duplicate channels (`Sensor_31`/`Sensor_34` at $r = 1.00$ and $r = 0.95$ with `Sensor_79` in AlCu; `Sensor_15`/`Sensor_17` and `Sensor_21`/`Sensor_22` at $r = 1.00$ in WTi), splitting importance across redundant signals.
- **Top $k$ subsets (`[S13.5]`):** Mean held out block NRMSE (sensors ranked strictly inside each training set):

| $k$ | 3 | 5 | 10 | 20 | 40 | all |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **AlCu** | 0.825 | **0.779** | 0.819 | 0.805 | 0.794 | 0.788 (95) |
| **WTi** | 0.869 | 0.912 | **0.827** | 0.839 | 0.827 | 0.812 (108) |

  While 10 to 20 sensors approach full set accuracy, non monotonic jumps (`0.779` to `0.819` in AlCu) and `0.10` block to block swings prevent claiming a sharp minimal subset size.
- **Learning curves (`[S13.6]`):** Block error plateaus from 75% to 100% of training rows (`0.787` vs `0.788` in AlCu; `0.827` vs `0.813` in WTi) while training error stays far lower (`0.27` AlCu, `0.15` WTi), confirming that unseen chamber or process regimes, rather than wafer count, limit generalization.

---

## 8. Process Hypotheses & Negative Results

Pre specified decision rules tested and rejected several physical and modeling hypotheses:

| Hypothesis / Experiment | Outcome | Decision |
| :--- | :--- | :--- |
| **Sputter target life sawtooth check (`[S16.1]`)** *(searching for ramp and reset target erosion counters)* | Top candidates (`figures/sawtooth_candidates_*.png`) were step or on/off signals misaligned with `PC1` (a coarse threshold missed minor sawteeth in `Sensor_13`) | No target life counter claimed |
| **Multi wafer thermal and conditioning history (`[S15.1]`)** *(5 and 20 wafer sensor means & deltas)* | Block NRMSE shifted `0.797` to `0.789` (AlCu) and `0.817` to `0.824` (WTi), missing the `>= 0.03` threshold | Not adopted |
| **Static campaign offset (`[S9.1]`)** *(first $k \le 50$ wafers per block)* | Degraded average block error for $k = 5, 20$ (Section 7.5) | Not adopted |
| **Hyperparameter tuning (`[S12.2]`)** *(Optuna, 20 trials on 4 inner blocks)* | AlCu forward `0.861` to `0.846`; WTi worsened `0.892` to `0.944` despite inner CV gains | Kept defaults |
| **Ridge $\alpha$ grid (`[S12.1]`)** | Hit grid boundary at `alpha=1000` | Reported `ridge_a1000` alongside `ridge` |

---

## 9. Limitations and What Is (Not) Claimed

- **Modest uncalibrated accuracy:** $R^2$ of `0.13` to `0.28` on unseen stretches shows sensors alone do not explain most thickness variation across process regimes.
- **Unverified sequence and buffer choice:** Row order is inferred from autocorrelation; missing timestamps and chamber IDs mean blocks could reflect time, chambers, or product campaigns. Leave one block out trains on rows both before and after each test block (making the forward split the stricter deployment proxy), and the 50 row buffer width was not swept.
- **Idealized metrology feedback and single run evaluation:** Feedback experiments assume 100% wafer metrology at a fixed lag rather than sparse sampling, and bootstrap CIs reflect resampling within five fixed blocks.

| Supported by These Results | Not Supported |
| :--- | :--- |
| Multi site thickness prediction across random, forward, and block splits with paired bootstrap CIs | Time, drift, chamber, or maintenance attribution (no timestamps or chamber labels) |
| Decomposition of standardized profiles into wafer mean level (`PC1`) vs. spatial uniformity (`PC2` to `PC4`) | Thickness error in nm, `%` non uniformity, spec limit pass or fail, or radial wafer map patterns |
| Equivalence of 4 PCA score regressors and 17 separate models | Physical root cause attribution (all sensor channels are anonymized) |
| R2R residual feedback as an upper bound recovery that decays rapidly with metrology lag | Claiming VM alone can replace physical thin film metrology |

---

## 10. Reproduction & Repository Structure

1. **Data:** Cleaned datasets are included in `clean/`. To re run the initial audit from scratch, download the four v1 CSVs (`X_pvd_{AlCu,WTi}.csv`, `Y_pvd_{AlCu,WTi}.csv`) from [Zenodo (`10.5281/zenodo.16881338`)](https://doi.org/10.5281/zenodo.16881338) into `dataset_raw/`.
2. **Dependencies:** `pip install -r requirements.txt` (`numpy`, `pandas`, `scipy`, `scikit-learn`, `lightgbm`, `xgboost`, `optuna`, `matplotlib`, `seaborn`, `tabulate`).
3. **Execution order (from `notebooks/`):**
  1. `00_data_audit_{AlCu,WTi}.ipynb` writes cleaned CSVs to `clean/` (requires `dataset_raw/`).
  2. `01_profile_st_{AlCu,WTi}.ipynb` generates target PCA structure and persistence plots.
  3. `02_models_and_experiments.ipynb` (run once with `MAT = "AlCu"`, once with `MAT = "WTi"`) runs splits, CIs, feedback, and ablations, writing `results/results_log_{MAT}.md` and prediction caches (`results/preds_{MAT}.pkl`).
  4. `03_summary_tables_and_figures.ipynb` builds `results/results_tables.md`, `results/RESULTS_ALL.md`, and summary plots.

```text
├── dataset_raw/                               # Raw Zenodo v1 CSVs (not committed; download via Zenodo DOI)
├── clean/                                     # Cleaned datasets + *_full.csv (zero row robustness baseline)
├── notebooks/
│   ├── 00_data_audit_{AlCu,WTi}.ipynb         # Auditing, deduplication, outlier & constant sensor filtering
│   ├── 01_profile_st_{AlCu,WTi}.ipynb         # Target PCA decomposition, correlation heatmap, and persistence
│   ├── 02_models_and_experiments.ipynb        # Splits, baselines, PCA models, bootstrap CIs, feedback, ablations
│   └── 03_summary_tables_and_figures.ipynb    # Summary Markdown tables and comparison plots
├── results/
│   ├── results_log_{AlCu,WTi}.md              # Full logged numeric outputs with IDs [S1.1] to [S16.1]
│   ├── results_tables.md                      # Formatted README summary tables
│   ├── RESULTS_ALL.md                         # Combined logs and summary tables
│   └── results_*.csv                          # Per experiment metric CSVs
├── figures/                                   # Diagnostic and summary plots embedded above
├── requirements.txt                           # Direct Python dependencies
└── LICENSE                                    # MIT License for code
```

## 11. References & License

* **Dataset:** Mević, A., Laber, A., & Krivić, S. (2025). *Advanced Process Control and Statistical Process Control Data for Thickness Prediction of AlCu and WTi Metal Layer in Semiconductor Manufacturing* (v1). Zenodo. [doi:10.5281/zenodo.16881338](https://doi.org/10.5281/zenodo.16881338) (CC BY 4.0).
* **Companion Papers:**
  * Mević, A., Laber, A., & Krivić, S. (2025). *Application of Multi-Output Regression and Feature Selection Methods in Semiconductor Manufacturing*. ECAI 2025, Frontiers in Artificial Intelligence and Applications, IOS Press. [doi:10.3233/FAIA251482](https://doi.org/10.3233/FAIA251482)
  * Mević, A. (2025). *Explainable Virtual Metrology in Semiconductor Industry*. CEUR-WS Vol-4017, Paper 44. [Link](https://ceur-ws.org/Vol-4017/paper_44.pdf)

*Dataset licensed under **CC BY 4.0** (Mević et al., 2025); repository code released under the **[MIT License](LICENSE)**.*