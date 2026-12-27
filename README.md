# Is a Master's Degree Worth It? (SQL & ROI Analysis)

An end-to-end data analysis evaluating **8,875 U.S. Master's degree programs** using the FREOPP Graduate Degree ROI dataset. Built with **MySQL** and **Google Sheets** to separate headline assumptions from completion-adjusted lifetime financial returns.

## Key Findings
- **Highest completion-adjusted ROI:** Computer Science & Engineering averages **+$749,840** in net lifetime gain (927 programs, $16,408 avg tuition), followed by Nursing (**+$520,998**) and Biology & Life Science (**+$398,721**).
- **Negative average ROI:** MBA & other business-related Master's programs average **-$63,893** (1,845 programs), and Arts, Humanities & Theology average **-$303,815** (1,102 programs).
- **Methodology note:** FREOPP reports ROI in **net lifetime U.S. dollars**, comparing graduate earnings against counterfactual Bachelor's earnings (`est_cf_earnings_age_*`) while accounting for tuition and dropout risk (`roi_weighted_completion`).

## Visuals
![Master's Completion-Adjusted ROI by Field](visuals/masters_roi_by_field.png)
![Master's vs. Bachelor's Salary at Age 45](visuals/masters_vs_bachelors_age45.png)

## Tools & Workflow
- **Data Cleaning:** Normalized 48 raw CSV column headers into MySQL-safe `snake_case` names to resolve import syntax errors.
- **SQL (MySQL):** Filtered for Master's credentials, cleaned comma-formatted numeric strings via `CAST(REPLACE(...))`, aggregated by field category, and excluded small buckets (`HAVING COUNT(*) >= 10`).
- **Visualization (Google Sheets):** Built mobile-friendly horizontal bar charts for short-form data storytelling.

## Source & Caveats
- **Source:** Foundation for Research on Equal Opportunity (FREOPP) Graduate Degree ROI Dataset.
- **Caveats:** Category averages mask wide variation between individual schools/programs and do not measure non-monetary benefits such as career pivots, networking, or job satisfaction.
