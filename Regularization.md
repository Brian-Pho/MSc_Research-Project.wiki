Here are the regularization results

## Ridge

I did a hyperparameter search for the alpha value that results in the best r^2 and the results are shown below. The alpha space was searched between 5,000 and 200,000 in steps of 5,000.

### All Ages

| WISC Primary Index           	| Alpha 	|  r^2 	| Pearson r 	| Spearman r 	|
|------------------------------	|------:	|-----:	|----------:	|-----------:	|
| Intelligence Quotient (FSIQ) 	| 30000 	| 0.14 	|      0.41 	|       0.42 	|
| Visual Spatial (VSI)         	| 30000 	| 0.13 	|      0.39 	|       0.40 	|
| Verbal Comprehension (VCI)   	| 35000 	| 0.12 	|      0.38 	|       0.41 	|
| Fluid Reasoning (FRI)        	| 40000 	| 0.08 	|      0.32 	|       0.32 	|
| Working Memory (WMI)         	| 65000 	| 0.05 	|      0.27 	|       0.28 	|
| Processing Speed (PSI)       	| 80000 	| 0.00 	|      0.15 	|       0.14 	|

### Bin 1

| WISC Primary Index           	|  Alpha 	|   r^2 	| Pearson r 	| Spearman r 	|
|------------------------------	|-------:	|------:	|----------:	|-----------:	|
| Intelligence Quotient (FSIQ) 	|  10000 	|  0.04 	|      0.32 	|       0.32 	|
| Visual Spatial (VSI)         	|  30000 	| -0.03 	|      0.21 	|       0.22 	|
| Verbal Comprehension (VCI)   	|  25000 	| -0.02 	|      0.25 	|       0.28 	|
| Fluid Reasoning (FRI)        	|  35000 	| -0.07 	|      0.11 	|       0.11 	|
| Working Memory (WMI)         	|  30000 	| -0.06 	|      0.15 	|       0.13 	|
| Processing Speed (PSI)       	| 160000 	| -0.09 	|      0.09 	|       0.08 	|

### Bin 2

| WISC Primary Index           	| Alpha 	|   r^2 	| Pearson r 	| Spearman r 	|
|------------------------------	|------:	|------:	|----------:	|-----------:	|
| Intelligence Quotient (FSIQ) 	| 10000 	|  0.10 	|      0.39 	|       0.40 	|
| Visual Spatial (VSI)         	| 20000 	|  0.08 	|      0.35 	|       0.34 	|
| Verbal Comprehension (VCI)   	| 30000 	|  0.03 	|      0.30 	|       0.32 	|
| Fluid Reasoning (FRI)        	| 25000 	| -0.04 	|      0.31 	|       0.33 	|
| Working Memory (WMI)         	| 35000 	|  0.03 	|      0.28 	|       0.29 	|
| Processing Speed (PSI)       	| 20000 	| -0.02 	|      0.19 	|       0.17 	|

### Bin 3

| WISC Primary Index           	|  Alpha 	|   r^2 	| Pearson r 	| Spearman r 	|
|------------------------------	|-------:	|------:	|----------:	|-----------:	|
| Intelligence Quotient (FSIQ) 	|  50000 	| -0.04 	|      0.21 	|       0.21 	|
| Visual Spatial (VSI)         	|  65000 	| -0.06 	|      0.16 	|       0.16 	|
| Verbal Comprehension (VCI)   	|  40000 	| -0.03 	|      0.24 	|       0.26 	|
| Fluid Reasoning (FRI)        	| 175000 	| -0.08 	|      0.11 	|       0.11 	|
| Working Memory (WMI)         	| 180000 	| -0.04 	|      0.18 	|       0.18 	|
| Processing Speed (PSI)       	| 105000 	| -0.04 	|      0.16 	|       0.20 	|

If I do mutual information feature selection before Ridge modeling, I need a much lower alpha (regularization strength) to get optimal results.

### Cosine Similarity

|           	| All 	| Bin 1  	| Bin 2  	| Bin 3  	|
|-----------	|-----	|--------	|--------	|--------	|
| **All**   	| 1   	| 0.5638 	| 0.5857 	| 0.6699 	|
| **Bin 1** 	| -   	| 1      	| 0.1253 	| 0.1520 	|
| **Bin 2** 	| -   	| -      	| 1      	| 0.1094 	|
| **Bin 3** 	| -   	| -      	| -      	| 1      	|
