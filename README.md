# Coca-Cola (NYSE: KO): equity valuation

A full valuation of The Coca-Cola Company as of 30 October 2026, with a written report and an Excel model: segment-level revenue forecast, DCF, APV, dividend discount model and trading multiples.

**[Read the report (PDF)](report/Coca-Cola_Equity_Valuation_Report.pdf)** · **[Download the model (Excel)](model/Coca-Cola_Valuation_Model.xlsx)**

> Group project for **Corporate Finance** at Nova School of Business and Economics (Nova SBE), 2026. **Grade: 18/20.**

## Our conclusion: SELL

We value the shares at **$72.95**, 22.5% below the market price of $94.08.

![Football field chart: the range and base value per share for each valuation method, compared with our weighted value of $72.95 and the market price of $94.08](images/football_field.png)

* **The operating outlook is solid, but it does not support the price.** We forecast organic growth of about 4.7% a year in 2027-2031, inside management's own 4-6% target, and the DCF still reaches only $77.53.
* **The low risk of the business is already in the numbers.** The cost of equity is 7.33% and the WACC 7.19%.
* **The shares are expensive against peers and their own history.** They trade at 26.9 times expected earnings, 37% above the median of nine peers and above their ten-year average of 23.0 times.

**What could prove us wrong.** The terminal value is 82% of enterprise value, so the result depends on WACC and long-term growth. A WACC one point lower lifts the DCF to $100.47. At our cash flows, the market price implies a WACC of about 6.4% or perpetual growth of about 3.9%. A favourable ruling in the tax dispute with the IRS would add about $2.5 per share to the DCF.

## How we got there

| Step | What we did |
|---|---|
| **Forecast** | Revenue built for each segment from volume, price/mix, currency and disposals, 2026-2031, plus a terminal year. Margins change only with the business mix |
| **Cost of capital** | Beta from a sample of 94 soft-drink companies, unlevered and relevered at Coca-Cola's own debt level. Its regression beta (0.28, R² of 7%) was too unstable to use and serves as a cross-check |
| **DCF** (60%) | Free cash flow discounted at the WACC, then adjusted for net debt, equity stakes, the sale of the African bottler CCBA and the expected cost of the IRS dispute |
| **Multiples** (35%) | 22 candidates scored on six criteria, nine selected. EV/EBITDA and P/E on expected results, 17.5% each |
| **Dividend discount model** (5%) | Two stages, with a payout that converges to the level consistent with long-term growth |
| **APV** (0%) | Cross-check of the DCF. It gives the same $77.53, as it should under a constant debt-to-equity policy |
| **Sensitivity** | WACC and growth grid, plus shocks to growth, margins and working capital |

## The model

18 linked sheets. Start from `Summary`, then follow `Assumptions`, `Revenues`, `WACC` and `DCF`; `Football Field` brings the methods together. Blue cells are inputs and black cells are formulas (the full colour key is on the cover sheet).

This is a **public version** of the workbook we submitted:

* The data downloaded from Bloomberg are removed, because their licence does not allow redistribution: share price and index series, the peers' raw figures and consensus estimates. We kept the peers' market values and the multiples we calculated, the three next-twelve-month figures for Coca-Cola that those multiples are applied to (sales, EBITDA and EPS) and the lines of its financial statements that the model uses.
* The 281 formulas that read those data now show their result as a fixed number. The other 5,400 or so are live, so you can change the assumptions and see the value change. The peer multiples do not update.
* All results are the same as in the submitted version.

The report is the submitted one, without the student numbers.

## My role

The project was developed by a team of five: Luca Bortolato, Luca Cortellese, Pietro Garassino, Elena Gobbo and me, Veronica Irma Petrelli.

I worked across the whole project, from the forecasts and the Excel model to the valuation and the written report.

## Sources

Coca-Cola's Forms 10-K and 10-Q, Bloomberg, Damodaran Online, FRED, the Kenneth R. French Data Library, GlobalData and the IMF. The full list is in the report.

## Use of generative AI

As stated in the report, generative AI was used to support the drafting and editing of the report and to cross-check calculations. All figures, sources and assumptions were verified by the group, which takes full responsibility for the analysis and conclusions.

*University project, not investment advice. Not affiliated with or endorsed by The Coca-Cola Company.*
