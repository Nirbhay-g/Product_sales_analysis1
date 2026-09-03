# Amazon Electronics — Product Sales Analysis

An exploratory data analysis of 10,000 Amazon electronics product ratings, uncovering sales trends by brand, category, and time — paired with an interactive Power BI dashboard.

## Dataset

- **10,000 rows**, 5 core fields: `user_id`, `item_id`, `brand`, `category`, `rating`, `timestamp`
- Cleaned and type-corrected (IDs cast to string, ratings to float, duplicates and nulls handled) in `electronics_cleaned.csv`

## Key findings

- **Best-selling brand overall:** Bose, closely followed by Logitech
- **Top-selling category:** Headphones, followed by Computers & Accessories and Camera & Photo; Security & Surveillance sold the least
- **Best year for sales:** 2015; **best month:** January
- **Year-over-year brand leaders:** Mpow led in 2015; Bose, Logitech, and TaoTronics/Mpow rotated the top 3 spots from 2016–2018
- Average product rating across the dataset: **4.2 / 5**

## Analysis performed

- Data cleaning: type correction, duplicate removal, null handling
- Univariate & time-series analysis: rating distribution, sales by year/month
- Brand and category breakdowns: top/bottom performers by volume, percentage share (pie charts)
- Interactive **Power BI dashboard** (`DASHBOARDS.pbix`) for exploring sales by brand, category, and time period

## Tech Stack

- **Analysis:** Python (Pandas, Seaborn, Matplotlib) in Jupyter notebooks
- **Dashboarding:** Power BI

## Running it

```bash
git clone https://github.com/Nirbhay-Ghagre/Product_sales_analysis1.git
cd Product_sales_analysis1
jupyter notebook Product_Sales_Analysis.ipynb
```

Open `DASHBOARDS.pbix` in Power BI Desktop to explore the interactive dashboard.
