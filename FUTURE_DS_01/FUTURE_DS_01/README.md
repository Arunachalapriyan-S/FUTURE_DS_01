# Business Sales Performance Analytics

**Future Interns | Data Science & Analytics | Task 1**

An end-to-end analysis of four years of retail sales (Superstore dataset) to answer one question: **where is the business making money, and where is it quietly losing it?**

![Dashboard](images/00_dashboard.png)

## Headline numbers

| Metric | Value |
|---|---|
| Total sales | $2.30M |
| Total profit | $286K |
| Profit margin | 12.5% |
| Orders / customers | 5,009 / 793 |
| Period | Jan 2014 to Dec 2017 |

## Key insights

1. **Discounting is the biggest profit leak.** Order lines with no discount earn a 29.5% margin. Anything discounted above 20% loses money, and discounts over 60% lose $1.23 per $1 of sales. The 13.9% of lines discounted above 20% lose **$135K** in total.
2. **Growth is real but margins are flat.** Sales grew 29.5% in 2016 and 20.4% in 2017 (to $733K), but margin has sat at about 13% since 2015. Growth is coming from volume, not efficiency.
3. **Revenue is highly seasonal.** September to December brings 51.6% of annual sales (November and December alone: 29.5%). January and February are just 6.7%.
4. **Furniture sells but does not profit.** $742K in sales at a 2.5% margin. Tables (-$17.7K), Bookcases (-$3.5K) and Supplies (-$1.2K) lose money. Technology (17.4%) and Office Supplies (17.0%) carry the business.
5. **The Central region and four states drag results down.** Central earns a 7.9% margin versus 14.9% in the West. Texas, Ohio, Pennsylvania and Illinois sell $445K but lose $70.9K combined. California and New York are the profit engines ($76K and $74K).
6. **Revenue and profit are not the same thing.** The Canon imageCLASS 2200 copier makes $25.2K profit from 20 units, while the Cubify CubeX 3D Printer (double head) loses $8.9K on $11.1K of sales.
7. **Customers are moderately concentrated.** The top 20% of customers generate 48% of sales.

## Recommendations

| # | Action | Why |
|---|---|---|
| 1 | Cap discounts at 20% and require approval above it | Discounts above 20% lose $135K |
| 2 | Reprice or review Tables, Bookcases and Supplies | Combined loss of $22K, Furniture margin is only 2.5% |
| 3 | Investigate Central region and TX, OH, PA, IL | Lowest margin, $70.9K lost in four states |
| 4 | Push Copiers, Phones, Accessories and Paper | Margins of 14% to 44% |
| 5 | Stock and market for Sep to Dec; run offers in Jan to Feb | 51.6% of revenue lands in four months |
| 6 | Audit big-ticket loss-makers (Cubify, Cisco TelePresence, Lexmark MX611) | Revenue is rising while profit is falling |
| 7 | Protect top customers with account management or loyalty perks | Top 20% = 48% of sales |

## More charts

| | |
|---|---|
| ![Yearly](images/01_yearly_trend.png) | ![Seasonality](images/03_seasonality.png) |
| ![Sub-category](images/04_subcategory_sales_profit.png) | ![Discount](images/10_discount_impact.png) |
| ![Region](images/07_region.png) | ![States](images/09_state_profit.png) |

## Method

1. **Cleaning:** checked for nulls, duplicates and invalid values (none found); parsed dates; trimmed text; added Year, Month, Ship Days and Margin fields.
2. **Analysis:** KPIs, yearly and monthly trends, seasonality, category and sub-category profitability, top and bottom products, region and state performance, discount impact, segments and customer concentration.
3. **Reporting:** charts saved in `images/`, business recommendations in the notebook.

## Limitations

- The data covers a single retailer, so the discount finding is a strong association, not proof that cutting discounts alone would hold sales volume.
- There is no cost breakdown, so the causes of losses (discounting, shipping, product cost) are inferred from discount levels.

## Repository structure

```
FUTURE_DS_01/
├── Sales_Performance_Analysis.ipynb   # full analysis (run top to bottom)
├── data/Sample - Superstore.csv       # dataset
├── images/                            # exported charts
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Sales_Performance_Analysis.ipynb
```

## Tools

Python (pandas, NumPy, Matplotlib), Jupyter Notebook.

## Dataset

[Superstore Sales Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) on Kaggle.
