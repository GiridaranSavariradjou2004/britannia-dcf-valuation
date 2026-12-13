# Britannia Industries – 3-Statement Model & DCF Valuation

An integrated financial model and discounted cash flow (DCF) valuation of **Britannia Industries Ltd** (NSE: BRITANNIA), built in Excel.

- **Project 1:** Integrated 3-statement model (Income Statement, Balance Sheet, Cash Flow) with a 5-year forecast.
- **Project 2:** FCFF-based DCF valuation, driven live by the Project 1 forecast.

> Educational portfolio project. Not investment advice.

---

## Headline result (Base case)

| Metric | Value |
|---|---|
| WACC | 11.44% |
| Terminal growth | 6.0% |
| Enterprise Value | ₹49,614 cr |
| Equity Value | ₹51,844 cr |
| **Implied value per share** | **₹2,152** |
| Market price (NSE close, 8 Dec 2026) | ₹4,904 |
| Upside / (downside) | **-56%** |

Scenario outputs (selector on the `Assumptions` sheet): Bull ₹2,403 · Base ₹2,152 · Bear ₹1,826 per share.

**Key insight:** the market price implies a terminal growth rate of ~9.4% (close to WACC), and a market EV/EBITDA of ~31x versus ~13x in the DCF. On conservative, defensible assumptions the stock trades well above intrinsic value; the market is pricing in much stronger growth than the explicit forecast supports.

---

## Screenshots

### Inputs & WACC build
![DCF inputs and WACC](docs/screenshots/dcf_inputs.png)

### FCFF, terminal value, EV and value per share
![DCF valuation](docs/screenshots/dcf.png)

### Sensitivity analysis (WACC vs terminal growth)
![Sensitivity analysis](docs/screenshots/sensitivity.png)

---

## Methodology

1. Forecast operating performance FY27E–FY31E (revenue = volume × price/mix; opex % of revenue; capex % of revenue; working-capital days).
2. **FCFF** = EBIT × (1 – t) + D&A – CapEx – ΔNWC
3. **Cost of equity** (CAPM) = Rf + β × ERP
4. **After-tax cost of debt** = Kd × (1 – t)
5. **WACC** using market-value weights
6. **Terminal value** (perpetual growth) = FCFF × (1 + g) / (WACC – g)
7. Discount FCFF and terminal value at WACC to get **Enterprise Value**
8. **Equity Value** = EV + cash & treasury investments – borrowings (incl. leases) – other claims
9. **Value per share** = Equity Value / diluted shares, compared with the market price
10. **Sensitivity analysis:** WACC vs terminal growth (value per share, upside/downside, EV)
11. **Reverse DCF:** the terminal growth rate implied by the current market price

### Key assumptions

| Input | Value | Basis |
|---|---|---|
| Risk-free rate | 7.30% | India 10-year G-Sec yield, 4 Dec 2026 |
| Beta | 0.70 | Recent observed range ~0.65–0.70 (3-year ~0.50) |
| Equity risk premium | 6.0% | Analyst assumption |
| Pre-tax cost of debt | 8.5% | Implied from company interest cost |
| Tax rate | 26% | Quarterly run-rate |
| Terminal growth | 6.0% | Analyst assumption; below WACC and the risk-free rate |
| Valuation date | 31-Mar-2026 | FY26A balance sheet |

---

## Repository structure

```
├── README.md
├── models/
│   ├── Britannia_3_Statement_Model_v2.xlsx                 (Project 1)
│   └── Britannia_Project2_DCF_Linked_to_3Statement.xlsx    (Project 2)
└── docs/screenshots/
    ├── dcf_inputs.png
    ├── dcf.png
    └── sensitivity.png
```

## Workbook structure (Project 2 file)

| Sheet | Purpose |
|---|---|
| `Cover`, `Summary` | Overview and one-page outputs with charts |
| `Assumptions` | All forecast drivers + Base/Bull/Bear selector |
| `Hist_Data` | Cleaned historical financials (FY22A–FY26A) |
| `Schedules` | Fixed assets, working capital, debt, liquid pool, reserves |
| `Income_Statement`, `Balance_Sheet`, `Cash_Flow` | Linked three statements |
| `Ratios`, `Checks` | Ratios and model-integrity tests |
| `DCF_Inputs` | Market data, CAPM, WACC, terminal growth |
| `DCF` | FCFF, terminal value, EV, equity value, per-share value, reverse DCF, checks |
| `DCF_Sensitivity` | WACC × terminal-growth grids (live formulas) |

**Colour code:** blue = input · black = formula · green = cross-sheet link · yellow fill = key assumption.

---

## How to use

1. Download `models/Britannia_Project2_DCF_Linked_to_3Statement.xlsx` and open it in Excel.
2. Update the current share price in `DCF_Inputs!C7`.
3. Change forecast drivers on the `Assumptions` sheet, or switch scenario in `Assumptions!C5` (1 Base · 2 Bull · 3 Bear).
4. Everything, including the DCF and sensitivity tables, recalculates automatically.

---

## Limitations

- Valuation is struck at 31-Mar-2026 while the market price is from Dec 2026, so the DCF value is conservative by roughly 8% (time value).
- The explicit forecast is 5 years; FY31E growth (~8%) steps down to 6% in the terminal period.
- Net working capital is held at ~nil in the forecast (operating assets and liabilities both at 62 days of revenue).
- Beta, ERP and terminal growth are judgement calls; use the sensitivity tab to see their impact. Terminal value is ~79% of Enterprise Value.
- Minority interest and associates are set to 0 because the condensed source data does not break them out.

---

## Data sources

- Historical financials: Screener.in consolidated Ind AS data, cross-checked to Britannia annual reports and exchange filings.
- Market data: public sources (share price, India 10-year G-Sec yield, observed betas) as of December 2026. Verify before reuse.

---

## Author

**YOUR NAME** · [LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE) · your.email@example.com

## Disclaimer

For educational purposes only. This is not investment advice or a recommendation to buy or sell any security.
