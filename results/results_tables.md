# README tables

**Table 1: AlCu, NRMSE** (random = mean of 5 seeds, block = mean of 5 blocks, forward = one split)

| model       |   random |   forward |   block |
|:------------|---------:|----------:|--------:|
| mean        |     0.98 |      0.98 |    1.02 |
| ridge       |     0.6  |      0.93 |    0.85 |
| ridge_a1000 |     0.75 |      0.95 |    0.89 |
| rf          |     0.54 |      0.89 |    0.8  |
| lgbm        |     0.5  |      0.86 |    0.78 |
| xgb         |     0.54 |      0.86 |    0.78 |
| lgbm_pca4   |     0.51 |      0.86 |    0.79 |
| rf_pca4     |     0.56 |      0.89 |    0.8  |

**Table 1: AlCu, R2** (random = mean of 5 seeds, block = mean of 5 blocks, forward = one split)

| model       |   random |   forward |   block |
|:------------|---------:|----------:|--------:|
| mean        |    -0    |     -0.1  |   -0.19 |
| ridge       |     0.61 |     -0.07 |    0.13 |
| ridge_a1000 |     0.4  |     -0.05 |    0.08 |
| rf          |     0.69 |      0.08 |    0.25 |
| lgbm        |     0.73 |      0.13 |    0.28 |
| xgb         |     0.69 |      0.12 |    0.28 |
| lgbm_pca4   |     0.72 |      0.14 |    0.27 |
| rf_pca4     |     0.67 |      0.07 |    0.25 |

**Table 1: WTi, NRMSE** (random = mean of 5 seeds, block = mean of 5 blocks, forward = one split)

| model       |   random |   forward |   block |
|:------------|---------:|----------:|--------:|
| mean        |     1    |      1.24 |    1.03 |
| ridge       |     0.58 |      0.99 |    1.05 |
| ridge_a1000 |     0.66 |      0.96 |    0.88 |
| rf          |     0.54 |      0.86 |    0.8  |
| lgbm        |     0.52 |      0.91 |    0.82 |
| xgb         |     0.53 |      0.91 |    0.81 |
| lgbm_pca4   |     0.52 |      0.89 |    0.81 |
| rf_pca4     |     0.54 |      0.86 |    0.8  |

**Table 1: WTi, R2** (random = mean of 5 seeds, block = mean of 5 blocks, forward = one split)

| model       |   random |   forward |   block |
|:------------|---------:|----------:|--------:|
| mean        |    -0    |     -0.41 |   -0.27 |
| ridge       |     0.65 |      0.06 |   -0.46 |
| ridge_a1000 |     0.56 |      0.14 |    0.06 |
| rf          |     0.71 |      0.28 |    0.22 |
| lgbm        |     0.72 |      0.19 |    0.18 |
| xgb         |     0.71 |      0.2  |    0.2  |
| lgbm_pca4   |     0.73 |      0.23 |    0.19 |
| rf_pca4     |     0.7  |      0.27 |    0.21 |

**Table 2: rolling feedback, NRMSE** (none = no feedback; d0 = previous 5 rows; dK = delayed by K more rows; first 50 rows of each block excluded)

|                   |   none |   d0 |   d5 |   d10 |   d20 |
|:------------------|-------:|-----:|-----:|------:|------:|
| ('AlCu', 'lgbm')  |   0.79 | 0.63 | 0.74 |  0.77 |  0.78 |
| ('AlCu', 'mean')  |   1.02 | 0.9  | 1.03 |  1.06 |  1.08 |
| ('AlCu', 'rf')    |   0.81 | 0.68 | 0.79 |  0.82 |  0.83 |
| ('AlCu', 'ridge') |   0.84 | 0.63 | 0.73 |  0.77 |  0.78 |
| ('WTi', 'lgbm')   |   0.82 | 0.55 | 0.66 |  0.72 |  0.77 |
| ('WTi', 'mean')   |   1.03 | 0.73 | 0.96 |  1.05 |  1.07 |
| ('WTi', 'rf')     |   0.8  | 0.54 | 0.65 |  0.71 |  0.77 |
| ('WTi', 'ridge')  |   1.05 | 0.63 | 0.81 |  0.87 |  0.91 |

**Table 2: rolling feedback, R2** (none = no feedback; d0 = previous 5 rows; dK = delayed by K more rows; first 50 rows of each block excluded)

|                   |   none |   d0 |    d5 |   d10 |   d20 |
|:------------------|-------:|-----:|------:|------:|------:|
| ('AlCu', 'lgbm')  |   0.26 | 0.54 |  0.38 |  0.31 |  0.3  |
| ('AlCu', 'mean')  |  -0.2  | 0.08 | -0.2  | -0.28 | -0.31 |
| ('AlCu', 'rf')    |   0.24 | 0.48 |  0.29 |  0.23 |  0.22 |
| ('AlCu', 'ridge') |   0.13 | 0.54 |  0.38 |  0.32 |  0.3  |
| ('WTi', 'lgbm')   |   0.18 | 0.63 |  0.46 |  0.37 |  0.29 |
| ('WTi', 'mean')   |  -0.24 | 0.36 | -0.08 | -0.31 | -0.34 |
| ('WTi', 'rf')     |   0.23 | 0.65 |  0.48 |  0.38 |  0.28 |
| ('WTi', 'ridge')  |  -0.45 | 0.51 |  0.2  |  0.07 | -0    |

**Table 3: held-out-block NRMSE with 95% bootstrap CI**

| material   | model   |   nrmse |   ci_low |   ci_high |
|:-----------|:--------|--------:|---------:|----------:|
| AlCu       | mean    |   1.026 |    0.978 |     1.078 |
| AlCu       | ridge   |   0.864 |    0.8   |     0.921 |
| AlCu       | rf      |   0.813 |    0.754 |     0.87  |
| AlCu       | lgbm    |   0.79  |    0.737 |     0.843 |
| AlCu       | xgb     |   0.793 |    0.74  |     0.848 |
| WTi        | mean    |   1.046 |    0.933 |     1.144 |
| WTi        | ridge   |   1.104 |    0.921 |     1.265 |
| WTi        | rf      |   0.817 |    0.702 |     0.94  |
| WTi        | lgbm    |   0.835 |    0.737 |     0.936 |
| WTi        | xgb     |   0.827 |    0.733 |     0.917 |
