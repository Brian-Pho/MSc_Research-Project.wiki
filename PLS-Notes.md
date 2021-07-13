# PLS Notes
## PLS
* [SIMPLS: An alternative approach to partial least squares regression](https://www.sciencedirect.com/science/article/pii/016974399385002X)
* https://stats.stackexchange.com/questions/286178/python-sklearn-plsregression-why-is-t-x0w-scores-scaled-data-weights
* https://stats.stackexchange.com/questions/179733/theory-behind-partial-least-squares-regression
* https://stats.stackexchange.com/questions/269306/understanding-nipals-algorithm-for-pls
* [Partial least-squares regression: a tutorial](https://www.sciencedirect.com/science/article/pii/0003267086800289?via=ihub)

Papers
* [Partial least squares with a regularized weight](https://link.springer.com/article/10.1007/s10910-015-0570-y)
* [Regularized Partial Least Squares with an Application to NMR Spectroscopy](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3914316/)
  > The deflation approach employed via the NIPALS algorithm is not as direct. While one can incorporate regularization into the loadings, wk (as suggested by Chun and Keleş [4]), this is not as desirable.

Baseline
---
* (474,) (204,)
* Avg train score: 0.3311
* Avg test score: 0.0746
* Avg pearson: 0.3192
* Avg spearman: 0.3316

Group-and-Average
---
* Avg test score: 0.115
* Avg pearson: 0.396
* Avg spearman: 0.404

Group-and-Average by IQ
---
group_size=3
* (159, 3000) (67,)
* Avg test score: 0.346
* Avg pearson: 0.603
* Avg spearman: 0.626

group_size=13
* (37, 3000) (15,)
* Avg test score: 0.627
* Avg pearson: 0.832
* Avg spearman: 0.841

## R-Squared
* https://stats.stackexchange.com/questions/12900/when-is-r-squared-negative
* http://www.fairlynerdy.com/what-is-r-squared/
