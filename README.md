# YMCA Bailey Scholar Donor Analysis

Exploratory data analysis of the YMCA Bailey Scholars program donor dataset, conducted as a volunteer data project through the **Statistics in the Community** club at the University of Illinois Urbana-Champaign.

---

## Overview

The Bailey Scholars program at YMCA Bailey supports students through scholarships and fellowships. This project analyzed 2,000+ donor and scholar records to identify patterns in giving behavior and scholar demographics across graduation year, major, scholarship type, and geography.

Findings were presented directly to YMCA Bailey organizational leadership to support donor outreach and data collection strategy.

---

## Key Findings

- Identified graduation year, school, and major as meaningful predictors of donor engagement
- Mapped geographic distribution of scholars by state to inform regional outreach priorities
- Designed a follow-up survey instrument to close data gaps identified during the analysis

---

## Tools & Methods

**Language:** R  
**Libraries:** tidyverse, ggplot2  
**Methods:** Exploratory data analysis, grouped aggregations, bar chart visualizations, multi-variable analysis

---

## Repository Contents

```
ymca-bailey-donor-analysis/
├── README.md
├── Prelim-EDA-Bailey.Rmd       ← R Markdown analysis file
├── Bailey_Scholars_censored.csv   ← Censored dataset (PII removed)
```

---

## Data & Privacy Note

The original dataset contained personally identifiable information (full names, addresses, phone numbers, emails) and financial fields (gift amounts, gift dates). These columns have been removed from the published version (`Bailey_Scholars_censored.csv`) to protect donor privacy.

**Columns removed:** Name, address, city, zip, phone, email, LinkedIn URL, all gift amount and gift date fields.  
**Columns retained:** Graduation year, degree type, major, scholarship type, board/program affiliations, preferred state.

As a result, analyses examining giving behavior (average first gift by state, donation conversion rates, gift amount by graduation year) are not reproducible from this file. Those findings were delivered directly to organizational leadership and are summarized above.

---

## How to Run

```r
# Install dependencies
install.packages("tidyverse")

# Open Prelim-EDA-Bailey.Rmd in RStudio and knit to PDF
```

Or run interactively chunk by chunk in RStudio with `Bailey_Scholars_censored.csv` in the same working directory.

---

## About

This project was completed as part of volunteer work with the [Statistics in the Community](https://stat.illinois.edu/) club at UIUC, which partners with local organizations to provide pro bono data analysis support.
