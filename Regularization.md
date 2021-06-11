Here are the regularization results

## Ridge

### Age

| Age Range 	| Alpha 	|     r^2 	|
|-----------	|------:	|--------:	|
| All       	|  1260 	|  0.1223 	|
| Bin 1     	|  3030 	| -0.0769 	|
| Bin 2     	|   220 	|  0.1088 	|
| Bin 3     	|  1490 	| -0.0890 	|

If I do mutual information feature selection before Ridge modeling, I need a much lower regularization strength at 80 compared to 1260.

### Cosine Similarity

|           	| All 	| Bin 1  	| Bin 2  	| Bin 3  	|
|-----------	|-----	|--------	|--------	|--------	|
| **All**   	| 1   	| 0.5638 	| 0.5857 	| 0.6699 	|
| **Bin 1** 	| -   	| 1      	| 0.1253 	| 0.1520 	|
| **Bin 2** 	| -   	| -      	| 1      	| 0.1094 	|
| **Bin 3** 	| -   	| -      	| -      	| 1      	|

## Lasso

