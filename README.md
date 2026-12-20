# NHS England Referral-to-Treatment Waiting Times Analysis

## Overview

This project analyses long-term trends in NHS England Referral to Treatment (RTT) waiting times using national monthly data from 2007 to October 2026.

The project asks:

**How have elective NHS waiting times changed over time in England, and what does the data tell us about progress against the 18-week RTT standard?**

The analysis focuses on incomplete RTT pathways — pathways where a patient was still waiting to start treatment at the end of the reporting month.

## Dataset

**Source:** NHS England — Consultant-led Referral to Treatment Waiting Times Data 2026–27

**Workbook:** `RTT-Overview-Timeseries-Including-Estimates-for-Missing-Trusts-Oct26-XLS-140K-OxlPCI.xlsx`

The workbook contains an England-level monthly time series and includes estimated national measures for months where some trusts did not report data.

Four measures were selected:

- total incomplete RTT waiting list
- median wait in weeks
- percentage of incomplete pathways within 18 weeks
- percentage of incomplete pathways waiting more than 52 weeks

RTT pathways should not be interpreted as unique patients because one patient may be waiting on more than one pathway.

## Data cleaning

The original NHS Excel workbook was not immediately analysis-ready.

Cleaning included:

- identifying the correct worksheet and table header
- loading a two-row Excel header
- removing completely empty columns
- flattening MultiIndex column labels
- removing footnotes and non-observation rows
- converting the Month column to datetime
- coercing invalid dates and non-numeric placeholders
- converting analytical measures to numeric types
- removing dated rows where all selected RTT measures were missing
- selecting a focused analysis dataset

## Analysis

The project investigates four questions:

1. How has the total NHS RTT waiting list changed?
2. How has median waiting time changed?
3. How has performance against the 18-week RTT measure changed?
4. How has the prevalence of waits longer than 52 weeks changed?

Key periods were also compared quantitatively:

- January 2010 — minimum waiting-list size
- December 2019 — pre-2020 baseline
- October 2026 — latest available observation

Post-2020 recovery was assessed by comparing the latest figures with the worst observed values after January 2020.

## Key findings

### Waiting-list size

The waiting list reached a minimum of approximately **2.32 million pathways in January 2010**.

It increased by approximately **97% between January 2010 and December 2019**, before increasing by a further **62% between December 2019 and October 2026**.

By October 2026, approximately **7.40 million incomplete RTT pathways** were waiting.

### Median waiting time

Median waiting time increased by approximately:

- **27% between January 2010 and December 2019**
- **45% between December 2019 and October 2026**

Although median waits have improved from their most disrupted post-2020 periods, they remain substantially above the levels seen during much of the 2010s.

### 18-week performance

Approximately **83.4%** of incomplete pathways were within 18 weeks in December 2019.

By October 2026 this had fallen to approximately **65.8%**, a deterioration of **17.6 percentage points**.

The post-2020 low was approximately **47.3% in July 2020**. Performance has therefore recovered by approximately **18.5 percentage points** since that low, but remains well below pre-2020 performance.

### Waits over 52 weeks

The proportion of incomplete pathways waiting over 52 weeks remained extremely low for much of the 2010s.

It subsequently peaked at approximately **8.8% in March 2021**.

By October 2026 it had fallen to approximately **1.6%**, representing an improvement of approximately **7.2 percentage points** from the post-2020 peak.

## Conclusion

The data show both a long-term deterioration in elective waiting times and a more recent partial recovery.

Importantly, the growth in the waiting list began well before 2020. The waiting list had already almost doubled between its January 2010 minimum and December 2019.

The period around 2020 was associated with a much sharper deterioration across the waiting-time measures. Since then, both 18-week performance and very long waits have improved substantially.

However, by October 2026 the waiting list remained much larger, median waits remained longer, and performance against the 18-week measure remained considerably weaker than before 2020.

## Skills demonstrated

- Python
- pandas
- matplotlib
- Excel data ingestion
- data cleaning
- missing-value handling
- datetime manipulation
- MultiIndex handling
- Boolean filtering
- time-series visualisation
- percentage and percentage-point calculations
- analytical interpretation
- communicating findings from public-sector data

## Limitations

- National aggregates hide variation between individual providers, regions and specialties.
- RTT pathways do not represent unique patients.
- Some national measures contain estimates for non-reporting trusts.
- The analysis is descriptive and does not establish causation.
- Median waiting time does not describe the complete distribution of waiting times.

## Future improvements

Future work could:

- compare individual NHS trusts and regions
- investigate specialty-level variation
- analyse completed RTT pathways
- examine absolute numbers of very long waiters
- develop an interactive Power BI or Tableau dashboard
- apply statistical methods to quantify trends and changes more formally

## Tools

- Python
- pandas
- matplotlib
- Jupyter Notebook

## Repository contents

`nhs_waiting_times.ipynb` — complete cleaning, analysis and visualisation workflow

`data/` — NHS England RTT source workbook

`README.md` — project overview, methodology and findings

## Running the project

The notebook requires Python with:

- pandas
- matplotlib
- openpyxl

Run the notebook from the repository root so that the relative `data/` file path resolves correctly.