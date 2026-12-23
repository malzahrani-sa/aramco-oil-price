# What Oil Price Does Aramco Need? Financial analysis dashboard

An interactive **business intelligence dashboard** and **financial model**, in English and Arabic. It estimates the breakeven oil price at which Saudi Aramco's free cash flow covers its base dividend, using published results from 2023 to September 2026.

**The estimate: about $71 a barrel** at 2025 volumes. More cautious assumptions give $74 to $79. It is a model estimate from published results, not a company figure.

![Interactive dashboard showing Saudi Aramco's breakeven oil price of $71, free cash flow, dividends and dividend cover](images/dashboard-en.png)

**[Open the live dashboard](https://malzahrani-sa.github.io/aramco-oil-price/)**

By **Mohammed Alzahrani**, Data & Business Analytics | Information Science · [LinkedIn](https://www.linkedin.com/in/mohammed-fahad-alzahrani)

## Findings

- Free cash flow was below dividends paid in 10 of the 15 quarters since 2023.
- In January–September 2026 the average realized price was $91.7 a barrel, yet cash covered 90% of dividends. Working capital absorbed about $28.3bn.
- Liquids production moves the breakeven price most: a 10% fall raises it from $71 to $83.

## Skills shown

| Area | In this project |
| --- | --- |
| Financial analysis | Free cash flow, dividend cover, working capital and segment earnings over 15 quarters |
| Financial modeling | A breakeven price model with royalty bands and tax, tested against reported results |
| Scenario and sensitivity analysis | Five adjustable assumptions, saved scenarios and a price and volume matrix |
| Business intelligence | Headline figures, period comparison and drill-down in one page |
| Data visualization | Linked interactive charts for phone and desktop, in two languages |
| Data collection | One dataset built from Aramco's quarterly and annual reports |

## What you can do in it

- Compare any two periods from 2023 to September 2026, by year or by three months.
- Change the oil price, production, downstream profit, capital spending and dividend, and save scenarios.
- See what moved earnings between two periods, and test how closely price and profit move together.

## Open it

**[Open the live dashboard](https://malzahrani-sa.github.io/aramco-oil-price/)** in English, or [in Arabic](https://malzahrani-sa.github.io/aramco-oil-price/#ar).

You can also download `index.html` and open it in a browser. It is one file and needs no installation. An internet connection loads the intended fonts.

## Method

1. The base is Aramco's reported 2025 results.
2. A change in oil price or volume changes revenue, less royalties at the published bands: 15% up to $70, 45% from $70 to $100, and 80% above $100.
3. Tax is 50% on production and 20% downstream.
4. The change in income passes fully into cash flow. Working capital is held at its 2025 level.

**Test outside 2025:** modelled income was within 6% of reported income in three of four periods, and 12% too low in April–June 2026.

**Main limits:** the model does not predict working capital, and it charges royalties on all liquids at the selling price, which overstates them at high prices. A shortfall does not mean a dividend cut.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The dashboard |
| `data/quarterly.csv` | 15 quarters of reported figures, Q1 2023 to Q3 2026 |
| `report/short-report.pdf` | A two-page summary |
| `images/` | Previews in English and Arabic |

### Columns in `quarterly.csv`

Money is in billions of US dollars. An empty cell means the figure is not included for that quarter.

| Column | Meaning |
| --- | --- |
| `q` | Quarter |
| `price` | Average realized price, $ a barrel |
| `ni`, `adj` | Net income, adjusted net income |
| `ocf`, `capex`, `fcf` | Operating cash flow, capital spending, free cash flow |
| `base`, `perf` | Base and performance-linked dividends paid |
| `liq`, `hyd` | Liquids and total hydrocarbon production, million barrels (of oil equivalent) a day |
| `up`, `down` | Upstream and downstream EBIT |
| `roy` | Royalties and other taxes |
| `gear` | Gearing, % |

## Sources and tools

Figures come from Aramco's published interim reports, annual reports and financial statements. Every report is linked at the end of the dashboard. AI tools helped to build and check the project.

## بالعربية

لوحة بيانات تفاعلية ونموذج مالي لتحليل سعر النفط الذي يغطي عنده التدفق النقدي الحر لأرامكو السعودية توزيعاتها الأساسية. التقدير نحو 71 دولارًا للبرميل، ومع افتراضات أكثر تحفظًا يتراوح بين 74 و79 دولارًا. يجمع المشروع بين تحليل البيانات والتحليل المالي وذكاء الأعمال وتحليل السيناريوهات.

**[افتح اللوحة بالعربية](https://malzahrani-sa.github.io/aramco-oil-price/#ar)**

![لوحة بيانات تفاعلية لسعر التعادل والتدفق النقدي والتوزيعات في أرامكو](images/dashboard-ar.png)

## Rights

© 2026 Mohammed Alzahrani. All rights reserved. See [LICENSE](LICENSE). The financial data was published by Saudi Aramco and belongs to its owners.

Independent project, not affiliated with Aramco. Not investment advice.
