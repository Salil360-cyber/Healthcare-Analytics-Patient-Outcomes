# Healthcare Analytics for Improving Patient Outcomes

Python analysis of 55,500 hospital admission records: data cleaning, billing, length of stay, admission types, room use,
trends, correlations and statistical checks, ending in findings and recommendations for hospital management.

![Overview](figures/01_distributions.png)

> **How this was built:** with AI assistance. AI tools (such as Claude, ChatGPT or Gemini) helped with the code, formulas, data and documentation. Author: Salil Gokhale.

## What was done
| Step | Result |
|---|---|
| Data check | 55,500 rows, 15 columns, no empty cells, **534 exact duplicate rows**, **108 negative bills** (106 after removing duplicates), names with titles (Mr., Dr., MD) and random capital letters, dates stored as text |
| Cleaning | Duplicates removed (54,966 rows left), names standardised, dates converted, **Length of Stay** created, negative bills flagged and left out of billing averages, age groups and an urgent / non-urgent group added |
| Key metrics | Average bill **25,595**, average stay **15.5 days**, admissions split Elective 33.6% / Urgent 33.5% / Emergency 32.9%, 851,934 bed-days |
| Trends | About 10,800 to 11,200 admissions in each full year (2020 to 2023), no growth or seasonal pattern |
| Relationships | Bill, age and stay are not correlated (all about 0); the bill is the same for 1-day and 30-day stays |
| Statistics | ANOVA and chi-square tests on 7 questions: no clear difference between any groups after correcting for 7 tests |

Full findings and recommendations: [`docs/findings.md`](docs/findings.md) (also at the end of the notebook).

## An honest note about this dataset
Almost everything in this dataset is spread evenly: age, bill and stay are flat distributions, every category has about the same count and
correlations are about 0. Real hospital data does not look like this, so the data looks randomly generated. The project therefore shows the
**method** (cleaning, metrics, tests, reporting). Its findings should not be used for real hospital decisions. Room use also cannot be turned
into an occupancy percentage: there are 400 room numbers but about 40,000 different hospital names, so room numbers repeat across hospitals.

## Files
```
Healthcare_Analytics.ipynb   the full analysis (run top to bottom)
data/raw/                    healthcare_dataset.csv (as received)
data/                        healthcare_cleaned.csv (output of the notebook)
figures/                     10 charts used in the report
results/                     metrics.json, report_numbers.json (every number quoted in the findings)
docs/findings.md             findings, recommendations and limits
requirements.txt
```

## How to run
* **Google Colab (no install):** open colab.research.google.com, File > Upload notebook, upload `Healthcare_Analytics.ipynb`, upload `data/raw/healthcare_dataset.csv`
  in the Files panel on the left, then Runtime > Run all.
* **Local:** `pip install -r requirements.txt`, then `jupyter notebook` and open the notebook from the repository folder.

## How the numbers were checked
Cleaned-data totals (row counts, duplicates, negative bills, averages, counts per admission type and condition, bed-days, the bill vs stay correlation,
yearly admissions) were recomputed independently in PostgreSQL 16 and match the notebook.

## Limits
* Elective admissions are treated as non-urgent (our assumption; the brief says urgent vs non-urgent).
* No readmission or mortality column, so "outcomes" are limited to test results and length of stay.
* 2019 and 2024 are partial years (8 May 2019 to 7 May 2024).
