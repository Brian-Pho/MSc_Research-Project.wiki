## Age
For the PLS modeling, I first tried to replicate the results from [Rudolph et al. 2017](https://doi.org/10.1016/j.dcn.2017.01.010) and was successful. The replicated results are shown below for 577 subjects (403 train, 174 test) on 4000 iterations (just like the paper). This is a good first step as this confirms that our data is consistent with this paper's data.

![Age Train](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Supervised/PLS/Age/Age%20Train%202.png)
![Age Test](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Supervised/PLS/Age/Age%20Test%202.png)

```
Train r^2: 0.7440484591118952
Test r^2: 0.4392179755307851
```

## IQ

Next, I used the same method to model IQ but the results weren't as good as the age results. This is seen in the much lower test r-squared score (0.487 for age compared to 0.089 for IQ). Results are shown below.

![IQ Train](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Supervised/PLS/IQ%20Train.png)
![IQ Test](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Supervised/PLS/IQ%20Test.png)

### IQ Subtests

After IQ, I wanted to check if maybe a subtest of IQ was more related to FC. The first subtest I checked was the "Vocabulary" subtest under "Verbal Comprehension" since it had the highest relationship to age (see [this](https://github.com/Brian-Pho/MSc_Research-Project/wiki/WISC-Exploration)). And the scaled version of the same measure.

After checking the Vocabulary subtest, I tested all 10 subtests with 100 iterations and these are the results for the testing set:

| Subtest               	| Scaled (r^2) 	|
|-----------------------	|---------	|
| Block Design (BD)     	| -0.0200 	|
| Similarities          	| -0.0139 	|
| Matrix Reasoning (MR) 	| -0.0957 	|
| Digit Span (DS)       	| -0.0545 	|
| Coding                	| -0.2449 	|
| Vocab                 	| +0.0013 	|
| Figure Weights (FW)   	| -0.0917 	|
| Visual Puzzles (VP)   	| -0.0037 	|
| Picture Span (PS)     	| -0.1642 	|
| Symbol Space (SS)     	| -0.1248 	|

Aside from the Vocab subtest, every other subtest had a negative r-squared score. A negative r-squared means that the chosen model (PLS in our case) does worse than a horizontal line (always predicting the mean). However, the r-squared for the training set was always around 70% which suggests that PLS is modeling the relationship, but that it's overfitting heavily (the big difference between the train and test score). So, the next step is to try to reduce the overfitting by applying regression to the PLS. This is difficult and not straight forward because the PLS implementation in scikit-learn is based on the NIPALS algorithm which has no obvious loss function.

## Feature Selection

After trying to implement the regularized version of the PLS, I've decided to go with other methods to prevent overfitting such as reducing the number of components and feature selection before training the PLS. With feature selection based on variance threshold (threshold=0.06 resulting in 34716 -> 911 features) and PLS with 2 components, I get the following scores (1000 iterations).

| Subtest               	| Num Components 	| Scaled (r^2) 	|
|-----------------------	|----------------	|--------------	|
| Block Design (BD)     	| 2              	| 0.0171       	|
| Similarities          	| 2              	| 0.0117       	|
| Matrix Reasoning (MR) 	| 0              	| NULL         	|
| Digit Span (DS)       	| 2              	| -0.0351      	|
| Coding                	| 0              	| NULL         	|
| Vocab                 	| 3              	| 0.0214       	|
| Figure Weights (FW)   	| 0              	| NULL         	|
| Visual Puzzles (VP)   	| 0              	| NULL         	|
| Picture Span (PS)     	| 0              	| NULL         	|
| Symbol Space (SS)     	| 0              	| NULL         	|

Not very good compared to the mutual information feature selection method. However, if I run the PLS with all subtests in Y (Shape=(577, 10)), then with 4 components I get
```
Train r^2: 0.3488042412644764
Test r^2: 0.02632394537736492
```

## Component Overlap

### Cosine Similarity / Pearson Correlation

|           	| All 	| Bin 1  	| Bin 2  	| Bin 3  	|
|-----------	|-----	|--------	|--------	|--------	|
| **All**   	| 1   	| 0.0833 	| 0.0821 	| 0.0157 	|
| **Bin 1** 	| -   	| 1      	| 0.0172 	| 0.0117 	|
| **Bin 2** 	| -   	| -      	| 1      	| 0.0100 	|
| **Bin 3** 	| -   	| -      	| -      	| 1      	|

Positive and Negative Clipped Values

[[1.         0.06348429 0.09552818 0.01238531]
 [0.06348429 1.         0.02611998 0.01143025]
 [0.09552818 0.02611998 1.         0.00417967]
 [0.01238531 0.01143025 0.00417967 1.        ]]

[[1.         0.10837503 0.07464222 0.02468051]
 [0.10837503 1.         0.03270236 0.01762623]
 [0.07464222 0.03270236 1.         0.03451587]
 [0.02468051 0.01762623 0.03451587 1.        ]]

### Spearman Correlation

|           	| All 	| Bin 1  	| Bin 2  	| Bin 3  	|
|-----------	|-----	|--------	|--------	|--------	|
| **All**   	| 1   	| 0.0484 	| 0.0677 	| 0.0255 	|
| **Bin 1** 	| -   	| 1      	| 0.0119 	| 0.0056 	|
| **Bin 2** 	| -   	| -      	| 1      	| 0.0031 	|
| **Bin 3** 	| -   	| -      	| -      	| 1      	|

## Reducing the Difference Between Train and Test Scores

The main goal of this approach is to reduce the overfitting (train > test) of the MI + PLS model by reducing the noise in the data. By doing so, we can improve the performance of the model by making it more generalizable to unseen data (testing set). I tried two approaches: adding noisy samples and grouping samples.

### Adding Noisy Samples

This approach is done by adding noise to the current samples and then adding those noisy samples to the dataset. Specifically, I added Gaussian noise with zero mean (we don't want to change the mean) and varied the standard deviation. The results are shown below.

|                   | Baseline | 2x Noise, std / 10 | 2x noise, std | Pure noise | 5x noise |
|-------------------|---------:|-------------------:|--------------:|-----------:|---------:|
| Num Train Samples |      474 |               1896 |          1896 |        474 |    15168 |
| Train Score       |     0.32 |               0.32 |          0.37 |       0.87 |     0.35 |
| Test Score        |     0.13 |               0.13 |          0.13 |      -0.45 |     0.13 |

### Grouping Samples

This approach is done by grouping some number of subjects and averaging each group to create a pseudo-subject. By doing this, we can reduce the noise by averaging it out and boosting the signal with redundant signals. The results are shown below.

|                   | Baseline | Group 6 | Group 6 IQ |
|-------------------|---------:|--------:|-----------:|
| Num Train Samples |      474 |     113 |        113 |
| Train Score       |     0.32 |    0.64 |       0.72 |
| Test Score        |     0.13 |    0.04 |       0.45 |

All Ages - Groups of 3

| WISC Primary Index           	| Num Connections 	| r^2    	| Pearson 	| Spearman 	|
|------------------------------	|-----------------	|--------	|---------	|----------	|
| Intelligence Quotient (FSIQ) 	| 1000            	| 0.331  	| 0.593   	| 0.622    	|
| Visual Spatial (VSI)         	| 1000            	| 0.302  	| 0.569   	| 0.588    	|
| Verbal Comprehension (VCI)   	| 1500            	| 0.349  	| 0.609   	| 0.641    	|
| Fluid Reasoning (FRI)        	| 2000            	| 0.225  	| 0.498   	| 0.499    	|
| Working Memory (WMI)         	| 2000            	| 0.201  	| 0.477   	| 0.493    	|
| Processing Speed (PSI)       	| 3000            	| -0.024 	| 0.231   	| 0.232    	|