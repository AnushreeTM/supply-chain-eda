# Supply Chain Analysis – DataCo Dataset

Exploratory data analysis of around 180,000 supply chain order records (2015–2018) to understand delivery performance, sales, profit and customer patterns. The main focus is on finding out why more than half of all deliveries arrive late.

## Dataset

**Source:** [DataCo Smart Supply Chain for Big Data Analysis](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) (Kaggle)

- 180,519 rows and 53 columns
- Each row is one product within an order
- Covers customer, product, shipping, sales and profit details

The dataset is not included in this repo because of its size. Download it from the Kaggle link above.

## Questions Explored

1. How many orders are delivered late?
2. Does the shipping mode affect late delivery?
3. Does the region or market make a difference?
4. Which markets and product categories bring the most sales?
5. How many orders make a loss?
6. Are there any patterns in suspected fraud orders?

## Key Findings

- **55% of order items are delivered late.** Only around 18% arrive on time.
- **First Class shipping is late 95% of the time**, Second Class 77%, while Standard Class is late only 38%. The premium options promise delivery times that cannot be met.
- **The late rate is almost the same (around 55%) in every market**, so the problem is the delivery scheduling, not the location.
- **Europe and LATAM** are the biggest markets by sales, and **Fishing** is the top product category.
- **About 19% of order items make a loss.**
- **All suspected fraud orders were paid by bank transfer.**
- Data after September 2017 is incomplete, so it was excluded from trend conclusions.

## Visualisations

### Delivery Status
![Delivery status](images/delivery_status.png)

### Late Delivery by Shipping Mode
![Late delivery by shipping mode-2](images/late_by_shipping_mode.png)

### Sales by Market
![Sales by market](images/sales_by_market.png)

### Correlation Heatmap
![Correlation heatmap](images/correlation_heatmap.png)

## Steps Followed

1. Data collecting and understanding
2. Checking missing values
3. Data cleaning (removing empty, duplicate and constant columns)
4. Data transformation and feature creation (date conversion, delay column)
5. Descriptive statistics
6. Delivery, sales, profit, time, customer and fraud analysis
7. Correlation analysis
8. Conclusion

## Tools Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

## Project Structure

    supply-chain-eda/
    ├── README.md
    ├── requirements.txt
    ├── images/
    └── notebook/
        └── 01_EDA.ipynb

## How to Run

1. Download the dataset from the Kaggle link above
2. Open `notebook/01_EDA.ipynb` in Google Colab (use the "Open in Colab" button)
3. Upload `DataCoSupplyChainDataset.csv` using the Files panel
4. Click **Runtime → Run all**

## Next Steps

- Build a machine learning model to predict late deliveries
- Create an interactive dashboard in Power BI or Tableau
