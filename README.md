# Delayed & Cost-Overrun Infrastructure Projects in India

Analysis of delayed and cost-overrun central-sector infrastructure projects using MoSPI data.

## Key Findings
- [Finding 1 with a number, e.g. "X% of projects are delayed, avg Y months"]
- [Finding 2]
- [Finding 3]

## Business Question
1. Which sectors and ministries have the biggest cost overruns (in Rs and %)?
2. Do delays cause cost overruns? Time overrun (months) vs cost overrun %, plus projects already past their original completion date with no revised date (hidden delays).

## Data
- **Source:** MoSPI Flash Report on Central Sector Infrastructure Projects (October 2026), published via the PAIMANA portal (paimana-proj.mospi.gov.in)
- **Report PDF:** [FlashReport_October_2026](https://mospi.gov.in/uploads/publications_reports/publications_reports1795599340535_d31dd174-d306-4bed-af38-0f3cfb1750aa_FlashReport_October_2026_%281%29_.pdf)
- **Used:** Table 6 "All Ongoing Projects" (pages 56-157), 1,862 projects
- **Raw PDF:** `data/raw/` | **Cleaned dataset:** `data/processed/paimana_projects_clean.csv` (1,862 rows × 23 columns)
- **Scope:** central-sector projects of Rs 150 crore and above only, not all Indian infrastructure. The report notes that projects with revised cost under Rs 150 crore may be under reconciliation.

### How it was extracted
Code: `notebooks/pdf_extract.ipynb`
- `pdfplumber` extracted the table page by page
- Rows with a numeric Sl.No are projects; heading rows set the current ministry and sector; "Total (n)" rows were skipped
- Multi-line cells were split into original value vs bracketed revised value (cost, dates, completion date)
- "(-)" and "NA" became missing values; commas and brackets were removed; dates were parsed as MM/YYYY
- The project cell was split into project name, agency and project code

### Validation
- 1,862 rows, Sl.No 1-1862 all unique, project codes all unique
- For all 30 ministry/sector groups, project count, original cost, revised cost and expenditure **match the PDF's own "Total (n)" rows exactly**
- Grand totals: original cost Rs 3,482,840.04 crore; revised cost Rs 3,811,291.87 crore
- Covers 17 ministries/departments, 21 sector names and 30 ministry-sector groups

### Data dictionary (`paimana_projects_clean.csv`)
Costs are in Rs crore. Dates are month-level (day set to 1).

| Column | Meaning |
|---|---|
| `page` | PDF page the row came from |
| `sl_no` | Serial number in Table 6 (1-1862) |
| `ministry` | Ministry/department |
| `sector` | Sector |
| `project_name` | Project name |
| `agency` | Implementing agency (spellings not standardised in the source) |
| `project_code` | Project code |
| `state` | State(s) / location |
| `approval_date` | Date of approval |
| `start_date` | Date of start |
| `orig_doc` | Original date of completion |
| `rev_doc` | Revised date of completion (a revised target, not an actual completion) |
| `orig_cost` | Original cost |
| `rev_cost` | Revised cost |
| `expenditure` | Expenditure so far |
| `progress` | Physical progress (%) |
| `delay_months` | `rev_doc` minus `orig_doc`, in months |
| `cost_overrun_cr` | `rev_cost` minus `orig_cost` |
| `cost_overrun_pct` | Cost overrun as % of `orig_cost` |
| `date_group` | Completion-date status as of 1 Oct 2026 (has a revised date / not yet due / past original date with no revised date) |
| `date_flag` | Marks rows where an implausible source date was set to missing |
| `delay_flag` | Marks delays below -24 months (revised date far earlier than original) |
| `cost_flag` | Marks cost changes below -50% |

Flags mark questionable rows. Nothing was deleted or invented.

## Plan
- [x] Extract Table 6 from the PDF to CSV (pdfplumber)
- [x] Clean the data (pandas)
- [ ] Analysis and charts → `notebooks/`
- [ ] Power BI dashboard → `dashboard/`
- [ ] 5-slide consulting-style deck → `deck/`
- [ ] 1-page "so what" memo → `memo/`

## Repo Structure
data/raw, data/processed, notebooks, dashboard, deck, memo

## How to Run
```
pip install -r requirements.txt
```
Open `notebooks/` and run in order.

## Author
Jagan G Nair, Civil Engineering, IIT Hyderabad