# Predictive Analytics CT

Module 5: Critical Thinking

Adam S. Cubbage

Colorado State University-Global

24FB-MIS530-1: Predictive Analytics

Dr. Osama Morad

September 12, 2024

## Contents

- [Lessons Learned](#lessons-learned)
- [References](#references)
- [Appendices](#appendices)
  - [Appendix A: Proof of Work Screenshots](#appendix-a-proof-of-work-screenshots)

## Predictive Analytics CT

Module 5: Critical Thinking

## Lessons Learned

The following outlines the steps taken to analyze the Fraud Claims dataset for the Module 5 Critical Thinking assignment (Morad, 2024) and provides an overview of the key lessons learned. The analysis followed the process described in the course textbook, specifically sections 5.5 to 5.8 in Chapter 5 (McCarthy, 2023). This entire exercise was conducted using SAS Enterprise Miner within SAS OnDemand for Academics. Screenshots documenting the assignment are included in Figures 1-7 in Appendix A.

The diagram used in this analysis is an updated version of the one initially developed in Module 2. Therefore, data exploration and modification had already been performed. The final version of the diagram, as completed in this assignment, is shown in Figure 1. The subsequent analysis was conducted using the Decision Tree node, with the resulting tree displayed in Figure 2. This analysis highlights that the variables Vehicle Class and Claim Cause are particularly significant when evaluating cases within the Male category. Additionally, Employment Status and Income emerge as critical factors within the Female category.

Additionally, the variables Vehicle Class, Gender, and Claim Cause were identified as the most important predictors, as shown in Figure 3. Employment Status was found to be moderately important in the model. These variables displayed consistent importance ratings, ranging from 1.00 to 1.2653. While the variable Income had an initial importance rating of 0.1951, its importance significantly dropped to 0.0039 in the Validation set. This suggests that although Income should be considered, it should not be heavily relied upon for predictions.

The Fit Statistics, shown in Figure 4, indicate that the model is consistent in its performance, with similar metrics across both the training and validation sets. This suggests that the model generalizes well to new data. The Misclassification Rates are relatively low, at 0.061395 for the training set and 0.0615 for the validation set. Additionally, the ASE (Average Squared Error) and RASE (Root Average Squared Error) are also low, which points to the accuracy of the model's predictions. Overall, the model appears to be reliable in predicting fraudulent claims.

The Leaf Statistics, shown in Figure 5, demonstrate the model's consistency across datasets, as the Training bars (blue) and Validation bars (red) are closely aligned throughout the different indexes. This indicates that the model effectively distinguishes between fraudulent and non-fraudulent claims. Similarly, the Cumulative Lift chart in Figure 6 highlights the model's consistent performance, with the blue and red lines closely matching, suggesting that the model is not overfitted. Moreover, the chart reveals the model's strong ability to identify fraudulent claims early on, achieving a lift of around 2.5 up to a depth of approximately 40 before it begins to decline.

Finally, the Subtree Assessment Plot in Figure 7 indicates that the Decision Tree performs optimally when the number of leaves is limited to about 8. Beyond this point, the ASE for the validation set increases, suggesting the onset of overfitting. While the model performs well overall, pruning could potentially enhance its performance. This remains to be determined.

The learning experience from this exercise has been highly valuable and will significantly contribute to the Portfolio Project. Throughout this process, the author has gained insight into the various tools available in SAS Enterprise Miner. Notably, the book mentions an Interactive Decision Tree node, but it seems that this feature is not included in the version of SAS Enterprise Miner currently in use. While this feature would likely be beneficial, the algorithms used still manage to split the nodes effectively. One particularly surprising and useful discovery was the Subtree Assessment Plot, which can be instrumental in determining the appropriate level of complexity for a model.

## References

SAS ondemand for academics. SAS OnDemand for Academics. (n.d.). https://welcome.oda.sas.com

MCCARTHY, R. V. . M., MARY M. .. CECCUCCI, WENDY. (2023). Applying predictive analytics: Finding value in Data. SPRINGER NATURE.

Morad, O. (2024, August). Module 4: Critical Thinking. 24FB-MIS530. Canvas Student; Canvas Student.

## Appendices

### Appendix A: Proof of Work Screenshots

![Module 5, Figure 1 — original SAS Enterprise Miner screenshot](images/figure-01.JPG)

Figure 1. Complete Diagram. Data Preparation and Analysis Diagram.

![Module 5, Figure 2 — original SAS Enterprise Miner screenshot](images/figure-02.JPG)

Figure 2. Decision Tree Results. Fraudulent Claim nodes split first at Gender.

![Module 5, Figure 3 — original SAS Enterprise Miner screenshot](images/figure-03.JPG)

Figure 3. Variable Importance. Variable contribution to the Decision Tree.

![Module 5, Figure 4 — original SAS Enterprise Miner screenshot](images/figure-04.JPG)

Figure 4. Fit Statistics. Assessment of the Decision Tree.

![Module 5, Figure 5 — original SAS Enterprise Miner screenshot](images/figure-05.jpeg)

Figure 5. Leaf Statistics. Leaf Assessment.

![Module 5, Figure 6 — original SAS Enterprise Miner screenshot](images/figure-06.JPG)

Figure 6. Cumulative Lift. Score Rankings Overlay for Target Variable.

![Module 5, Figure 7 — original SAS Enterprise Miner screenshot](images/figure-07.JPG)

Figure 7. Subtree Assessment Plot. Average Square Error for Training and Validation sets.
