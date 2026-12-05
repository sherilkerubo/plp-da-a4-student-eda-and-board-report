# PLP Data Analytics · Assignment 4 — Student EDA and Board Report

Two engagements, one repository: **finding the story** (exploratory data analysis for a county education office) and **telling the story** (a one-page visual report and live dashboard for the Duka Electronics board).

## Repository contents

| Path | What it is |
|---|---|
| `generate_data.py` | Creates both datasets: student performance (seed 55) and Duka Electronics sales (seed 2026) |
| `student_eda.ipynb` | Engagement 1 — five-step EDA (Structure, Univariate, Bivariate, Multivariate, Hypotheses) plus Findings, Recommendations, Limitations |
| `board_report.ipynb` | Engagement 2 — storyboard, chart code, chart makeover, one-page report |
| `figures/` | EDA charts (`eda_*.png`) and the makeover pair `before.png` / `after.png` |
| `reports/duka_board_report.png` (+ `.pdf`) | The final one-page board report |
| `dashboard.md` | Looker Studio dashboard link and screenshots |
| `data/duka_sales_for_looker.csv` | Cleaned file used by the dashboard |
| `requirements.txt` | Python libraries |

## How to run

```bash
git clone https://github.com/<your-username>/plp-da-a4-student-eda-and-board-report.git
cd plp-da-a4-student-eda-and-board-report
pip install -r requirements.txt
pip install notebook          # only needed to open the notebooks
python generate_data.py       # writes student_performance.csv and duka_sales.csv
jupyter notebook              # run student_eda.ipynb then board_report.ipynb (Kernel > Restart & Run All)
```

Both notebooks create the CSV they need automatically if it is missing, and save their charts to `figures/` and `reports/`. Notebooks are committed with all outputs visible.

---

## Engagement 1 · County Education Office

**Question:** Which learners are most at risk of poor performance, and what is associated with better results?
**Data:** 1,200 students (one row per student), six counties, two school types. No missing values, no duplicates, no invalid values.
**Method:** Structure → Univariate → Bivariate → Multivariate → Hypotheses, with `average_score` (mean of maths, English, science) and `performance_band` (`pd.cut`: At Risk < 60, Meeting 60–74, Exceeding ≥ 75).

### Five key insights

1. **8.3% of learners (99 of 1,200) are At Risk.** 56.0% are Meeting and 35.8% Exceeding. The at-risk group is small enough to target directly.
2. **Study hours are the strongest real driver of scores** (r = 0.70). The trend line (`np.polyfit`) gives **slope ≈ +2.1 points per weekly study hour, R² ≈ 0.50**. At Risk share falls from ~21% in the lowest study-hour quartile to under 1% in the highest.
3. **Low attendance is the clearest warning sign.** Learners attending 70% of days or fewer are At Risk ~24% of the time, versus ~3% for those above 85%.
4. **Public-school learners carry most of the risk.** They score 5.5 points lower than private-school learners (70.5 vs 76.0) and are At Risk 10.9% of the time versus 1.5%. The gap persists in every attendance band and study-hour quartile, so it is not explained by those habits alone.
5. **County and gender are poor targeting variables.** Gender differs by 0.2 points. Nairobi has the highest At Risk share (9.2%), but the county differences are within chance variation (permutation test p ≈ 0.92).

**Recommendations:** (1) Target public-school learners with low attendance and low study time, not whole counties or genders. (2) Build the programme around attendance follow-up and structured study time, and pilot it with a comparison group to test whether it works.

**Limitations:** these are associations, not causes. Household income, parental support and other unmeasured factors may sit behind attendance, study hours and school type. The data is one cross-section, study hours are likely self-reported, scores are capped at 100, and the dataset is synthetic. The linear trend line explains only half the variation and should not be extrapolated.

Charts (made with pandas `.plot()`): `figures/eda_hist_study_hours.png`, `eda_box_study_hours.png`, `eda_bar_performance_bands.png`, `eda_bar_at_risk_by_county.png`, `eda_corr_heatmap.png`, `eda_multivariate_school_gap.png`, `eda_scatter_trend.png`.

---

## Engagement 2 · Duka Electronics Board

**Audience:** non-technical board members reading on their phones. **Decision:** where to focus in H2 2026.
**Data:** 1,000 orders, five branches, five products, three channels, 1 Jan–29 Jun 2026. There is no cost or profit column, so the report is about revenue (quantity × unit price).
**Big Idea:** sales were flat in Q2 and depend heavily on laptops. In H2, protect laptop sales, find out why Mombasa and Nakuru slipped, and test growing online.
**Deliverables:** storyboard and chart code in `board_report.ipynb`, the chart makeover (`figures/before.png` → `figures/after.png`), the one-page report below, and a Looker Studio dashboard (`dashboard.md`).

### Final one-page board report

![Duka Electronics H1 2026 board report](reports/duka_board_report.png)

### Chart makeover

| Before | After |
|---|---|
| ![before](figures/before.png) | ![after](figures/after.png) |

### Board Summary (150 words)

> Duka Electronics sold KES 72 million of goods in the first half of 2026 across 1,000 orders. Sales were flat: April to June brought in almost exactly the same as January to March. June was our weakest month, 19% below the April peak. Our sales depend heavily on laptops, which make up 58% of revenue from only 22% of orders. Behind the flat total, Mombasa and Nakuru each fell about 26% in the second quarter, almost entirely because of laptop sales, while Eldoret grew 50%. We recommend three priorities for the second half. First, protect laptop sales by keeping them well stocked and promoted. Second, find out why laptop sales dropped in Mombasa and Nakuru. Third, test more online marketing, since online already brings in about a third of our revenue. Together, these steps protect our biggest earner, fix the weak spots and build on a channel that already works.

---

## Notes

- `generate_data.py` contains the student generator (seed 55) exactly as supplied and the Duka generator (seed 2026), also exactly as supplied.
- All figures quoted above are calculated in the notebooks; chart titles are built from the data with f-strings.
