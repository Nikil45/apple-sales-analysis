# Apple iPhone Sales Analysis — Flipkart India

## 📌 Objective
Analyze iPhone sales data from Flipkart India to uncover pricing trends,
customer preferences, and discount impact on sales performance.

## 📊 Dataset
- Source: Flipkart iPhone listings (India)
- File: `apple_products.csv`
- Features: Product Name, Sale Price, Original Price,
            Discount %, Star Rating, Number of Ratings, Number of Reviews

## 🔍 Key Findings
- **Apple iPhone 8 Plus (Gold, 64 GB)** was the most appreciated iPhone in India
- iPhones with **lower sale prices** receive significantly more ratings (higher sales volume)
- iPhones with **higher discounts** attract more buyers — discount is a strong purchase driver
- A **negative linear relationship** exists between sale price and number of ratings

## 📈 Visualizations
1. Bar chart — Number of Reviews for Top 10 Highest-Rated iPhones
2. Scatter plot — Sale Price vs. Number of Ratings (with OLS trendline)
3. Scatter plot — Discount Percentage vs. Number of Ratings (with OLS trendline)

## 🛠️ Tech Stack
- Python
- Pandas & NumPy — data manipulation
- Plotly Express — interactive visualizations

## ▶️ How to Run
```bash
pip install -r requirements.txt
python apple_sales_analysis.py
```

## 📌 Conclusions
- Price sensitivity is high among Indian iPhone buyers on Flipkart
- Discount-driven marketing is effective for boosting iPhone sales volume
