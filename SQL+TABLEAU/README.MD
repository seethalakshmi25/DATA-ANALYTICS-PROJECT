# The Economic and Social Impact of the IPL

## Project Overview

The Indian Premier League (IPL) is one of the world's most valuable sports leagues, but its revenue comes from more than broadcasting. Many of its advertisers and sponsors sell products with health or social risks, such as pan masala (including surrogate ads), real-money gaming and sugary snacks.

This project uses **SQL** and **Tableau** to answer two questions:

1. **Who funds the IPL?** How much central contract revenue does it earn, and which partners contribute most?
2. **What is the social cost of that funding?** How risky are the top advertising brands for health and society, and how large are the audiences and revenues behind the riskiest ones?

Raw, messy text data was cleaned and structured with SQL, then visualised in an interactive Tableau dashboard.

## Objectives

- Clean and standardise four raw datasets using SQL.
- Measure IPL central contract revenue in 2025 and split it by revenue stream (media rights vs sponsorship).
- Rank partners and sponsors by their share of total revenue.
- Build a health/social risk index for the top advertising brands.
- Compare the revenue scale of the high-risk companies and project their growth to 2030.
- Present the findings in a single Tableau dashboard.

## Dashboard Highlights

| Visual | What it shows |
|---|---|
| **Total central contract revenue (2025)** | A KPI figure of **₹10,215 Cr** |
| **Revenue contributors by %** | Each partner's share of total 2025 revenue, coloured by revenue stream |
| **Health / social risk index** | A risk score for each of the top advertising brands, banded High, Medium or Low |
| **Projected CAGR until 2030** | Current vs projected revenue for the top 5 companies with a high risk index |

## Datasets

Four raw tables were imported into a MySQL database (`ipl_impact`) and cleaned into four analysis-ready tables.

| Raw table | Clean table | Contents |
|---|---|---|
| `raw_advertisers` | `clean_advertisers` | Advertiser brands, category, brand ambassadors, celebrity influence and health/social risk |
| `raw_contracts` | `clean_contracts` | IPL central contracts: partner, 2025 amount, total deal value and duration |
| `raw_revenue_demography` | `clean_revenue_demography` | Company revenue (low/high/mid), fiscal year, and audience demographics (age, income, gender, rural/Tier 2–3 reach) |
| `raw_summary_demography` | `clean_summary_demography` | Income-group summary: income range, estimated user population and key characteristics |

## Tools and Technologies

- **SQL (MySQL):** data cleaning, text parsing and feature creation
- **Tableau:** dashboard design, calculated fields and visual analysis
- **CSV:** exchange format between SQL and Tableau

## Methodology

### 1. Data Validation
Confirmed all four raw imports by comparing row counts across the tables (`UNION ALL` of `COUNT(*)`).

### 2. Data Cleaning in SQL

Every table was rebuilt with `DROP TABLE IF EXISTS` and `CREATE TABLE ... AS SELECT`, so the script can be re-run safely.

**`clean_advertisers`**
- Removed stray spaces with `TRIM` and `REPLACE`.
- Split the combined risk column into two: `risk_level` (Extremely High / Moderate / Low) and `risk_driver` (Carcinogenic / surrogate ads, Gambling, Sugar content, None), using `CASE WHEN ... LIKE`.
- Rajshree and Kamla Pasand only carry the label *Carcinogenic (Surrogate Ads)* in the source. They were assigned **Extremely High**, the same level as Vimal. This is an assumption and can be changed.

**`clean_contracts`**
- Converted `n/a` to `NULL` with `NULLIF`, so the amount columns could be cast to `DECIMAL`.
- Parsed the duration text (e.g. `5 Years (2024 - 2028)`) into `duration_years`, `start_year` and `end_year` using `SUBSTR`, `INSTR` and `LENGTH`.
- Added `revenue_stream` (Media rights for broadcasters/streaming, Sponsorship for the rest) and an `amount_disclosed` flag.

