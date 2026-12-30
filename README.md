# Hotel Earnings Releases vs. SEC Filings

I checked four hotel companies' earnings releases against their SEC filings. Reported figures matched. Adjusted profits did not match reported ones, and in Q4 2025 they were \$131M to \$250M higher.

## Try the dashboard

- [Open the interactive dashboard](https://yongshilin.github.io/hotel-earnings-vs-sec-filings/)
- [Download the Excel version](https://yongshilin.github.io/hotel-earnings-vs-sec-filings/Hotel_FinPR_Dashboard.xlsx)

The dashboard shows revenue, net income, adjusted EBITDA and margins for each company and quarter, plus Q4 2025 reported vs. adjusted net income. It has a button to save the page as a PDF.

**Read the guides**
- [One-page guide for newer readers](Hotel_Earnings_Guide_Short.pdf)
- [Full 3-page guide](Hotel_Earnings_Guide.pdf)
- [Analysis notebook](sec-hotels-finpr.ipynb)

## The question

Do the numbers in a hotel company's earnings release agree with what the company files with the SEC? And how large is the gap between "reported" and "adjusted" results?

## Scope

- **Companies:** Hilton, Hyatt, Marriott, Wyndham
- **Quarters:** Q3 2025, Q4 2025, Q1 2026, Q2 2026
- **Measures checked:** revenue, net income attributable to the company, diluted EPS
- **Sources:** company earnings releases (Exhibit 99.1) and SEC financial statement data from public sources/official websites

## Method

1. Extracted revenue, net income and diluted EPS from each release.
2. Matched them to SEC financial statement data for the same company and period.
3. Q4 2025 is calculated as the full year minus the first nine months, because annual reports do not show the fourth quarter alone.
4. Compared reported and adjusted net income for Q4 2025 and confirmed each company's reconciliation adds up.
5. Tabulated Adjusted EBITDA, which does not appear in SEC financial statements, from the releases.
6. Built an interactive dashboard (PDF and excel version can be downloaded in the web) and Excel workbook from the checked tables.

## Findings

- Revenue and net income in the releases match SEC data for all four companies in all four quarters.
- Q4 2025 adjusted net income was higher than reported at every company: Hilton \$190M, Hyatt \$146M, Marriott \$250M, Wyndham \$131M.
- Hyatt and Wyndham reported Q4 2025 losses but showed adjusted profits.
- Each company defines "adjusted" differently, so adjusted figures are not directly comparable across companies.

## Outputs

![Net margin by quarter](outputs/net_margin_by_quarter.png)

- [Table 1: Net margin %](outputs/table1_net_margin_pct.csv)
- [Table 2: Q4 2025 reported vs. adjusted net income](outputs/table2_q4_2025_reported_vs_adjusted.csv)
- [Table 3: Adjusted EBITDA ($M)](outputs/table3_adjusted_ebitda_M.csv)
- [Table 4: Adjusted EBITDA margin %](outputs/table4_adjusted_ebitda_margin_pct.csv)
- [Q4 2025 reported vs. adjusted (chart data)](outputs/q4_2025_reported_vs_adjusted.csv)
- [Adjusted EBITDA by quarter](outputs/adjusted_ebitda_by_quarter.csv)
- [Source check, all rows](outputs/source_check_all.csv)
- [Data log](outputs/data_log.csv)
- Interactive dashboard (`index.html`) and Excel version (`Hotel_FinPR_Dashboard.xlsx`)

## Repository contents

```
guides/      Short and full guides (PDF)
notebooks/   Analysis notebook
outputs/     Checked tables, chart and data log (CSV, PNG)
```

## Limits

- Q4 2025 figures are derived by subtraction, so Q4 EPS is approximate. Wyndham's release shows a loss of \$0.80 per share, while the subtraction gives \$0.76. The release figure is used.
- Adjusted figures follow each company's own definitions.
- Hyatt changed its Adjusted EBITDA definition in Q1 2026, so Q3 and Q4 2025 are shown on the new basis.
- Adjusted EBITDA margins use total revenue, including pass-through reimbursements, and are not company-reported margins.

## Disclaimer

For education only. This is not investment advice, and it is not affiliated with or endorsed by any company named.

## About

Yongshi Lin | 14yslin@gmail.com
