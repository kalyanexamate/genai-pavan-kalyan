# FilingLens

## Product
FilingLens answers questions about US company filings. It returns the exact figure, the fiscal period, and a citation to the filing and page.

## Who will use it
An equity research analyst at a Mumbai fund covering US technology companies.

## Problem
Financial figures are spread across years of annual and quarterly filings. An analyst can accidentally use a number from the wrong fiscal period or miss that a figure was later restated.

## Data source and size
SEC EDGAR annual reports (10-K) and quarterly reports (10-Q).
Start with Apple, Microsoft, NVIDIA, Amazon, and Alphabet.
The long-term target is 10,000+ filings.

Data source: https://www.sec.gov/search-filings/edgar-application-programming-interfaces

## Hardest problem
Find the exact value in a table, match it to the correct fiscal period, cite the filing and page, and identify whether the value was later restated.

## Success metric
Achieve at least 95% exact numeric accuracy on a 60-question test set. Both the value and the fiscal period must be correct.

## 10 user questions
1. What total net sales did Apple report for fiscal year 2024?
2. What operating income did Microsoft report for fiscal year 2024?
3. What revenue did NVIDIA report for fiscal year 2024?
4. What net sales did Amazon report for the quarter ended March 31, 2024?
5. What total revenue did Alphabet report for the quarter ended June 30, 2024?
6. How much did Apple report in research and development expenses for fiscal year 2024?
7. What were Amazon's operating cash flows for fiscal year 2024?
8. How much did NVIDIA's reported revenue change from fiscal year 2023 to fiscal year 2024?
9. What cash and cash equivalents did Microsoft report at the end of fiscal year 2024?
10. Unanswerable from the filings: What exact revenue will Apple actually report for fiscal year 2030? Historical filings do not contain the actual result for that future period.
