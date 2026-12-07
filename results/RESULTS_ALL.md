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


---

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



---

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
