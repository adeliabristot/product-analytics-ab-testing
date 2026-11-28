# Product Analytics & A/A/B Testing

**Author:** Adélia Bristot | Academic project, TripleTen Data Analytics program

## Business objective
Analyze the purchase journey of a food retail app and evaluate whether a font redesign changes user behavior. Two controls (246, 247) used the original fonts; treatment (248) used the new fonts.

## Tools and methods
Python, Pandas, NumPy, Matplotlib, Seaborn, statsmodels; data cleaning, event analytics, chronological funnel analysis, two-proportion Z-tests and Bonferroni correction.

## Key findings
- 240,887 events and 7,534 users remained after duplicate removal and filtering to August 1–7, 2019.
- Main-screen to offers-screen reach fell by 38.09%. An ordered funnel found that 60.10% of main-screen users subsequently reached offers, and 38.08% completed all four observed steps in order.
- None of the 20 comparisons was significant at 5% or at the Bonferroni-adjusted threshold (0.0025).
- Payment reach was 47.19% in pooled controls and 46.55% in treatment. The difference was −0.64 percentage points (unadjusted 95% CI: −3.02 to +1.75 pp). This does not establish equivalence or absence of harm.

## Recommendations
Investigate offer discoverability and navigation. Retain the original fonts unless other benefits justify the redesign; if needed, run a powered follow-up experiment with a predefined primary outcome and acceptable harm margin.

## Reproduce the analysis
1. Obtain the original `logs_exp_us.csv` from the TripleTen project materials (tab-separated). It is not redistributed here.
2. Place the file alongside the notebook.
3. Install dependencies: `python -m pip install -r requirements.txt`.
4. Launch Jupyter and open `product_analytics_ab_testing.ipynb`; run all cells.

The notebook contains saved outputs and charts for viewing without the dataset. The English portfolio revision incorporates reviewer suggestions and adds a chronological funnel and a descriptive confidence interval. The original academic submission is preserved separately. The short observation window limits generalization; the analysis does not directly measure satisfaction or accessibility.
