# Results log: AlCu (3672 rows, 95 sensors)

## [S1.1] split sizes (no train/test overlap, checked)
```
      split  fold  n_train  n_test
0    random     0     2938     734
1    random     1     2938     734
2    random     2     2938     734
3    random     3     2938     734
4    random     4     2938     734
5   forward     0     2887     735
6     block     0     2888     734
7     block     1     2838     734
8     block     2     2837     735
9     block     3     2838     734
10    block     4     2887     735
```

## [S4.1] NRMSE and R2 by model and split (random = mean of 5 seeds, block = mean of 5 blocks, forward = one split)
```
              nrmse                           r2                       
split         block  forward   random      block     forward     random
model                                                                  
mean          1.016    0.983    0.978     -0.187      -0.101     -0.002
ridge         0.848    0.931    0.605      0.132      -0.074      0.612
ridge_raw    55.759  234.853  115.119 -22893.091 -113115.955 -88581.079
ridge_a1000   0.891    0.951    0.750      0.078      -0.054      0.404
rf            0.802    0.886    0.544      0.255       0.081      0.686
lgbm          0.780    0.859    0.504      0.283       0.129      0.730
xgb           0.784    0.863    0.542      0.276       0.120      0.688
lgbm_pca4     0.788    0.861    0.510      0.268       0.139      0.723
rf_pca4       0.803    0.889    0.557      0.254       0.073      0.671
```

## [S4.2] NRMSE per held-out block
```
fold              0       1      2      3        4
model                                             
mean          1.193   1.115  0.859  0.930    0.983
ridge         0.990   0.853  0.760  0.706    0.931
ridge_raw    11.232  28.898  0.764  3.047  234.853
ridge_a1000   1.050   0.920  0.754  0.783    0.951
rf            0.918   0.880  0.653  0.674    0.886
lgbm          0.878   0.820  0.685  0.658    0.859
xgb           0.879   0.837  0.680  0.658    0.863
lgbm_pca4     0.874   0.819  0.700  0.685    0.861
rf_pca4       0.918   0.872  0.653  0.682    0.889
```

## [S4.3] error relative to the mean predictor (1.0 = no skill)
```
split        random  forward  block
model                              
lgbm           0.51     0.87   0.77
lgbm_pca4      0.52     0.88   0.78
rf             0.56     0.90   0.79
rf_pca4        0.57     0.90   0.79
ridge          0.62     0.95   0.84
ridge_a1000    0.77     0.97   0.88
xgb            0.55     0.88   0.77
```

## [S4.4] relative error per held-out block
```
fold            0     1     2     3     4
model                                    
lgbm         0.74  0.74  0.80  0.71  0.87
lgbm_pca4    0.73  0.73  0.81  0.74  0.88
rf           0.77  0.79  0.76  0.72  0.90
rf_pca4      0.77  0.78  0.76  0.73  0.90
ridge        0.83  0.76  0.88  0.76  0.95
ridge_a1000  0.88  0.83  0.88  0.84  0.97
xgb          0.74  0.75  0.79  0.71  0.88
```

## [S5.1] largest standardized sensor values in the forward test stretch
```
Sensor_61    187523.1
Sensor_62      8446.5
Sensor_30       260.3
Sensor_77        26.2
Sensor_86        25.1
```

## [S5.2] worst sensor Sensor_61: training std and number of distinct training values
```
4.72e-06, 2886
```

## [S6.0] explained variance ratio of the PCA modes (first 5)
```
0    0.700
1    0.175
2    0.055
3    0.036
4    0.014
```

## [S6.1] error on each PCA mode relative to the mean predictor (PC1 = level, PC2-4 = profile; 1.0 = no skill)
```
                PC1   PC2   PC3   PC4
split   model                        
block   lgbm   0.70  0.74  1.00  1.04
        rf     0.77  0.71  0.92  1.01
        ridge  0.77  0.70  1.17  1.41
forward lgbm   0.75  0.97  1.19  0.95
        rf     0.85  0.93  1.04  1.05
        ridge  0.71  1.27  1.48  1.02
random  lgbm   0.53  0.32  0.48  0.54
        rf     0.59  0.37  0.51  0.59
        ridge  0.64  0.42  0.67  0.74
```

## [S7.1] held-out-block NRMSE with 95% bootstrap CI
```
       nrmse  ci_low  ci_high
model                        
mean   1.026   0.978    1.078
ridge  0.864   0.800    0.921
rf     0.813   0.754    0.870
lgbm   0.790   0.737    0.843
xgb    0.793   0.740    0.848
```

## [S7.2] paired differences in NRMSE (negative = first model better; interval containing 0 = tied)
```
               mean  ci_low  ci_high
pair                                
lgbm - mean  -0.237  -0.281   -0.192
lgbm - ridge -0.075  -0.111   -0.040
lgbm - rf    -0.023  -0.042   -0.005
lgbm - xgb   -0.003  -0.009    0.002
rf - ridge   -0.051  -0.096   -0.007
ridge - mean -0.162  -0.221   -0.107
```

## [S8.1] hero figure saved
```
figures/step5_hero_AlCu.png (LightGBM, held-out blocks, percentile picks)
```

## [S9.1] constant correction from first k wafers: mean NRMSE
```
k         0      5      20     50
model                            
lgbm   0.788  0.871  0.831  0.798
mean   1.020  1.169  1.114  1.059
rf     0.810  0.957  0.889  0.844
ridge  0.844  1.125  0.995  0.882
```

## [S9.2] same, mean R2
```
k        0     5     20    50
model                        
lgbm   0.26  0.03  0.18  0.26
mean  -0.20 -0.63 -0.45 -0.27
rf     0.24 -0.17  0.06  0.18
ridge  0.13 -0.68 -0.21  0.08
```

