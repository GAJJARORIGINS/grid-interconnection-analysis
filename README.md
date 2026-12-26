# Waiting in Line for the Grid

**What happens to U.S. power projects after they ask to connect to the grid?**

Before a new solar farm, wind farm, battery or gas plant can supply power, it must request a connection to the grid and wait for approval. Many projects never get that far. This project follows 7,018 requests filed from 2010 to 2019 in five U.S. grid regions to see which ones were built, which were withdrawn, and how long it took.

## Key findings

- **Most projects drop out, and they drop out early.** Within 5 years, 67.2% of requests had been withdrawn and only 10.8% were operating. Nearly half (48.7%) were withdrawn in the first 2 years.
- **Technology matters.** 26.1% of gas requests were operating within 5 years, compared with 6.7% of solar. After adjusting for region, project size and request year, gas had 4.6 times the odds of solar.
- **Region matters.** About 14% of requests in PJM and SPP were operating within 5 years, compared with 4 to 5% in CAISO and NYISO.
- **Smaller projects were more likely to be built.** Each doubling in size was linked to 18% lower odds of operating within 5 years.

| Region | Operating within 5 years | Withdrawn within 5 years |
|---|---|---|
| SPP | 13.7% | 59.4% |
| PJM | 13.6% | 64.7% |
| MISO | 10.5% | 69.7% |
| NYISO | 4.6% | 70.4% |
| CAISO | 4.0% | 75.4% |

## Data

- **Source:** [US Grid Interconnection Queue (1995–2025)](https://www.kaggle.com/datasets/kylefengkfeng209/us-grid-interconnection-queue-1995-2025) on Kaggle, built on Lawrence Berkeley National Laboratory's [Queued Up](https://emp.lbl.gov/queues) data.
- **Full dataset:** 38,058 requests and 53 columns.
- **Used here:** 7,018 requests, after checks for bad dates, missing outcomes and non-U.S. projects.
- **Regions:** CAISO, MISO, NYISO, PJM and SPP. Other regions were left out because too many dates were missing.

The data file is not stored in this repository. See "How to run" below.

## Methods

- **Survival analysis:** Aalen-Johansen estimator, which handles projects that are still waiting and treats "built" and "withdrawn" as competing outcomes
- **Logistic regression:** 5-year outcomes by region, technology, size and request year (cross-validated AUC of 0.76 for operation)
- **Statistical tests:** Welch's t-test and ANOVA, Games-Howell, chi-square, and two-proportion z-tests with Holm's adjustment
- **Distribution fitting:** lognormal, gamma, Weibull and exponential, checked with a bootstrap
- **Sensitivity checks:** repeated the main estimates under different data choices

## Files

| File | What it is |
|---|---|
| `Grid_Interconnection.ipynb` | Full analysis: cleaning, charts, tests and models |
| `Final_Report.pdf` | Written report with all results and references |

## How to run

1. Download this repository.
2. Download the dataset from the Kaggle link above. Save it in the same folder as `interconnection_requests.csv`.
3. Install the Python packages:

   ```
   pip install numpy pandas matplotlib scipy statsmodels patsy jupyter
   ```

4. Open the notebook and run all cells from top to bottom:

   ```
   jupyter notebook Grid_Interconnection.ipynb
   ```

## Limitations

- The results show links, not causes.
- Each row is a request, not a finished power plant.
- The withdrawal model is weak (cross-validated AUC of 0.62), so important reasons for withdrawal are missing from the data.
- 10-year estimates rest on older requests and small groups, so they are less certain than the 5-year results.

## Author

**Jay Gajjar**, M.S. in Data Science, Stevens Institute of Technology

Course project for MA 541: Statistical Methods.
