# Superstore Sales Analysis

End-to-end exploratory analysis of a global superstore's sales data (2015–2018) using Python (pandas, matplotlib, seaborn). The goal is to understand sales trends, find the strongest products, regions and customer segments, and turn the findings into business recommendations.

## Dataset

- **Source:** Superstore Sales Dataset on Kaggle (author: Rohit Sahoo)
- **Size:** 9,800 rows, 18 original columns (21 after feature engineering)
- **Period:** 2015–2018
- **Key columns:** Order Date, Ship Date, Ship Mode, Segment, Region, State, City, Category, Sub-Category, Product Name, Sales

> Note: the dataset has no Profit or Quantity columns, so the analysis is based on sales revenue.

## Methods

1. **Data cleaning:** checked for duplicates (none found), converted dates to datetime, filled missing postal codes (Burlington, VT)
2. **Feature engineering:** Year, Month, Delivery Days (Ship Date − Order Date)
3. **Exploratory analysis:** time trends, products, geography, customer segments, delivery performance
4. **Visualization:** 11 charts built with matplotlib and seaborn

## Key Numbers

| Metric | Value |
|---|---|
| Total sales | $2,261,537 |
| Orders | 4,922 |
| Unique customers | 793 |
| Average order value | $459 |

## Key Findings

### 1. Sales grew strongly after a dip in 2016
| Year | Sales | Change vs previous year |
|---|---|---|
| 2015 | $479,856 | – |
| 2016 | $459,436 | -4.3% |
| 2017 | $600,193 | +30.6% |
| 2018 | $722,052 | +20.3% |

Sales in 2018 were about 50% higher than in 2015.

![Yearly sales](01_yearly_sales.png)

### 2. Strong seasonality
November ($350K), December ($321K) and September ($300K) are the top months, so sales peak in the fall and holiday season.

![Monthly trend](02_monthly_trend.png)

### 3. Three categories are almost evenly balanced
Technology leads with 36.6% of sales, followed by Furniture (32.2%) and Office Supplies (31.2%). At sub-category level, **Phones** ($327K) and **Chairs** ($323K) are the top sellers.

![Category sales](03_category_sales.png)
![Sub-category sales](04_subcategory_sales.png)
![Top products](05_top_products.png)

### 4. West and East regions drive 61% of sales
| Region | Sales |
|---|---|
| West | $710,220 |
| East | $669,519 |
| Central | $492,647 |
| South | $389,151 |

California ($446K) and New York ($306K) alone account for about one third of all sales. Texas is third ($169K).

![Region sales](06_region_sales.png)
![Top states](07_top_states.png)
![Top cities](08_top_cities.png)

### 5. Consumers are the largest segment
Consumer 50.8%, Corporate 30.4%, Home Office 18.8%.

![Segment sales](09_segment_sales.png)
![Top customers](10_top_customers.png)

### 6. Delivery speed by shipping mode
| Ship Mode | Avg delivery days |
|---|---|
| Same Day | 0.0 |
| First Class | 2.2 |
| Second Class | 3.2 |
| Standard Class | 5.0 |

![Delivery days](11_delivery_days.png)

## Business Recommendations

1. **Prepare for the Q4 peak:** plan inventory, staffing and marketing ahead of September–December, when sales are highest.
2. **Grow the South and Central regions:** they generate only 39% of sales. Targeted promotions or new distribution could close the gap with West and East.
3. **Reduce dependence on California and New York:** one third of revenue comes from two states, so expanding in other large states (e.g. Texas) lowers risk.
4. **Invest in Technology and Furniture:** Phones and Chairs are the top sub-categories, so keep them well stocked and consider bundles.
5. **Develop the Corporate and Home Office segments:** Consumers already dominate, so B2B offers and loyalty programs could unlock additional growth.

> These recommendations are based on sales revenue only, because the dataset has no profit data.

## Project Structure

```
sales-analysis/
├── 01_yearly_sales.png ... 11_delivery_days.png
├── sales_analysis.ipynb
├── train.csv
├── requirements.txt
└── README.md
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook sales_analysis.ipynb
```

Or open the notebook in Google Colab.

## Tools

Python, pandas, NumPy, matplotlib, seaborn, Google Colab, Git/GitHub
