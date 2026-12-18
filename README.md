# Insurance Claims Fraud Analytics — SAS Enterprise Miner

**Author:** Adam S. Cubbage  
**Project ID:** P15 / DA-04  
**Course:** MIS530 — Predictive Analytics, Colorado State University Global  
**Completed:** August–September 2024  
**Project type:** Graduate academic predictive analytics exercises

## Overview

A consolidated collection of four related critical thinking assignments examining insurance claims fraud using SAS Enterprise Miner through SAS OnDemand for Academics. The exercises progress from data preparation and exploration to regression, decision trees, ensemble methods, model comparison and scoring.

The original coursework used a course-provided insurance claims dataset. Module 2 reports 5,001 observations and 22 variables, with a binary fraudulent-claim target and a 60/40 training/validation split. The analysis was conducted in a graphical node-based environment, rather than as a standalone SAS script.

## Reports and evidence

| Module | Focus | Original report | Figures |
| --- | --- | --- | ---: |
| 2 | Data import, metadata, exploratory analysis, partitioning, imputation and filtering | [Full report](Module-02/Report.md) | 32 |
| 4 | Principal components, logistic regression, interactions, DMine, PLS and LARS | [Full report](Module-04/Report.md) | 16 |
| 5 | Decision tree modeling, fit statistics, lift and subtree assessment | [Full report](Module-05/Report.md) | 7 |
| 6 | Gradient boosting, ensembles, HP Forest, memory-based reasoning, ROC/lift comparison and scoring | [Full report](Module-06/Report.md) | 15 |
| **Total** | | | **70** |

## Selected original evidence

### Data preparation and partitioning

[Module 2 — Figure 22: training and validation partition output](Module-02/images/figure-22.JPG)

### Decision tree modeling

[Module 5 — Figure 2: decision tree](Module-05/images/figure-02.JPG)

### Model comparison

![Original ROC model comparison from Module 6](Module-06/images/figure-10.JPG)

[Module 6 — Figure 11: cumulative lift comparison](Module-06/images/figure-11.JPG)

## Skills demonstrated

- Data preparation and exploration, variable roles, imputation and filtering
- Statistical learning and dimensionality reduction
- Logistic regression, decision tree and ensemble modeling
- Training/validation partitioning and model assessment
- ROC curves, cumulative lift, fit statistics and scoring workflows
- Documentation of historical model output using original screenshots

## Reported results

The original Module 6 report identifies the multilayer perceptron (MLP) as the strongest of the three models displayed in its ROC and lift comparisons. See the [full Module 6 report](Module-06/Report.md) for the original findings.

## Source fidelity and reproducibility

The four reports preserve the original narrative, references, and appendix captions in Markdown, with all 70 embedded images extracted unchanged from the supplied Word documents. The corresponding annotated PDF copies were used to cross-check report content. Markdown changes the presentation rather than the substance; print pagination and instructor annotations are not reproduced.

No course dataset, executable SAS source script, native Enterprise Miner project, or fitted model artifacts were supplied. No reconstructed code, substitute dataset, or invented results are included. The source Word and annotated PDF files remain separate from this GitHub package.

These are educational exercises, not a production fraud-detection system. The related Module 8 vehicle-selection portfolio project is separate. Course-material sharing rights and the screenshots' visible account identifiers and server paths should be reviewed before public distribution.
