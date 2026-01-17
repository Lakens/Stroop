#################################################
## Overview of Original Procedure and Analysis ##
#################################################

### Main Research Question
In the sample is there a stroop effect?

### How did they test the hypothesis?
-Paired t-test to compare congruent vs incongruent reaction times within participants 
using two sided significance level of a = 0.05

### Visualization
1) Scatterplot of Congruent vs. Incongruent Reaction Times With Linear Regression
- Within-participant association between congruent and incongruent reaction times.

2) Jittered Dot Plot of Reaction Times by Condition With Mean and Confidence Intervals
- Distribution of reaction times for congruent and incongruent conditions.

### What did they use to conclude
-Mean Differnce and p value
-Effect sizes (cohens d and hedges' g)
-CIs (ES Not centered at zero, within-subjects used Cousineau-Morey correction, between-subjects used standard linear model)

### Overall finding
-Yes, statistically significant stroop effect with large effect size
-People who did better on congruent did better on incongruent (pearson coefficient)

####################
## Code Explained ##
####################
### Chunk 1
Deciding if r code, warning and informational messages, and output are shown in report 

### Chunk 2
The data is read from a local file, with c