**`clean_revenue_demography`**
- Extracted numeric revenue from sentence-like text (e.g. `6,384 (FY23)`), splitting ranges such as `2,000-2,500` into `revenue_cr_low`, `revenue_cr_high` and `revenue_cr_mid`.
- Derived `fiscal_year` from the `FY` marker.
- Created 1/0 flags: `is_estimate`, `is_group_level`, `is_disclosed`, `reaches_rural` and `reaches_tier23`.
- Parsed `core_age_min`, `core_age_max` and `male_pct` from demographic text, and repaired broken source URLs.

**`clean_summary_demography`**
- Converted income bands such as `< 3 Lakhs` and `3 - 7 Lakhs` into `income_min_lakh` and `income_max_lakh`.
- Converted population text such as `~150 to 200 million` into `users_low_mn`, `users_high_mn` and `users_mid_mn`.

A step-by-step walkthrough of every query, including how the character-position logic works, is in `sql_step_by_step_documentary.txt`.

### 3. Analysis and Visualisation in Tableau
- Connected the cleaned CSV outputs to Tableau.
- Calculated total 2025 revenue and each partner's share of the total (`% of Total Amount Cr 2025`).
- Built the health/social risk index per advertiser and grouped it into High, Medium and Low bands.
- Compared current revenue (`revenue_cr_mid`) with projected revenue for the high-risk companies, to show the projected CAGR to 2030.
- Combined everything into one dashboard.

## Key Insights

- **Total central contract revenue in 2025 was ₹10,215 Cr.**
- **Media rights account for about 93% of it.** JioCinema (Viacom18) at ₹4,751 Cr and Star Sports at ₹4,715 Cr each contribute roughly 46%. The remaining 7% comes from sponsors: Tata Group (₹500 Cr), My11Circle (₹125 Cr), Angel One (₹82 Cr) and RuPay (₹42 Cr).
- **Several top advertisers fall in the high-risk band.** Vimal Elaichi, Kamla Pasand, Rajshree and Dream11 (Sporta) score 94–100, followed by My11Circle and PokerBaazi at 88. Brands like Britannia 50-50, Parle and Reliance Consumer Products score 47, and Amazon Prime scores lowest at 32.
- **The risk drivers cluster into two categories:** pan masala (carcinogenic / surrogate ads) and real-money gaming.
- **High-risk brands are large businesses.** Dream11 (₹6,384 Cr, FY23), Vimal Pan Masala (₹5,267 Cr, FY24, DS Group level) and My11Circle (about ₹2,250 Cr, FY23 estimate) are among them.
- **Their audiences are broad.** The pan masala brands reach lower and middle-income groups and rural areas, while gaming brands target young, mostly male, urban and Tier 2/3 users.

## Limitations

- **Undisclosed figures:** CEAT, Wonder Cement and Aramco have no disclosed amounts, and neither do Kamla Pasand and Rajshree. They appear as blanks or missing bars in the charts.
- **Group-level revenue:** Vimal's figure is for the whole DS Group, not the brand alone (`is_group_level = 1`).
- **Estimates:** My11Circle's revenue is a range estimate (`is_estimate = 1`), and revenue years differ across companies (FY23 vs FY24).
- **Risk assumption:** Rajshree and Kamla Pasand's risk level was assigned from Vimal, as described above.
- **Association, not causation:** the dashboard describes the revenue and risk landscape and does not prove health outcomes.

## Skills Demonstrated

SQL Data Cleaning | String Parsing (`SUBSTR`, `INSTR`, `CAST`) | CTEs | `CASE` Logic | Tableau | Calculated Fields | Dashboard Development | Data Storytelling | Business and Social Impact Analysis

## Repository Contents

```
SQL+TABLEAU/
├── README.md
├── sql_step_by_step_documentary.txt   # annotated SQL cleaning walkthrough
├── advertisers_cleaned.csv
├── contract_cleaned.csv
├── revenue_cleaned.csv
├── summary_cleaned.csv
└── dashboard.png
```

## How to Reproduce

1. Import the four raw CSVs into a MySQL database named `ipl_impact`.
2. Run the cleaning queries from `sql_step_by_step_documentary.txt` in order: advertisers, contracts, revenue demography, then summary demography.
3. Export the four `clean_` tables as CSV.
4. Open the Tableau workbook, or connect the CSVs to Tableau and rebuild the visuals.

## Author

**Seethalakshmi PS**
[GitHub](https://github.com/seethalakshmi25)