## [S10.1] rolling feedback (previous 5 measured wafers), NRMSE; dK = delayed by K wafers; 'mean' row = feedback only, no sensors
```
delay   none     d0     d5    d10    d20
model                                   
lgbm   0.788  0.632  0.738  0.771  0.782
mean   1.020  0.904  1.032  1.062  1.081
rf     0.810  0.678  0.791  0.820  0.828
ridge  0.844  0.633  0.733  0.765  0.782
```

## [S10.2] same, R2
```
delay  none    d0    d5   d10   d20
model                              
lgbm   0.26  0.54  0.38  0.31  0.30
mean  -0.20  0.08 -0.20 -0.28 -0.31
rf     0.24  0.48  0.29  0.23  0.22
ridge  0.13  0.54  0.38  0.32  0.30
```

## [S10.3] LightGBM NRMSE gain from feedback (none minus dK)
```
delay
d0     0.157
d5     0.051
d10    0.017
d20    0.006
```

## [S11.1] cleaned vs full data: error relative to the mean predictor
```
       clean                 full              
split random forward block random forward block
model                                          
lgbm    0.56    0.87  0.77   0.57    0.87  0.79
rf      0.61    0.90  0.79   0.60    0.85  0.81
ridge   0.62    0.95  0.84   0.71    0.99  0.88
```

## [S12.1] inner-CV NRMSE for the Ridge alpha grid, with the no-skill reference
```
ridge alpha=1: 1.098
ridge alpha=10: 0.989
ridge alpha=100: 0.891
ridge alpha=1000: 0.884
mean predictor: 1.035
```

## [S12.2] Optuna, 20 trials: inner-CV NRMSE and score on the untouched final stretch
```
inner CV: default 0.787 | tuned 0.757
final stretch: default 0.861 | tuned 0.846
best settings: {'n_estimators': 363, 'learning_rate': 0.08942241005569163, 'num_leaves': 5, 'min_child_samples': 73, 'colsample_bytree': 0.41493221461064, 'reg_lambda': 5.21337239962977}
```

## [S13.1] importance stability across blocks
```
spearman (all sensors)    0.83
top-5 overlap             0.66
top-10 overlap            0.60
```

## [S13.2] top-15 sensors by mean gain importance
```
Sensor_79    0.146
Sensor_84    0.079
Sensor_33    0.057
Sensor_31    0.057
Sensor_15    0.054
Sensor_34    0.034
Sensor_91    0.029
Sensor_97    0.029
Sensor_22    0.027
Sensor_69    0.025
Sensor_3     0.025
Sensor_80    0.025
Sensor_46    0.021
Sensor_94    0.021
Sensor_17    0.021
```

## [S13.3] correlation among the top-10 sensors (values near 1 = near-copies)
```
           Sensor_79  Sensor_84  Sensor_33  Sensor_31  Sensor_15  Sensor_34  Sensor_91  Sensor_97  Sensor_22  Sensor_69
Sensor_79       1.00       0.24      -0.53       0.95       0.79       0.95      -0.92      -0.35       0.03      -0.10
Sensor_84       0.24       1.00      -0.14       0.23       0.18       0.23      -0.21      -0.09       0.03       0.01
Sensor_33      -0.53      -0.14       1.00      -0.55      -0.46      -0.55       0.66       0.26       0.05      -0.00
Sensor_31       0.95       0.23      -0.55       1.00       0.74       1.00      -0.91      -0.36      -0.02      -0.03
Sensor_15       0.79       0.18      -0.46       0.74       1.00       0.74      -0.85      -0.30       0.15      -0.23
Sensor_34       0.95       0.23      -0.55       1.00       0.74       1.00      -0.91      -0.36      -0.02      -0.03
Sensor_91      -0.92      -0.21       0.66      -0.91      -0.85      -0.91       1.00       0.35      -0.04       0.07
Sensor_97      -0.35      -0.09       0.26      -0.36      -0.30      -0.36       0.35       1.00       0.01       0.00
Sensor_22       0.03       0.03       0.05      -0.02       0.15      -0.02      -0.04       0.01       1.00      -0.13
Sensor_69      -0.10       0.01      -0.00      -0.03      -0.23      -0.03       0.07       0.00      -0.13       1.00
```

## [S13.5] NRMSE on held-out blocks using only the top-k sensors
```
block      0      1      2      3      4
k                                       
3      0.907  0.878  0.735  0.820  0.784
5      0.875  0.817  0.684  0.659  0.860
10     0.888  0.813  0.782  0.707  0.905
20     0.896  0.818  0.711  0.715  0.885
40     0.894  0.821  0.702  0.686  0.868
95     0.874  0.818  0.700  0.685  0.862
```

## [S13.6] learning curve: NRMSE vs fraction of the available training rows
```
      train   test
frac              
0.10  0.266  0.850
0.25  0.198  0.841
0.50  0.229  0.809
0.75  0.255  0.787
1.00  0.274  0.788
```

## [S15.1] sensor-only vs sensor + history features
```
                                      nrmse     r2
features          correction                      
sensors           no feedback         0.797  0.247
                  rolling-5 feedback  0.630  0.545
sensors + history no feedback         0.789  0.273
                  rolling-5 feedback  0.632  0.546
```

## [S16.1] candidate ramp-and-reset sensors (inspect the figure)
```
           lag1  up_share  resets
Sensor_13  0.91      0.83       1
Sensor_49  0.97      0.52       3
Sensor_20  0.98      0.51       5
Sensor_21  0.98      0.51       5
Sensor_38  0.92      0.51       1
Sensor_69  0.98      0.50       1
Sensor_46  0.92      0.50       1
Sensor_64  0.97      0.50       3
```
