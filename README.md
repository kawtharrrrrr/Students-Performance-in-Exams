# Students Performance in Exams

An Excel analysis of 1,000 students' exam results (math, reading and writing) to understand how gender, race/ethnicity, the school lunch program, test preparation and parental education relate to performance.

![Excel dashboard](images/dashboard.png)

## Questions

- Does performance differ by **gender**?
- Does it differ by **race/ethnicity group**?
- Does the **school lunch program** (standard vs. free/reduced) matter?
- Does completing a **test preparation course** matter?
- How does **parental level of education** relate to scores?

## Data

Source table: `StudentsPerformance.csv` (1,000 students; scores for math, reading and writing plus gender, race/ethnicity, parental education, lunch and test preparation course).

### Preparation

Three columns were added before the analysis:

| Column | Meaning |
|---|---|
| `Degree` | Overall score across the three subjects |
| `Mark` | Overall performance converted to letter grades (A-F) |
| `Pass/Fail` | Pass when the score reaches the threshold of 60 |

## Key findings

- Average overall score is **67.77**; **71.5%** of students pass and **28.5%** fail.
- **Gender:** male students score higher in math (68.73 vs. 63.63), while female students score higher in reading (72.61 vs. 65.47) and writing (72.47 vs. 63.31).
- **Race/ethnicity:** averages vary only slightly between groups.
- **Lunch program:** students on the standard plan average **70.84** vs. **62.20** for free/reduced.
- **Test preparation:** students who completed the course are concentrated in passing grades, while students with no preparation account for most of the failing grades (225 students with grade F).
- **Parental education:** students whose parents hold a master's or bachelor's degree score above the overall average; those with high school education score below it.

## Recommendations

1. Make test preparation courses more widely available and encourage participation.
2. Offer academic support for students on free/reduced lunch plans to help close the gap.
3. Provide balanced reinforcement: math support for male students, reading/writing support for female students.
4. Run school-family workshops to help parents with lower educational backgrounds support home study.

## Repository structure

```
analysis/   Excel workbook with the analysis and dashboard
report/     Full written report (Word)
images/     Dashboard screenshot
```

## Tools

Microsoft Excel (calculated columns, pivot tables, dashboard) and Word (report).
