# Results log: WTi (1650 rows, 108 sensors)

## [S1.1] split sizes (no train/test overlap, checked)
```
      split  fold  n_train  n_test
0    random     0     1320     330
1    random     1     1320     330
2    random     2     1320     330
3    random     3     1320     330
4    random     4     1320     330
5   forward     0     1270     330
6     block     0     1270     330
7     block     1     1220     330
8     block     2     1220     330
9     block     3     1220     330
10    block     4     1270     330
```

## [S4.1] NRMSE and R2 by model and split (random = mean of 5 seeds, block = mean of 5 blocks, forward = one split)
```
              nrmse                         r2                  
split         block  forward random      block    forward random
model                                                           
mean          1.034    1.242  0.998     -0.266     -0.409 -0.001
ridge         1.055    0.991  0.581     -0.457      0.055  0.653
ridge_raw    67.330  167.326  0.965 -12881.121 -26395.146 -0.108
ridge_a1000   0.877    0.959  0.661      0.064      0.137  0.556
rf            0.796    0.858  0.536      0.217      0.278  0.705
lgbm          0.817    0.908  0.517      0.180      0.194  0.725
xgb           0.810    0.911  0.529      0.203      0.203  0.712
lgbm_pca4     0.813    0.892  0.516      0.188      0.231  0.726
rf_pca4       0.797    0.863  0.539      0.214      0.270  0.702
```

## [S4.2] NRMSE per held-out block
```
fold               0      1      2      3        4
model                                             
mean           1.044  0.910  1.105  0.871    1.242
ridge          1.361  1.427  0.881  0.613    0.991
ridge_raw    162.815  4.462  0.992  1.057  167.326
ridge_a1000    1.123  0.702  0.982  0.619    0.959
rf             1.069  0.649  0.844  0.557    0.858
lgbm           1.027  0.737  0.849  0.563    0.908
xgb            1.023  0.733  0.812  0.571    0.911
lgbm_pca4      1.026  0.700  0.831  0.615    0.892
rf_pca4        1.073  0.642  0.847  0.558    0.863
```

## [S4.3] error relative to the mean predictor (1.0 = no skill)
```
split        random  forward  block
model                              
lgbm           0.52     0.73   0.79
lgbm_pca4      0.52     0.72   0.79
rf             0.54     0.69   0.77
rf_pca4        0.54     0.69   0.77
ridge          0.58     0.80   1.03
ridge_a1000    0.66     0.77   0.84
xgb            0.53     0.73   0.78
```

## [S4.4] relative error per held-out block
```
fold            0     1     2     3     4
model                                    
lgbm         0.98  0.81  0.77  0.65  0.73
lgbm_pca4    0.98  0.77  0.75  0.71  0.72
rf           1.02  0.71  0.76  0.64  0.69
rf_pca4      1.03  0.71  0.77  0.64  0.69
ridge        1.30  1.57  0.80  0.70  0.80
ridge_a1000  1.08  0.77  0.89  0.71  0.77
xgb          0.98  0.81  0.73  0.66  0.73
```

## [S5.1] largest standardized sensor values in the forward test stretch
```
Sensor_46    5487.3
Sensor_45    1085.5
Sensor_14     999.9
Sensor_18     894.4
Sensor_16     779.8
```

## [S5.2] worst sensor Sensor_46: training std and number of distinct training values
```
9.88e-05, 274
```

## [S6.0] explained variance ratio of the PCA modes (first 5)
```
0    0.901
1    0.038
2    0.031
3    0.018
4    0.004
```

## [S6.1] error on each PCA mode relative to the mean predictor (PC1 = level, PC2-4 = profile; 1.0 = no skill)
```
                PC1   PC2   PC3   PC4
split   model                        
block   lgbm   0.73  0.99  1.27  0.94
        rf     0.74  0.86  1.00  0.99
        ridge  1.04  0.91  1.25  1.10
forward lgbm   0.69  0.91  1.07  0.96
        rf     0.66  0.78  1.02  1.02
        ridge  0.77  1.05  1.04  1.00
random  lgbm   0.50  0.56  0.62  0.59
        rf     0.53  0.57  0.62  0.58
        ridge  0.58  0.56  0.66  0.63
```

## [S7.1] held-out-block NRMSE with 95% bootstrap CI
```
       nrmse  ci_low  ci_high
model                        
mean   1.046   0.933    1.144
ridge  1.104   0.921    1.265
rf     0.817   0.702    0.940
lgbm   0.835   0.737    0.936
xgb    0.827   0.733    0.917
```

## [S7.2] paired differences in NRMSE (negative = first model better; interval containing 0 = tied)
```
               mean  ci_low  ci_high
pair                                
lgbm - mean  -0.211  -0.314   -0.103
lgbm - ridge -0.267  -0.415   -0.118
lgbm - rf     0.019  -0.015    0.049
lgbm - xgb    0.008  -0.009    0.026
rf - ridge   -0.286  -0.449   -0.129
ridge - mean  0.057  -0.153    0.265
```

## [S8.1] hero figure saved
```
figures/step5_hero_WTi.png (LightGBM, held-out blocks, percentile picks)
```

## [S9.1] constant correction from first k wafers: mean NRMSE
```
k         0      5      20     50
model                            
lgbm   0.825  1.015  0.829  0.791
mean   1.034  1.265  1.065  0.979
rf     0.798  1.070  0.849  0.796
ridge  1.050  1.058  0.934  0.940
```

## [S9.2] same, mean R2
```
k        0     5     20    50
model                        
lgbm   0.18 -0.60  0.13  0.23
mean  -0.24 -1.39 -0.33 -0.11
rf     0.23 -0.84  0.08  0.21
ridge -0.45 -0.53 -0.07 -0.08
```

