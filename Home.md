# Predicting Serious Credit Delinquency

## Problem
We predict the probability that each borrower will become seriously delinquent, meaning 90 or more days past due on a payment, within the next two years. The model uses only financial attributes a lender knows at the time of the decision, such as monthly income, debt ratio, credit utilization, and past late payments.

## Why it matters
A model that predicts "no default" for all 150,000 borrowers is 93.32% accurate and useless to a lender, because it never identifies any of the 10,026 borrowers who actually defaulted. Defaults are rare (6.68%), so accuracy alone can't separate a good model from a worthless one. The two kinds of mistake also cost different amounts. Rejecting a borrower who would have repaid loses the interest the lender would have earned, while approving one who defaults can lose the loan itself. A useful model has to rank borrowers by risk, which is what we test by comparing modeling methods.

The opposite shortcut fails just as badly: a model that flags every borrower as a defaulter is only 6.68% accurate, because it rejects all 139,974 borrowers who did not default and earns the lender nothing.

Two shortcuts fail in opposite directions: predicting that no one defaults is 93.32% accurate but misses all 10,026 defaulters, while predicting that everyone defaults is only 6.68% accurate and rejects all 139,974 borrowers who did not default.

## Scope
- Dataset: Give Me Some Credit (Kaggle)
- 150,000 labeled borrowers, 10 predictors
- Target: SeriousDlqin2yrs (1 = 90+ days past due within two years)
- 10,026 defaulters (6.68%)

## Contents
The following pages cover the data and how we cleaned it, the modeling approaches we compared, how well each one ranks borrowers by risk, and what we would improve next.
- [Introduction](Home): the problem and why it matters
- [Data](Data): features, cleaning steps, and believability
- [Modeling](Modeling): the methods we tested and why
- [Results](Results): metrics, charts, and which method wins
- [Discussion](Discussion): what worked, what to improve, next questions