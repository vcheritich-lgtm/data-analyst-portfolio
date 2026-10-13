# Healthcare Survey Data Analysis

[← Back to portfolio](../README.md)

## Project snapshot

| | |
|---|---|
| **Project** | Healthcare Survey Data Analysis |
| **My role** | Survey designer and data analyst |
| **Timeframe** | January 2026 to May 2026 |
| **Data** | Anonymized, n = 201, 70 variables |
| **Tools** | Kobo Toolbox, ODK, Google Sheets, STATA, SPSS, Excel |

---

## 1. Background and objectives

This study examined the level of routine health information utilization and the factors influencing its use among healthcare professionals in public health facilities in Kiambu County, Kenya. It focused on behavioral, technical, and organizational factors that may affect how healthcare professionals utilize routine health information in their work. The study aimed to generate insights into the factors associated with health information utilization to support evidence-based decision-making. The findings could inform healthcare facility management and health policymakers in identifying areas for improvement in health information systems, strengthening organizational support, and promoting the effective use of routine health information in healthcare planning and service delivery.


## 2. Questionnaire design and data collection

- **Sections of the questionnaire:** [for example, demographics, access to care, service use, satisfaction]
- **Number of questions and types:** [ ]
- **Skip logic example:** [for example, if the respondent did not visit a facility, skip the facility questions]
- **Validation rules:** [for example, age must be between 0 and 120; required fields; constraint messages]
- **Data collection and management:** [Kobo or ODK deployment, number of enumerators, field checks]

📎 Files: [Questionnaire (PDF)](./questionnaire/questionnaire.pdf) | [Kobo XLSForm](./data_collection/xlsform.xlsx)

![Kobo form screenshot](./data_collection/form_screenshot.png)

## 3. Data cleaning and quality assurance

| Issue found | Records affected | How I handled it |
|---|---|---|
| [Missing values in variable X] | [ ] | [ ] |
| [Duplicate records] | [ ] | [ ] |
| [Out-of-range or inconsistent values] | [ ] | [ ] |
| [Inconsistent labels or coding] | [ ] | [ ] |

**Final dataset:** [number of records and variables after cleaning]

📎 Files: [Cleaning log](./cleaning/cleaning_log.xlsx)

## 4. Analysis

- **Methods and why I chose them:** [frequencies, cross-tabulations, summary statistics, chi-square test, etc.]
- **Software:** [which analyses were done in STATA, which in SPSS]

📎 Files: [STATA do-file](./analysis/analysis.do) | [SPSS syntax](./analysis/analysis.sps)

Example extract:

```stata
* Example: cross-tabulation of facility visit by sex, with chi-square test
tab facility_visit sex, col chi2
```

## 5. Key findings

1. [Finding, with the number that supports it]
2. [Finding]
3. [Finding]

![Chart 1 title](./report/chart1.png)
*[One sentence explaining what the chart shows.]*

![Chart 2 title](./report/chart2.png)
*[One sentence explaining what the chart shows.]*

## 6. Recommendations and takeaways

- **What the findings suggest for decision-makers:** [ ]
- **Limitations of the data or analysis:** [ ]
- **What I learned or would do differently:** [ ]

📎 Full report: [report.pdf](./report/report.pdf)

## 7. Files in this folder

| File | What it contains |
|---|---|
| `questionnaire/questionnaire.pdf` | The survey instrument |
| `data_collection/xlsform.xlsx` | Kobo form with skip logic and validation |
| `cleaning/cleaning_log.xlsx` | Issues found and fixes applied |
| `analysis/analysis.do` | Commented STATA do-file |
| `analysis/analysis.sps` | Commented SPSS syntax |
| `report/report.pdf` | Final summary report |

> **Data note:** All data in this project is [anonymized / simulated / from a public source]. No confidential respondent information is included.
