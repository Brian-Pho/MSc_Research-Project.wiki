## Advisory Committee Notes

- How does the MNI space standardization work for children?
- Is brain-age or chronological-age better? What if a 7 year old brain looks like a 5 year old brain? Use brain age predictor.
- What do I plan to see as an end result? What do you expect to see given your input?
- I should specify what ML, not just say ML.
- What are the right algorithms here?
- If I use a non-linear model, what type of features of a non-linear model allow it to do better than linear.
- Not big data since features > number of subjects
- What's the timeline for the project?
- Instead of a linear model, try regularization (L1, L2)
- Is the model used to predict cognitive scores at age 5 equally useful at age 15?
- Be careful about linking models to conclusions. The model is only as good as the input data and chosen model.
- Give reasons not to use autoencoders.
- We tested the hypothesis that modules within structural brain networks become more segregated with age, as seen in functional brain networks.
- Further, we predicted that segregated structural modules would support enhanced executive functioning.

## Other

- What about the brain gives rise to intelligence? And how does that change over time?
- Given the data we have, how can we answer this question?
- Next meeting, prepare presentation on data, feature extraction, models, results. (can share whenever I get the results)
- In master's thesis, show I can reproduce the age results
- In PLS using age, does that component look similar the component in IQ?
  - If they're same components, that explains our bad results
  - If they're different components, then we've found different subnetworks for age and IQ
  - Use the PLS trained on age to predict IQ, and vice versa.
- For PLS, instead of IQ, use subscales (scaled) and primary index scales
- Lets find orthogonal components that explain cognition
- Development isn't linear