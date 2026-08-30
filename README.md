# Understanding the Effects of Implementing Personalisation at JB Hi-Fi

**MAST90107 Data Science Project (Part 2) — Group 9**
Master of Data Science, The University of Melbourne — November 2020

A capstone data science project conducted for JB Hi-Fi, one of Australia's largest consumer electronics retailers, investigating whether personalised recommender systems could meaningfully improve customer outcomes given the nature of their transactional data.

## Background

JB Hi-Fi observed that customers often come in to buy one product and leave with a completely unrelated item — behaviour that contrasts with the industry narrative around the value of personalisation. This led to their working hypothesis: **conventional personalisation techniques would not be effective for JB Hi-Fi**, given the structure of the data available to them.

This project tested that hypothesis using JB Hi-Fi's transactional data (staff purchases and customer purchases with digital receipts) from **2015–2019**, by:

1. Investigating whether purchasing patterns were random or discernible
2. Identifying seasonal/temporal trends in purchasing behaviour
3. Comparing personalised vs. non-personalised recommender systems on predictive accuracy

## Methodology

### 1. Association Rule Mining (ARM)
- Market Basket Analysis using the **Apriori algorithm** to uncover frequently co-purchased items
- Support, confidence, and lift were tuned to identify statistically significant and interesting rules

### 2. Time Series Analysis
- **Time variation of association rules** — tracked how confidence, lift, and support of rules changed over time, using a variability index (CV) and an aggregated Overall Coefficient of Variation of Rules (OCVR)
- **Time series similarity** — compared shape-, edit-, feature-, and structure-based distance measures to detect seasonal and global purchasing trends (e.g. air conditioner sales spiking in summer)

### 3. Collaborative Filtering (CF)
- **Non-personalised methods**: co-occurrence-based CF, basket-based probabilistic (Bayesian) model
- **Personalised methods**: KNN with means, SlopeOne, FunkMF (matrix factorisation)
- Models were evaluated and compared using standard CF evaluation metrics to assess whether personalisation improved recommendation accuracy over non-personalised baselines

## Key Findings

- Customer purchases were **not random** — many discernible, statistically significant purchasing patterns were identified via ARM
- Clear **seasonal and temporal trends** were present in the data
- Personalised CF techniques did **not outperform** non-personalised methods
- This shortfall was attributed not to randomness in customer behaviour, but to **limited data availability** — most purchases could not be matched to individual customers
- **Conclusion**: JB Hi-Fi's hypothesis was supported under current data conditions. However, richer customer-linked data (e.g. via loyalty/rewards programs) would likely make personalised recommendations viable and valuable going forward

## Techniques & Tools

`Market Basket Analysis` · `Apriori Algorithm` · `Association Rule Mining` · `Time Series Analysis` · `Collaborative Filtering` · `KNN` · `SlopeOne` · `Matrix Factorisation (FunkMF)` · `Python`

## Authors
- Sania Khan
- Hilary McMeckan
- Udbhav Jain
- Zhong Liao
- Ansheng Dong

**Project Supervisor:** Vivek Katial
**Project Coordinator:** Michael Kirley
**Client Sponsor:** Neil Kloot (JB Hi-Fi)

## Report

The full written report, including detailed methodology, experiments, hyperparameter tuning, and results, is available in [`report/`](./report).

## License

This project was completed as part of the Master of Data Science program at the University of Melbourne. Please contact the authors before reusing the data or findings.
