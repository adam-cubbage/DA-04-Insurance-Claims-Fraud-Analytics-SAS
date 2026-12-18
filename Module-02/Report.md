# Predictive Analytics CT

Module 2: Critical Thinking

Adam S. Cubbage

Colorado State University-Global

24FB-MIS530-1: Predictive Analytics

Dr. Osama Morad

August 25, 2024

## Contents

- [Lessons Learned](#lessons-learned)
- [References](#references)
- [Appendices](#appendices)
  - [Appendix A: Proof of Work Screenshots](#appendix-a-proof-of-work-screenshots)

## Predictive Analytics CT

Module 2: Critical Thinking

## Lessons Learned

This essay summarizes the steps taken during the Module 2 Critical Thinking assignment, using SAS Enterprise Miner (SAS ondemand for academics). The data set provided within the class library (Morad, 2024) was used to explore predictive analytics techniques. The steps outlined in Section 2.4.1 to 2.4.8 of the class text (MCCARTHY, 2023). The lessons learned from this exercise are also discussed. Detailed screenshots of each step can be found in Appendix A.

The first step was to create the project, diagram, and library. These images can be found in Figure 1-5 of Appendix A. The Project was named “Claim Fraud” like it was in the book. Then the folder location was set before naming the library “Claims.” The next step was to import the data from SAS OnDemand. The screenshots for this can be found in Figure 6-15. The data set that was used here was named “Claim_data_v2_train.”

Within the data set there were 22 variables, and 5001 observations pertaining to insurance data. The diagram used for this was named “Create SAS Datasets” following the example in the book. The default settings were used for this diagram, so Basic was selected in the Metadata Advisor Options. In Figure 13 the File Import node was left there for consistency, but it was not used because the data was already in the SAS library. Once the path was saved, step three was initiated. The images for this step can be seen in Figure 16-20. Here the data source was created for second diagram named “Data Preparation and Analysis.”

Unlike the last diagram, the Advanced option was selected instead of the default option. This allowed for a more customized exploration. However, the same data that was used in the last diagram was used here. Most of the variables were left unchanged, but the attribute “State” was rejected, “Claimant_Number” was set to ID, and Fraudulent_Claim was set as the Target variable as seen in Figure 16.

Next, Step Four was to partition the data. This can be seen in Figure 21-22. The Training partition was set to 60%, and the Validation set was 40%. As it can be seen in Figure 22, the Training set determined that 6.1041% of the claims were fraudulent. The Validation set determined that 6.1907% were fraudulent.

Then in Step Five, the data was explored using graphs. This can be seen in Figure 23-25. There were 11 missing observations for variable Education. These observations were imputed in Step Six with the median instead of deleting them. There were also some outliers in the variable Income. The outlier data was small, but significantly higher than the rest of the data set. This was addressed in Step Seven.

In Step Seven the Filter node with the User-Specified Limits was used to cut the data off at $103,677.80. This along with the other actions taken in this step can be seen in Figure 27-32. The Output for Excluded Class Values showed that there were only two observations excluded by making these changes. It was also shown that there was no missing data. Within the “Employment_Status” variable, Unemployed appeared to be almost half the size of the Employed.

The Output for the StatExplore node showed that the number of levels ranged from two to six, so no further changes needed to be made. The end results for both diagrams can be seen in Figure 32. Throughout the assignment there was a bit of a learning curve as some of the GUI (Graphical user interface) features were unexpected. Dragging the nodes from the toolbar to the diagram was one of these features. Initially, clicking them made more sense. That was until it was discovered that multiple diagrams could be opened at a time.

There was also some confusion following the steps as it details how to import a spreadsheet from the computer instead of one that is already in the SAS Library. It was also confusing to find that the nodes needed to be manipulated from the toolbar instead of the node itself. However, after further consideration, it does make it easier to quickly assess them. Enterprise Miner could make an excellent addition to any data analyst, and the author looks forward to learning more.

## References

SAS ondemand for academics. SAS OnDemand for Academics. (n.d.). https://welcome.oda.sas.com

MCCARTHY, R. V. . M., MARY M. .. CECCUCCI, WENDY. (2023). Applying predictive analytics: Finding value in Data. SPRINGER NATURE.

Morad, O. (2024, August). Module 1: Critical Thinking. 24FB-MIS530. Canvas Student; Canvas Student.

## Appendices

### Appendix A: Proof of Work Screenshots

![Module 2, Figure 1 — original SAS Enterprise Miner screenshot](images/figure-01.JPG)

Figure 1. Step One Part I. The above shows Project Creation Part I.

![Module 2, Figure 2 — original SAS Enterprise Miner screenshot](images/figure-02.JPG)

Figure 2. Step One Part II. The above shows Project Creation Part II.

![Module 2, Figure 3 — original SAS Enterprise Miner screenshot](images/figure-03.JPG)

Figure 3. Step One Part III. The above shows Project.

![Module 2, Figure 4 — original SAS Enterprise Miner screenshot](images/figure-04.JPG)

Figure 4. Step One Part IV. The above shows Library Wizard in progress.

![Module 2, Figure 5 — original SAS Enterprise Miner screenshot](images/figure-05.JPG)

Figure 5. Step One Part V. The above shows Library confirmation.

![Module 2, Figure 6 — original SAS Enterprise Miner screenshot](images/figure-06.JPG)

Figure 6. Step Two Part I. The above shows Table selection.

![Module 2, Figure 7 — original SAS Enterprise Miner screenshot](images/figure-07.JPG)

Figure 7. Step Two Part II. The above shows Table Properties.

![Module 2, Figure 8 — original SAS Enterprise Miner screenshot](images/figure-08.JPG)

Figure 8. Step Two Part III. The above shows Data Source Wizard in progress.

![Module 2, Figure 9 — original SAS Enterprise Miner screenshot](images/figure-09.JPG)

Figure 9. Step Two Part IV. The above shows Column Metadata.

![Module 2, Figure 10 — original SAS Enterprise Miner screenshot](images/figure-10.JPG)

Figure 10. Step Two Part V. The above shows Sample Data.

![Module 2, Figure 11 — original SAS Enterprise Miner screenshot](images/figure-11.JPG)

Figure 11. Step Two Part VI. The above shows Data Source Name and Role.

![Module 2, Figure 12 — original SAS Enterprise Miner screenshot](images/figure-12.JPG)

Figure 12. Step Two Part VII. The above shows Library Summary.

![Module 2, Figure 13 — original SAS Enterprise Miner screenshot](images/figure-13.JPG)

Figure 13. Step Two Part VIII. The above shows the Diagram with Nodes.

![Module 2, Figure 14 — original SAS Enterprise Miner screenshot](images/figure-14.JPG)

Figure 14. Step Two Part IX. The above Node path confirmation.

![Module 2, Figure 15 — original SAS Enterprise Miner screenshot](images/figure-15.JPG)

Figure 15. Step Two Part X. The above shows Data Preparation.

![Module 2, Figure 16 — original SAS Enterprise Miner screenshot](images/figure-16.JPG)

Figure 16. Step Three Part I. The above shows Column Role selection.

![Module 2, Figure 17 — original SAS Enterprise Miner screenshot](images/figure-17.JPG)

Figure 17. Step Three Part II. The above shows Decision Processing.

![Module 2, Figure 18 — original SAS Enterprise Miner screenshot](images/figure-18.JPG)

Figure 18. Step Three Part III. The above shows Data Preparation sampling.

![Module 2, Figure 19 — original SAS Enterprise Miner screenshot](images/figure-19.JPG)

Figure 19. Step Three Part IV. The is Data Preparation and Analysis Attribute Role.

![Module 2, Figure 20 — original SAS Enterprise Miner screenshot](images/figure-20.JPG)

Figure 20. Step Three Part V. The above is Data Preparation and Analysis Summary.

![Module 2, Figure 21 — original SAS Enterprise Miner screenshot](images/figure-21.JPG)

Figure 21. Step Four Part I. The above is the partitioned Data Source node.

![Module 2, Figure 22 — original SAS Enterprise Miner screenshot](images/figure-22.JPG)

Figure 22. Step Four Part II. The above is the partition Report Output.

![Module 2, Figure 23 — original SAS Enterprise Miner screenshot](images/figure-23.JPG)

Figure 23. Step Five Part I. The above shows the missing values in the partition.

![Module 2, Figure 24 — original SAS Enterprise Miner screenshot](images/figure-24.JPG)

Figure 24. Step Five Part II. The above shows data exploration.

![Module 2, Figure 25 — original SAS Enterprise Miner screenshot](images/figure-25.JPG)

Figure 25. Step Five Part III. The above shows graphs with outliers.

![Module 2, Figure 26 — original SAS Enterprise Miner screenshot](images/figure-26.JPG)

Figure 26. Step Six. The above shows the imputed values.

![Module 2, Figure 27 — original SAS Enterprise Miner screenshot](images/figure-27.JPG)

Figure 27. Step Seven Part I. The above shows the Interactive Interval Filter with outliers.

![Module 2, Figure 28 — original SAS Enterprise Miner screenshot](images/figure-28.JPG)

Figure 28. Step Seven Part II. The above shows the Filter Upper Limit.

![Module 2, Figure 29 — original SAS Enterprise Miner screenshot](images/figure-29.JPG)

Figure 29. Step Seven Part III. The above shows the User-Specified Limits Output.

![Module 2, Figure 30 — original SAS Enterprise Miner screenshot](images/figure-30.JPG)

Figure 30. Step Seven Part IV. The above shows the Filter node-class variables.

![Module 2, Figure 31 — original SAS Enterprise Miner screenshot](images/figure-31.JPG)

Figure 31. Step Seven Part V. The above is the Interactive class filter Output.

![Module 2, Figure 32 — original SAS Enterprise Miner screenshot](images/figure-32.JPG)

Figure 32. Step Seven Part VI. The above is a screenshot of the end results.
