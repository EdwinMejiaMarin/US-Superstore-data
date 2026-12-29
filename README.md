# US Superstore Sales & Profitability Analysis

**English** | [Español](README.es.md)

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-EDA-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

![Profit margin and total profit by discount range](images/discount_vs_margin.png)

Exploratory data analysis of **9,994 order lines** from a US retail superstore (2014–2017): **$2.30M in sales**, **$286.4K profit** and a **12.47% margin**. The analysis shows where profit is made — and how aggressive discounting in Furniture and the Central region destroys it.

---

## Business problem & KPIs

Sales grew every year, but management suspected that growth was being bought with discounts. The analysis tracks:

| KPI | Why it matters |
|---|---|
| Sales, profit and profit margin | Is revenue growth translating into profit? |
| Profit margin by category / sub-category | Where is value created vs destroyed? |
| Discount band vs margin | Which discount levels cross into loss-making? |
| Margin by region, state and segment | Where should pricing and sales effort be targeted? |

Dataset: **9,994 rows × 21 columns**, each row is an order line; 5,009 orders and 793 customers between 2014-01-03 and 2017-12-30.

---

## Results at a glance

| Metric | Value |
|---|---:|
| Total sales | **$2,297,200.86** |
| Total profit | **$286,397.02** |
| Overall profit margin | **12.47%** |
| Orders / customers | 5,009 / 793 |
| Average discount | **15.62%** |
| Sales growth 2014 → 2017 | +51.4% ($484K → $733K) |
| Profit growth 2014 → 2017 | **+88.6%** ($49.5K → $93.4K) |
| Q4 share of annual sales | 38.22% |
| Loss-making states | **10 of 49** |
| Lines with >20% discount | **13.9% of lines**, **15.8% of sales**, **-$135.4K profit** |

**The headline:** order lines with **more than 20% discount lost $135.4K**, offsetting **47.3%** of the company's total profit. Lines with no discount earned a **29.5% margin**; lines above 40% lost **-77.4%**.

---

## Key findings

### 1. Furniture grows sales but barely earns profit

| Category | Sales | Profit | Margin |
|---|---:|---:|---:|
| Technology | $836,154.03 | $145,454.95 | **17.40%** |
| Office Supplies | $719,047.03 | $122,490.80 | **17.04%** |
| Furniture | $741,999.80 | $18,451.27 | **2.49%** |

![Sales, profit and margin by category](images/category_margins.png)

At sub-category level, **Tables** (sales $206,965.53, avg discount 26%) lost **-$17,725.48**, **Bookcases** -$3,472.56 and **Supplies** -$1,189.10.

![Average discount vs profit margin by sub-category](images/subcategory_discount_margin.png)

### 2. Discounts above 20% are value-destructive

| Discount band | Order lines | Sales | Profit | Margin |
|---|---:|---:|---:|---:|
| 0% | 4,798 | $1,087,908.47 | $320,987.60 | **29.51%** |
| 1–20% | 3,803 | $846,522.24 | $100,785.47 | 11.91% |
| **21–40%** | 460 | $234,137.90 | **-$35,817.47** | **-15.30%** |
| **>40%** | 933 | $128,632.25 | **-$99,558.59** | **-77.40%** |

### 3. The Central region discounts most and earns least

| Region | Sales | Profit | Avg discount | Margin |
|---|---:|---:|---:|---:|
| West | $725,457.82 | $108,418.45 | 11% | **14.94%** |
| East | $678,781.24 | $91,522.78 | 15% | 13.48% |
| South | $391,721.90 | $46,749.43 | 15% | 11.93% |
| **Central** | $501,239.89 | $39,706.36 | **24%** | **7.92%** |

**Loss-making states (10 of 49):** Texas -$25,729, Ohio -$16,971, Pennsylvania -$15,560, Illinois -$12,608, North Carolina -$7,491, Colorado -$6,528, Tennessee -$5,342, Arizona -$3,428, Florida -$3,399 and Oregon -$1,190. California ($76.4K) and New York ($74.0K) are the largest profit contributors.

### 4. Segment and shipping observations

- **Home Office** has the highest margin (14.03% on $429.7K sales), then **Corporate** (13.03% on $706.1K) and **Consumer** (11.55% on $1.16M).
- **Q4 generates 38.22%** of annual sales, so inventory and staffing should peak in the fourth quarter.
- Average order-to-ship days: Same Day 0.04, First Class 2.18, Second Class 3.24, Standard Class 5.01 (max 7 days).

---

## Recommendations

1. **Put a hard approval gate on discounts above 20%.** That band represents only ~14% of order lines but wipes out nearly half of total profit. Test 15% and 20% caps with sales/retention KPIs.
2. **Reprice or review Tables and Bookcases** (and the Central region's 24% average discount). Either raise prices, reduce promotional depth or stop chasing loss-making volume.
3. **Run a state-level P&L review** for Texas, Ohio, Pennsylvania and Illinois: check discounting, shipping costs and product mix before continuing to sell there at current terms.
4. **Shift mix toward Technology and Office Supplies** and toward Corporate/Home Office accounts, where margins are 13–17%.
5. **Plan Q4 capacity early** and track margin by discount band monthly, not just sales.

---

## Limitations & next steps

- The dataset has **order-line sales, quantity, discount and profit**, but no COGS breakdown, returns, marketing spend or fulfillment cost; profitability is as recorded in the file.
- Discounts are **observational**, not causal: high discounts may be given to win large or strategic orders. A discount-elasticity test is needed before changing pricing.
- Only 4 years of data and 793 customers; Customer segment margins are descriptive and may shift with mix.
- **Next steps:** discount elasticity/optimisation, customer LTV and cohort retention, state P&L including shipping, and a simple Q4 demand forecast.

---

## Repository structure

```text
US-Superstore-data/
├── Superstore.ipynb          # EDA and profitability analysis
├── US_Superstore_data.xls    # 9,994 rows × 21 columns
├── requirements.txt
├── images/
│   ├── discount_vs_margin.png
│   ├── category_margins.png
│   └── subcategory_discount_margin.png
└── README.md
```

## How to run

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Open `Superstore.ipynb` from the project root and run the cells in order. The notebook reads `US_Superstore_data.xls` from the root folder (it is already included; `.xls` requires `xlrd`).

## Stack

Python · pandas · NumPy · matplotlib · seaborn · xlrd · Jupyter Notebook

## Author

**Edwin Mejía** — [@EdwinMejiaMarin](https://github.com/EdwinMejiaMarin) · [LinkedIn](https://www.linkedin.com/in/edwin-andres-mejia-marin-6a3646368/)
