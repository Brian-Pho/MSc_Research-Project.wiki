For the PLS modeling, I first tried to replicate the results from [Rudolph et al. 2017](https://doi.org/10.1016/j.dcn.2017.01.010) and was successful. The replicated results are shown below for 577 subjects (403 train, 174 test) on 4000 iterations (just like the paper). This is a good first step as this confirms that our data is consistent with this paper's data.

![Age Train](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Supervised/PLS/Age%20Train.png)
![Age Test](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Supervised/PLS/Age%20Test.png)

```
Train r^2: 0.7440484591118952
Test r^2: 0.4392179755307851
```

Next, I used the same method to model IQ but the results weren't as good as the age results. This is seen in the much lower test r-squared score (0.487 for age compared to 0.089 for IQ). Results are shown below.

![IQ Train](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Supervised/PLS/IQ%20Train.png)
![IQ Test](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Supervised/PLS/IQ%20Test.png)

After IQ, I wanted to check if maybe a subtest of IQ was more related to FC. The first subtest I checked was the "Vocabulary" subtest under "Verbal Comprehension" since it had the highest relationship to age (see [this](https://github.com/Brian-Pho/MSc_Research-Project/wiki/WISC-Exploration)).

![WISC Vocab Raw Train](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Supervised/PLS/WISC_Vocab_Raw%20Train.png)
![WISC Vocab Raw Test](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Supervised/PLS/WISC_Vocab_Raw%20Test.png)

And the scaled version of the same measure.

![WISC Vocab Scaled Train](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Supervised/PLS/WISC_Vocab_Scaled%20Train.png)
![WISC Vocab Scaled Test](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Supervised/PLS/WISC_Vocab_Scaled%20Test.png)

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

Mutual Information

| Subtest               	| Mutual Info Comp 	| Scaled (r^2) 	|
|-----------------------	|------------------	|--------------	|
| FSIQ                  	| 3000             	| 0.117        	|
| Block Design (BD)     	| 4000             	| 0.085        	|
| Similarities          	| 3000             	|              	|
| Matrix Reasoning (MR) 	|                  	|              	|
| Digit Span (DS)       	|                  	|              	|
| Coding                	|                  	|              	|
| Vocab                 	|                  	|              	|
| Figure Weights (FW)   	|                  	|              	|
| Visual Puzzles (VP)   	|                  	|              	|
| Picture Span (PS)     	|                  	|              	|
| Symbol Space (SS)     	|                  	|              	|

If I run the PLS with all subtests in Y (Shape=(577, 10)), then with 4 components I get
```
Train r^2: 0.3488042412644764
Test r^2: 0.02632394537736492
```
