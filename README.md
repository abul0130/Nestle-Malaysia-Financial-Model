# Nestlé (Malaysia) Berhad — Integrated Financial Model

A three-statement financial model and discounted cash flow (DCF) valuation of **Nestlé (Malaysia) Berhad** (Bursa Malaysia: **4707 / NESTLE**), built as an educational portfolio project.

> **Not investment advice.** Historical figures, forecast assumptions and valuation inputs should be independently verified before any investment decision.

## Highlights

- Historical financials for **FY2021–FY2025**
- Integrated forecast for **FY2026E–FY2031E**
- Linked income statement, balance sheet and cash-flow statement
- Supporting schedules for PP&E, working capital, debt, cash sweep and retained earnings
- **Base / Bull / Bear** scenario switch
- FCFF DCF valuation with WACC build-up, terminal value and equity bridge
- WACC × terminal-growth sensitivity grid
- Ratio analysis and dashboard charts
- Built-in integrity checks: balance-sheet balance, cash tie-out, historical tie-outs, revolver and minimum-cash checks

## How to use

1. Open `Nestle_Malaysia_Financial_Model.xlsx` in Microsoft Excel or LibreOffice Calc.
2. Start on the **Cover** sheet for live headline outputs.
3. Change the scenario on **Assumptions!C2**:
   - `1` = Base case
   - `2` = Bull case
   - `3` = Bear case
4. Review the assumptions on the **Assumptions** sheet before relying on the outputs.
5. Confirm that **Checks!C2** reads `ALL OK`.

## Workbook guide

| Sheet | Purpose |
|---|---|
| Cover | Headline outputs, sheet guide, formatting note and caveats |
| Assumptions | Scenario control and forecast drivers with rationale |
| Historical | FY2021–FY2025 reported inputs and sources |
| IS / BS / CF | Integrated three financial statements |
| Schedules | PP&E, working capital, debt, revolver, net debt and retained earnings |
| DCF | WACC, FCFF, terminal value, equity bridge, multiples and sensitivity |
| Ratios | Growth, margins, returns, efficiency, leverage and per-share metrics |
| Checks | Model integrity and forecast reasonableness checks |
| Dashboard | Scenario-responsive charts |

## Formatting

- Black text on a white background throughout the model sheets
- **Bold text** — headings and key figures
- Main inputs are on the **Assumptions**, **Historical** and **DCF** sheets
- Statement and schedule sheets are formula-driven
- Dashboard charts keep their colours for readability

## Base-case snapshot

At the model date, the base case produced a DCF value of approximately **RM62.83 per share**, compared with the input market price of **RM94.70** (20 November 2026), using a WACC of approximately **8.0%** and terminal growth of **3.0%**. These are model outputs based on the stated assumptions, not a recommendation.

## Sources and limitations

- Historical data were sourced from S&P Global Market Intelligence via stockanalysis.com, accessed November 2026; FY2025 headlines were checked against Nestlé Malaysia's Q4 FY2025 results.
- Aggregator data may be rounded, and some lines are balancing or aggregated categories. Verify against Bursa Malaysia filings and annual reports for audit-grade use.
- Forecast drivers, beta, equity risk premium, cost of debt and terminal growth are modelling assumptions, not company guidance.
- Update the share price, risk-free rate and beta before reusing the valuation.
- The valuation date in the workbook is **31 December 2026**, with explicit FCFF discounted for FY2027E–FY2031E.

## Author

**Abul Hosen**  
Bachelor of Finance (Islamic Finance) (Hons), Albukhary International University  
GitHub: [@abul0130](https://github.com/abul0130)
