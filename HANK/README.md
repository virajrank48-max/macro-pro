# Do Interest-Rate Hikes Change Household Spending in India?

An R Markdown analysis of how RBI repo-rate changes affect household spending, across **income groups** and **urban vs rural** households. It uses about 5 years of monthly data (CMIE, RBI, MoSPI).

**Main question:** if the RBI raises the repo rate by 25 basis points, how much does household spending change over the next 12 months, and does it differ by income group or by urban / rural?

## Main findings (plain English)

* A 25bp hike has **no clear effect** on total household spending. Estimates are small and mostly not statistically different from zero.
* **All households:** national about 0%, urban about -0.6% to -1.0%, rural about -0.5% to -0.8%. Urban and rural are not clearly different.
* The **clearest pattern** is in **richer urban households** (monthly spend above Rs 40k): spending falls after hikes in more than one method. This fits a loan and asset-price channel.
* Positive results for **low-income bands** should not be read as "hikes raise spending". Households move between CMIE income bands as incomes rise, so band totals mix spending changes with movement between bands.
* Policy lesson: the repo rate is a weak lever on household spending month to month. Prices, activity and festivals matter more.

## Analysis flow

```text
1. Load data         Book2.xlsx (national spend + repo, IIP, CPI) and CMIE urban/rural file
2. Prepare           growth rates, repo change, festival (October) dummy, Covid dummy
3. Explore (EDA)     summary stats, trends, growth spread, correlations, income-band shares
4. Check data        ADF and KPSS stationarity tests -> model growth rates, not levels
5. Three models      A) VAR + Cholesky decomposition  (impulse responses)
                     B) ARDL + bounds test            (short run and long-run link)
                     C) Robust OLS (Huber)            (less affected by odd months)
6. Run for           National, Urban, Rural (6 series each: all groups + 5 income bands)
7. Results           tables, charts, plain-English interpretation, limitations
```

## Methods in one line each

| Method | What it answers |
|---|---|
| Descriptive stats and charts | What do the data look like? |
| ADF / KPSS tests | Are the series stable enough to model? (Levels trend; growth rates are stable.) |
| VAR + Cholesky | How does spending respond, month by month, to a repo shock? Order: IIP growth, CPI, repo change, spending growth. |
| ARDL + bounds test | What is the total short-run effect of repo changes? Do repo and spending move together in the long run? |
| Robust OLS (Huber) | Same effect, with less weight on extreme months. Compared with OLS using Newey-West standard errors. |

All effects are rescaled to a **+25bp repo hike**.

## Repository contents

| File | Description |
|---|---|
| `monetary_policy_consumption.Rmd` | Full analysis code and write-up (start here) |
| `monetary_policy_consumption.html` | Knitted report with results and charts (download and open in a browser) |
| `results_summary.csv` | Results table produced by the code |
| `README.md` | This file |

## How to run

1. Install R (4.1 or later) and RStudio.
2. Install the packages:
   ```r
   install.packages(c("readxl", "dplyr", "tidyr", "ggplot2", "tseries",
                      "vars", "ARDL", "MASS", "sandwich", "knitr"))
   ```
3. Put the data files in the same folder as the `.Rmd`. The file names must match `book2_path` and `cmie_path` at the top of the setup chunk.
4. Open `monetary_policy_consumption.Rmd` in RStudio and click **Knit**.

Settings you can change at the top of the file: `shock_size` (default 0.25), `n_boot` (bootstrap repeats, 200 by default; use 500 for final results) and the random seed.

## Data

| Data | Source | Notes |
|---|---|---|
| Spending by income group (national) | CMIE | Monthly, Feb 2021 to Jan 2026 (in `Book2.xlsx`) |
| Spending by income group, urban and rural | CMIE | Total expenditure, Rs million, Sep 2021 to Aug 2026 |
| Repo rate | RBI | Monthly |
| IIP index | MoSPI | Monthly |
| CPI inflation | MoSPI | Monthly |

The urban / rural file runs to Aug 2026 but the macro series end in Jan 2026, so urban and rural models use Sep 2021 to Jan 2026.

> **Data licence:** CMIE data is paid and may not be redistributable. Check your licence before uploading the raw data files. If you leave them out, the code will not run until the files are added.

## Limitations

* Short sample (about 48 to 59 monthly observations, about 10 repo-rate changes), so the tests have low power. "No effect found" is not "no effect exists".
* Spending is nominal (not adjusted for inflation).
* CPI has some repeated months, which suggests partly interpolated data.
* CMIE income bands are fixed in rupees, so households move up bands over time. Trust the **All groups** rows most.
* Repo changes are often expected by markets, so they are not pure surprises.
* 18 series and 3 methods were run, so some "significant" results can occur by chance. Trust patterns that repeat across methods.
* VAR lag length (2) and ARDL / OLS repo lags (4) are fixed for simplicity.
