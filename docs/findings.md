# Findings and recommendations

### What the data shows
1. **Data quality needs work.** 534 exact duplicate rows (0.96%) and 106 negative bills (total -53,262) were found. Patient and doctor names had titles such as Mr., Dr. and MD and random capital letters, and dates were stored as text. Hospital and doctor names have about 40,000 different values each, so hospital-level or doctor-level analysis is not possible.
2. **Average bill is 25,595** (median 25,594). By medical condition it ranges only from 25,206 (Cancer) to 25,859 (Obesity), a gap of 653 or 2.6% of the average. By insurer the gap is 219 and by admission type 112.
3. **Average length of stay is 15.5 days** (median 15). Every condition sits between 15.43 and 15.68 days.
4. **Two thirds of admissions are urgent.** Elective 18,473 (33.6%), Urgent 18,391 (33.5%), Emergency 18,102 (32.9%). Urgent plus emergency together: 66.4%.
5. **Billing does not follow length of stay.** Correlation between bill and stay is -0.005. Stays of 1 to 7 days are billed 25,722 on average, stays of 22 to 30 days 25,562.
6. **Demand is steady.** Full years 2020 to 2023 each have 10,816 to 11,172 admissions. 2019 and 2024 are partial years.
7. **Room use cannot be measured as an occupancy rate.** There are 400 room numbers, but the records show 851,934 bed-days and an average of 466.6 patients in hospital every day, which is above 400. Room numbers are shared by thousands of different hospitals.
8. **Test results are evenly split:** Abnormal 33.5%, Normal 33.3%, Inconclusive 33.1%.
9. **No group stands out statistically.** Of 7 tests, one (bill by medical condition, p = 0.047) is just under 0.05, but with 7 tests one such result is expected by chance and it does not pass the corrected limit of 0.007. The 13 to 17 age group has a higher average bill (28,513 against 25,588), but it has only 116 patients and is one of five age groups checked.

### Important limit
Almost every number in this dataset is spread evenly across groups (age, bill and stay are spread flat, categories are almost equal, correlations are about 0). Real hospital data does not look like this. The data looks randomly generated, so the project shows the **method** (cleaning, metrics, tests), and the findings should not be used for real hospital decisions.

### Recommendations for hospital management
1. **Clean the data at entry.** Block duplicate records, standardise names and dates, and stop negative amounts unless they are marked as refunds or credit notes. This would have avoided 534 duplicates and 106 bad bills in this extract.
2. **Review the 106 negative bills** (total -53,262) with the finance team: refunds, credit notes or errors?
3. **Audit how bills are made.** If a 1-day stay and a 30-day stay are billed alike, check the billing rules and a sample of stays. Real billing normally rises with days and services.
4. **Record hospital and bed capacity.** With capacity per hospital, true occupancy, idle rooms and bottlenecks can be measured. Today room utilisation cannot be judged.
5. **Plan staff for unscheduled demand.** About two thirds of admissions are urgent or emergency, and demand is flat across years, so a steady urgent-care roster is a safe baseline.
6. **Treat length of stay as the main efficiency lever.** At 15.5 days on average, cutting one day from every stay would free about 6.5% of bed-days. This is a scenario, not a forecast, and needs clinical review.
7. **Repeat this analysis on real data** and add outcome fields (readmission, mortality, complications). Test Results is the only outcome-like field here.

### Limits
- Elective admissions are treated as non-urgent. This is our assumption.
- No readmission or mortality column, so patient outcomes are limited to test results and length of stay.
- The first and last years are partial (8 May 2019 to 7 May 2024).
- Negative bills were excluded from billing averages, not corrected.