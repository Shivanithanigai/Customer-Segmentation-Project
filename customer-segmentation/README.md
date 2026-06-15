# Customer Segmentation Dashboard

An interactive browser-based dashboard that segments customers based on behavior and demographics using RFM (Recency, Frequency, Monetary) analysis — similar to K-Means clustering.

## Features

- **Upload your own data** — supports CSV and Excel (.xlsx / .xls)
- **Auto-segmentation** — automatically assigns customers to segments using RFM scoring if no segment column exists
- **4 customer segments** — Champions, Loyal customers, At-risk, New customers
- **KPI cards** — total customers, avg order value, purchase frequency, lifetime value
- **Interactive segment cards** — click to view trait profiles
- **Charts**:
  - Revenue share donut chart
  - Order value vs frequency bubble chart
  - Avg total spent bar chart
  - Trait profile radar bars
  - Age distribution grouped chart
- **Summary table** — full breakdown by segment

## How to Run

Simply open `index.html` in any modern browser — no installation required.

Or host on GitHub Pages:
1. Push this repo to GitHub
2. Go to **Settings → Pages → Deploy from main branch**
3. Dashboard will be live at `https://YOUR_USERNAME.github.io/customer-segmentation`

## Data Format

Your CSV or Excel file should include these columns (names are flexible):

| Column | Accepted names | Required? |
|--------|---------------|-----------|
| Customer ID | `customer_id`, `id` | Optional |
| Age | `age` | Optional |
| Gender | `gender`, `sex` | Optional |
| Annual income | `annual_income`, `income`, `salary` | Optional |
| Purchase frequency | `purchase_frequency`, `freq`, `frequency` | Optional |
| Avg order value | `avg_order_value`, `aov`, `avg_purchase` | Optional* |
| Total spent | `total_spent`, `spent`, `ltv` | Optional* |
| Days since last purchase | `days_since_last_purchase`, `recency` | Optional |
| Segment (pre-labeled) | `segment`, `cluster`, `group` | Optional |

*At least one of avg_order_value or total_spent is recommended for meaningful segmentation.

### Example CSV

```csv
customer_id,age,gender,annual_income,purchase_frequency,avg_order_value,total_spent,days_since_last_purchase,segment
C0001,34,Male,85000,9.2,620,5580,8,Champions
C0002,28,Female,72000,8.5,580,4930,12,Champions
```

## Segmentation Logic (RFM)

If your data has no `segment` column, the dashboard auto-assigns segments using RFM scoring:

| Score | Segment |
|-------|---------|
| ≥ 0.70 | Champions |
| 0.50–0.69 | Loyal customers |
| 0.30–0.49 | At-risk |
| < 0.30 | New customers |

## Tech Stack

- **HTML / CSS / JavaScript** — no frameworks needed
- **[Chart.js](https://www.chartjs.org/)** — charts and visualizations
- **[SheetJS](https://sheetjs.com/)** — Excel file parsing

## Project Structure

```
customer-segmentation/
├── index.html              ← main dashboard
├── sample_customers.csv    ← sample dataset (90 customers, 4 segments)
└── README.md               ← this file
```

## License

MIT — free to use and modify.
