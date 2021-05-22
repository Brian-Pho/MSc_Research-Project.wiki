This page details my mutual information results.

## Hyperparameter Search

### Age

| Age Range             	| Num Connections 	| r^2   	|
|-----------------------	|-----------------	|-------	|
| All (6-16)            	| 1000            	| 0.127 	|
| Bin 1 (<= 9)          	| 2500            	| 0.045 	|
| Bin 2 (9 < Age <= 12) 	| 2000            	| 0.163 	|
| Bin 3 (> 12)          	| 500             	| 0.036 	|

### WISC

All Ages

| WISC Primary Index           	| Num Connections 	|    r^2 	|
|------------------------------	|----------------:	|-------:	|
| Intelligence Quotient (FSIQ) 	| 2000            	| 0.127  	|
| Visual Spatial (VSI)         	| 1000            	| 0.112  	|
| Verbal Comprehension (VCI)   	| 1500            	| 0.120  	|
| Fluid Reasoning (FRI)        	| 2000            	| 0.042  	|
| Working Memory (WMI)         	| 3000            	| 0.038  	|
| Processing Speed (PSI)       	| 3000            	| -0.073 	|

Bin 1

Bin 2

Bin 3

### Number of Overlapping Connections

Note: This is at the mutual information level and may not be reflective of the connections that the PLS model is actually using.

|       	|  All 	| Bin 1 	| Bin 2 	| Bin 3 	|
|:-----:	|:----:	|:-----:	|:-----:	|:-----:	|
|  **All**	| 1000 	|  228  	|  257  	|   76  	|
| **Bin 1** 	|   -  	|  2500 	|  155  	|   23  	|
| **Bin 2** 	|   -  	|   -   	|  2000 	|   31  	|
| **Bin 3** 	|   -  	|   -   	|   -   	|  500  	|