## [S10.1] rolling feedback (previous 5 measured wafers), NRMSE; dK = delayed by K wafers; 'mean' row = feedback only, no sensors
```
delay   none     d0     d5    d10    d20
model                                   
lgbm   0.825  0.549  0.662  0.716  0.767
mean   1.034  0.735  0.957  1.055  1.072
rf     0.798  0.538  0.654  0.712  0.770
ridge  1.050  0.633  0.809  0.872  0.910
```

## [S10.2] same, R2
```
delay  none    d0    d5   d10   d20
model                              
lgbm   0.18  0.63  0.46  0.37  0.29
mean  -0.24  0.36 -0.08 -0.31 -0.34
rf     0.23  0.65  0.48  0.38  0.28
ridge -0.45  0.51  0.20  0.07 -0.00
```

## [S10.3] LightGBM NRMSE gain from feedback (none minus dK)
```
delay
d0     0.276
d5     0.163
d10    0.109
d20    0.058
```

## [S11.1] cleaned vs full data: error relative to the mean predictor
```
       clean                 full              
split random forward block random forward block
model                                          
lgbm    0.55    0.73  0.79   0.57    0.73  0.83
rf      0.56    0.69  0.77   0.58    0.71  0.84
ridge   0.60    0.80  1.03   0.62    0.76  1.03
```

## [S12.1] inner-CV NRMSE for the Ridge alpha grid, with the no-skill reference
```
ridge alpha=1: 1.028
ridge alpha=10: 1.007
ridge alpha=100: 0.940
ridge alpha=1000: 0.937
mean predictor: 0.982
```

## [S12.2] Optuna, 20 trials: inner-CV NRMSE and score on the untouched final stretch
```
inner CV: default 0.912 | tuned 0.853
final stretch: default 0.892 | tuned 0.944
best settings: {'n_estimators': 332, 'learning_rate': 0.11776720538586749, 'num_leaves': 21, 'min_child_samples': 41, 'colsample_bytree': 0.3996487929359556, 'reg_lambda': 4.473414251120284}
```

## [S13.1] importance stability across blocks
```
spearman (all sensors)    0.73
top-5 overlap             0.66
top-10 overlap            0.56
```

## [S13.2] top-15 sensors by mean gain importance
```
Sensor_40    0.188
Sensor_13    0.164
Sensor_38    0.101
Sensor_15    0.033
Sensor_22    0.025
Sensor_17    0.020
Sensor_21    0.018
Sensor_10    0.017
Sensor_68    0.017
Sensor_54    0.016
Sensor_57    0.014
Sensor_32    0.013
Sensor_26    0.012
Sensor_93    0.012
Sensor_3     0.011
```

## [S13.3] correlation among the top-10 sensors (values near 1 = near-copies)
```
           Sensor_40  Sensor_13  Sensor_38  Sensor_15  Sensor_22  Sensor_17  Sensor_21  Sensor_10  Sensor_68  Sensor_54
Sensor_40       1.00       0.03      -0.39      -0.01       0.04      -0.01       0.04      -0.20       0.02       0.03
Sensor_13       0.03       1.00       0.02      -0.01       0.00      -0.02       0.00      -0.11      -0.42       0.26
Sensor_38      -0.39       0.02       1.00      -0.04      -0.09      -0.04      -0.09       0.54      -0.01      -0.10
Sensor_15      -0.01      -0.01      -0.04       1.00      -0.02       1.00      -0.02      -0.05      -0.09      -0.05
Sensor_22       0.04       0.00      -0.09      -0.02       1.00      -0.03       1.00      -0.04      -0.13       0.10
Sensor_17      -0.01      -0.02      -0.04       1.00      -0.03       1.00      -0.02      -0.05      -0.09      -0.05
Sensor_21       0.04       0.00      -0.09      -0.02       1.00      -0.02       1.00      -0.04      -0.13       0.10
Sensor_10      -0.20      -0.11       0.54      -0.05      -0.04      -0.05      -0.04       1.00      -0.09      -0.00
Sensor_68       0.02      -0.42      -0.01      -0.09      -0.13      -0.09      -0.13      -0.09       1.00      -0.58
Sensor_54       0.03       0.26      -0.10      -0.05       0.10      -0.05       0.10      -0.00      -0.58       1.00
```

## [S13.5] NRMSE on held-out blocks using only the top-k sensors
```
block      0      1      2      3      4
k                                       
3      1.124  0.668  0.807  0.643  1.104
5      1.124  0.780  0.856  0.681  1.119
10     1.126  0.792  0.686  0.678  0.855
20     1.088  0.800  0.828  0.649  0.829
40     1.020  0.760  0.847  0.607  0.901
108    1.028  0.700  0.831  0.614  0.887
```

## [S13.6] learning curve: NRMSE vs fraction of the available training rows
```
      train   test
frac              
0.10  0.205  0.902
0.25  0.148  0.846
0.50  0.143  0.854
0.75  0.134  0.827
1.00  0.145  0.813
```

## [S15.1] sensor-only vs sensor + history features
```
                                      nrmse     r2
features          correction                      
sensors           no feedback         0.817  0.194
                  rolling-5 feedback  0.541  0.643
sensors + history no feedback         0.824  0.187
                  rolling-5 feedback  0.541  0.646
```

## [S16.1] candidate ramp-and-reset sensors (inspect the figure)
```
           lag1  up_share  resets
Sensor_13  0.99      0.53      12
Sensor_48  0.94      0.52       4
Sensor_68  0.98      0.51       5
Sensor_49  0.93      0.50      12
Sensor_72  0.93      0.50       8
Sensor_33  0.94      0.50       3
Sensor_31  0.98      0.50       3
Sensor_20  0.97      0.50       3
```

