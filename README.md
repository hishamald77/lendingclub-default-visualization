# LendingClub loans: what separates borrowers who default?

Exploratory data analysis in Python (pandas, Matplotlib, SciPy).
Hesham Idrissi, MSc Data Analytics, University of Belgrade.

## Question

Which borrower and loan characteristics, known at application time, are associated with default?

## Data

- LendingClub accepted loans, 2007–2018: 2.26 million loans, 151 columns.
- After cleaning: 573,368 finished individual loans issued in 2013–2015, 76 columns.
- Target: `default` (1 = charged off, 0 = fully paid). Overall default rate: 14.7%.

## Main findings

- **LendingClub's own rating is the strongest signal.** The default rate rises at every grade, from 5.3% (A) to 38.2% (G).
- **The interest rate shows the same pattern:** 2.9% default at a 5% rate, 37.5% at 26%.
- **FICO helps but does not separate the groups alone.** The median is 680 for defaulted loans and 690 for paid loans.
- **60-month loans are riskier than 36-month loans in every grade from A to F.**
- **Most other columns are weak.** Columns were judged by effect size (Information Value), because with 573,000 loans almost every p-value is close to zero.

These are associations in the data, not proof of cause.

## Notebook structure

1. Loading, data leakage and data quality, including missing values
2. Outliers
3. Analysis: target, single columns, statistical tests, correlation, hypotheses and charts

Open [`data_visualization_lendingclub.ipynb`](data_visualization_lendingclub.ipynb) to see the full analysis with all outputs.
## How to run

1. Download `accepted_2007_to_2018Q4.csv` from [Kaggle](https://www.kaggle.com/datasets/wordsforthewise/lending-club) and put it next to the notebook. The file is 1.68 GB, so it is not stored in this repository. The data dictionary, `LCDataDictionary.xlsx`, is included.
2. Install the libraries: `pip install pandas numpy matplotlib scipy openpyxl jupyter`
3. Run all cells. The full table needs about 4.4 GB of memory.
