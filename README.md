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
- Raw PDF in `data/raw/`, cleaned files in `data/processed/`

**Caveats**
- Covers only central-sector projects of Rs 150 crore and above, not all Indian infrastructure.
- Rows span multiple lines in the PDF, revised values sit in brackets, and "(-)" means no revised value, so extraction needs careful cleaning.
- The report notes that projects with revised cost under Rs 150 crore may be under reconciliation.

## Plan
- [ ] Extract Table 6 from the PDF to CSV (pdfplumber)
- [ ] Clean the data (pandas)
- [ ] Analysis and charts → `notebooks/`
- [ ] Power BI dashboard → `dashboard/`
- [ ] 5-slide consulting-style deck → `deck/`
- [ ] 1-page "so what" memo → `memo/`

## Repo Structure
data/raw, data/processed, notebooks, dashboard, deck, memo

## How to Run
```
pip install pandas matplotlib jupyter pdfplumber
```
Open `notebooks/` and run in order.

## Author
Jagan G Nair, Civil Engineering, IIT Hyderabad