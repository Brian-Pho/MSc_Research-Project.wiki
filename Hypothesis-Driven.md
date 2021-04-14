Here are the results for running a linear regression on the Yeo functional connectivity.

```
WISC_FSIQ
FPN: y = -5.46x + 102.78, r = -0.04, p = 0.3975
DMN: y = -15.09x + 104.13, r = -0.09, p = 0.0247
FPN+DMN: y = -13.05x + 102.95, r = -0.08, p = 0.0413
---
WISC_BD_Scaled
FPN: y = -1.93x + 10.43, r = -0.06, p = 0.1360
DMN: y = -3.78x + 10.60, r = -0.12, p = 0.0051
FPN+DMN: y = -4.37x + 10.46, r = -0.14, p = 0.0007
---
WISC_MR_Scaled
FPN: y = -2.71x + 11.63, r = -0.10, p = 0.0207
DMN: y = -4.02x + 11.61, r = -0.14, p = 0.0010
FPN+DMN: y = -3.04x + 11.23, r = -0.11, p = 0.0089
---
WISC_DS_Scaled
FPN: y = -0.31x + 9.98, r = -0.01, p = 0.7933
DMN: y = -2.35x + 10.35, r = -0.08, p = 0.0597
FPN+DMN: y = -1.63x + 10.11, r = -0.06, p = 0.1700
---
WISC_Coding_Scaled
FPN: y = 0.96x + 8.50, r = 0.03, p = 0.4279
DMN: y = 1.27x + 8.54, r = 0.04, p = 0.3155
FPN+DMN: y = 0.69x + 8.70, r = 0.02, p = 0.5651
---
WISC_Vocab_Scaled
FPN: y = -1.03x + 11.44, r = -0.03, p = 0.4318
DMN: y = -1.92x + 11.51, r = -0.06, p = 0.1584
FPN+DMN: y = -1.68x + 11.37, r = -0.05, p = 0.1960
---
WISC_FW_Scaled
FPN: y = -0.05x + 10.53, r = -0.00, p = 0.9654
DMN: y = -1.01x + 10.72, r = -0.03, p = 0.4131
FPN+DMN: y = -0.36x + 10.56, r = -0.01, p = 0.7627
---
WISC_VP_Scaled
FPN: y = -1.63x + 11.32, r = -0.05, p = 0.1913
DMN: y = -2.39x + 11.31, r = -0.08, p = 0.0652
FPN+DMN: y = -2.80x + 11.22, r = -0.09, p = 0.0231
---
WISC_PS_Scaled
FPN: y = 0.35x + 9.85, r = 0.01, p = 0.7782
DMN: y = -1.08x + 10.18, r = -0.03, p = 0.4039
FPN+DMN: y = -1.05x + 10.11, r = -0.04, p = 0.3940
---
WISC_SS_Scaled
FPN: y = 0.74x + 9.55, r = 0.03, p = 0.5253
DMN: y = 1.08x + 9.56, r = 0.04, p = 0.3735
FPN+DMN: y = 1.99x + 9.49, r = 0.07, p = 0.0832
```

And here are the significant correlations
```
WISC_FSIQ
DMN: y = -15.09x + 104.13, r = -0.09, p = 0.0247
FPN+DMN: y = -13.05x + 102.95, r = -0.08, p = 0.0413
---
WISC_BD_Scaled
DMN: y = -3.78x + 10.60, r = -0.12, p = 0.0051
FPN+DMN: y = -4.37x + 10.46, r = -0.14, p = 0.0007
---
WISC_MR_Scaled
FPN: y = -2.71x + 11.63, r = -0.10, p = 0.0207
DMN: y = -4.02x + 11.61, r = -0.14, p = 0.0010
FPN+DMN: y = -3.04x + 11.23, r = -0.11, p = 0.0089
---
WISC_DS_Scaled
DMN: y = -2.35x + 10.35, r = -0.08, p = 0.0597
---
WISC_VP_Scaled
DMN: y = -2.39x + 11.31, r = -0.08, p = 0.0652
FPN+DMN: y = -2.80x + 11.22, r = -0.09, p = 0.0231
---
WISC_SS_Scaled
FPN+DMN: y = 1.99x + 9.49, r = 0.07, p = 0.0832
```