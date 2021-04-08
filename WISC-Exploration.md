This page details the results from analyzing the WISC cognitive measures on their own, disregarding anything related to the brain.

- [Label Exploration](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/src/Supervised/Label%20Exploration.ipynb)

## Relationship between Age and WISC IQ

My sanity checks mostly consist of checking the data distribution for imbalances in ages/IQ and doing a quick check on age vs IQ.

![Age Distribution](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Data%20Distribution/Age%20Distribution.png)
![IQ Distribution](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Data%20Distribution/IQ%20Distribution.png)
![Age vs IQ](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Data%20Distribution/Age%20vs%20IQ.png)

## Relationship between Age and WISC Subtests

From the 2123 subjects that have WISC scores, here are the scores (raw and scaled) correlated with age.

| Subtest               	| Raw    	| Scaled 	|
|-----------------------	|--------	|--------	|
| Block Design (BD)     	| 0.2691 	| 0.0120 	|
| Similarities          	| 0.3725 	| 0.0165 	|
| Matrix Reasoning (MR) 	| 0.3045 	| 0.0000  	|
| Digit Span (DS)       	| 0.3018 	| 0.0009 	|
| Coding                	| 0.4260 	| 0.0175 	|
| Vocab                 	| 0.4500 	| 0.0087 	|
| Figure Weights (FW)   	| 0.2605 	| 0.0194 	|
| Visual Puzzles (VP)   	| 0.2137 	| 0.0286 	|
| Picture Span (PS)     	| 0.2563 	| 0.0019 	|
| Symbol Search (SS)     	| 0.1615 	| 0.0078 	|

As we can see, the r^2 for some scores are high and significant, while all of the scaled versions are near zero (as expected). To confirm our findings, I visualized the score with highest r^2, vocab.

![Age vs Vocab](https://github.com/Brian-Pho/MSc_Research-Project/blob/main/images/Data%20Distribution/Age%20vs%20Vocab.png)

