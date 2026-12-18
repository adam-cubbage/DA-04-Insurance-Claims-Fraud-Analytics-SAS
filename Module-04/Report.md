# Predictive Analytics CT

Module 4: Critical Thinking

Adam S. Cubbage

Colorado State University-Global

24FB-MIS530-1: Predictive Analytics

Dr. Osama Morad

September 09, 2024

## Contents

- [Lessons Learned](#lessons-learned)
- [References](#references)
- [Appendices](#appendices)
  - [Appendix A: Proof of Work Screenshots](#appendix-a-proof-of-work-screenshots)

## Predictive Analytics CT

Module 4: Critical Thinking

## Lessons Learned

This paper presents a summary of the steps taken and lessons learned during the completion of the Module 4 Critical Thinking assignment (Morad, 2024). The class exercise required following steps 4.8 to 4.12.2 from the textbook by (MCCARTHY, 2023). The entire exercise was carried out using SAS Enterprise Miner within the SAS OnDemand for Academics platform. Detailed screenshots of the process are provided in Figures 1-16 in Appendix A.

First, a diagram was created by following the steps outlined in previous chapters. These steps included importing insurance claims data, exploring it using graphs and statistics, partitioning and filtering the data, transforming variables, clustering, and determining the Principal Components (PC). After completing these steps, the procedures in Chapter 4 were followed, beginning with the construction of a regression model using the PC data. The Fit Statistics are presented in Figure 1 of the Appendix, and the corresponding PC Coefficient Table is shown in Figure 2. Although the results differed slightly from those in the text, this discrepancy is likely due to differences in the data sets used in the examples compared to this exercise.

With the Logistic Regression model selection set to Stepwise and the criterion set to Validation Misclassification, the training and validation datasets performed with relative consistency. The training data had an Akaike’s Information Criterion (AIC) value of 1379.758 and a Schwarz’s Bayesian Criterion (SBC) value of 1385.763. However, these values were not provided for the validation set, making a comparison with these measurements impossible. The reason for the absence of these values is unclear. On the other hand, the Average Squared Error (ASE) was 0.05735 for the training set and 0.05813 for the validation set, indicating that the model is consistent and not overfitting. Additionally, the Misclassification Rate was 0.061081 for the training set and 0.061969 for the validation set, suggesting that the model's predictions are accurate.

The next step involved building a regression model incorporating two-factor interaction and polynomial terms. The target variable remained Fraudulent Claims, as in the previous model, but this time the variables Gender and Employment Status were included to examine their interactions. Refer to Figures 3-4 in the Appendix. The model demonstrated consistent ASE values, indicating that it is not overfitting. Additionally, the Misclassification Rates were similarly close, suggesting that the model's predictions were accurate. In terms of significance, the Pr &gt; ChiSq values in the output revealed that the interaction effect between the selected terms was significant, with Employment Status as a standalone variable also showing significance. Furthermore, the interaction between Claim Cause and Vehicle Class was found to be significant.

The next method tested was Decision Mine (DMine) Regression (see Figures 5-7 in the Appendix). The ASE values were closely aligned, indicating that the model is consistent and not overfitting. The Root Average Squared Error (RASE) and Misclassification Rate also reinforced the model's consistency and reliability. Additionally, the variables Vehicle Class, Gender, and Claim Cause were identified as significant predictors of fraudulent claims, with p-values less than 0.0001. The Cumulative Lift demonstrates that the model performs effectively in predicting the top 10 to 20% of likely fraudulent claims. However, the difference in accuracy between the validation and training data suggests that the model may not generalize as well to unseen data.

Next, the Partial Least Squares (PLS) method was tested (see Figures 8-11 in the Appendix). The fit statistics indicate that the model is accurate, consistent, reliable, and not overfitting. Moreover, the model performs similarly well with unseen data. The Absolute Standardized Parameter Estimates histogram highlights that Vehicle Class and Claim Cause are critical predictors, with Gender also playing a significant role. The Variable Importance for Projection histogram further emphasizes the importance of Gender, Vehicle Class, and Claim Cause in determining whether a claim is flagged as fraudulent. Employment Status, while still relevant, had a more moderate influence. The Cumulative Lift chart also supports the model's accuracy in predicting the top 10 to 20% of likely fraudulent claims, but the gap between the training and validation lifts suggests that the model might be overfitting.

The last regression method tested was LARS (Least Angle Regression) (see Figures 12-16 in the Appendix). The fit statistics for this model indicated good predictive accuracy and no signs of overfitting. The Parameter Estimate visualization showed that Gender (Female) and Vehicle Class (SUV) were the most influential predictors, with Claim Cause (Hail) and Vehicle Class (Sports Car) also being relevant. The Adjusted R-Square plot suggests that the model performs well, though variable reduction could potentially enhance the model’s efficiency. The Cumulative Lift chart revealed that the model is effective in the top 10 to 20% of predictions, although the gap between the training and validation lines suggests there may be some overfitting.

In this assignment, it became clear that relying solely on statistics does not provide enough information to fully understand a regression model (see Figure 16 in the Appendix for the complete diagram). Additionally, the various methods discussed in this paper revealed similar overall results but highlighted different aspects of the data, each capturing unique nuances and underlying patterns. The insights gained from this assignment were essential for the portfolio project.

## References

SAS ondemand for academics. SAS OnDemand for Academics. (n.d.). https://welcome.oda.sas.com

MCCARTHY, R. V. . M., MARY M. .. CECCUCCI, WENDY. (2023). Applying predictive analytics: Finding value in Data. SPRINGER NATURE.

Morad, O. (2024, August). Module 4: Critical Thinking. 24FB-MIS530. Canvas Student; Canvas Student.

## Appendices

### Appendix A: Proof of Work Screenshots

![Module 4, Figure 1 — original SAS Enterprise Miner screenshot](images/figure-01.JPG)

Figure 1. Fit Statistics Part I. Regression for Principal Components (PC).

![Module 4, Figure 2 — original SAS Enterprise Miner screenshot](images/figure-02.jpeg)

Figure 2. Table Part I. Table of PC Coefficient.

![Module 4, Figure 3 — original SAS Enterprise Miner screenshot](images/figure-03.JPG)

Figure 3. Fit Statistics Part II. Two-Factor Regression.

![Module 4, Figure 4 — original SAS Enterprise Miner screenshot](images/figure-04.JPG)

Figure 4. Output Part I. Two-Factor Regression Output.

![Module 4, Figure 5 — original SAS Enterprise Miner screenshot](images/figure-05.JPG)

Figure 5. Fit Statistics Part III. Dmine Regression.

![Module 4, Figure 6 — original SAS Enterprise Miner screenshot](images/figure-06.JPG)

Figure 6. Output Part II. Dmine Regression Output.

![Module 4, Figure 7 — original SAS Enterprise Miner screenshot](images/figure-07.JPG)

Figure 7. Visual Part I. Dmine Regression Cumulative Lift.

![Module 4, Figure 8 — original SAS Enterprise Miner screenshot](images/figure-08.JPG)

Figure 8. Fit Statistics Part IV. Partial Least Squares (PLS).

![Module 4, Figure 9 — original SAS Enterprise Miner screenshot](images/figure-09.JPG)

Figure 9. Visual Part II. PLS Parameter Estimates.

![Module 4, Figure 10 — original SAS Enterprise Miner screenshot](images/figure-10.JPG)

Figure 10. Visual Part III. PLS Variable Importance.

![Module 4, Figure 11 — original SAS Enterprise Miner screenshot](images/figure-11.jpeg)

Figure 11. Visual Part IV. PLS Cumulative Lift.

![Module 4, Figure 12 — original SAS Enterprise Miner screenshot](images/figure-12.JPG)

Figure 12. Fit Statistics Part V. Least Angle Regressions (LARS).

![Module 4, Figure 13 — original SAS Enterprise Miner screenshot](images/figure-13.JPG)

Figure 13. Visual Part V. LARS Parameter Estimate.

![Module 4, Figure 14 — original SAS Enterprise Miner screenshot](images/figure-14.jpeg)

Figure 14. Visual Part VI. LARS Iteration Plot.

![Module 4, Figure 15 — original SAS Enterprise Miner screenshot](images/figure-15.jpeg)

Figure 15. Visual Part V. LARS Cumulative Lift.

![Module 4, Figure 16 — original SAS Enterprise Miner screenshot](images/figure-16.JPG)

Figure 16. Diagram. Full Diagram.
