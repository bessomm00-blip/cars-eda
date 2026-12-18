# Cars Dataset | EDA & Data Visualization

Exploratory data analysis of a used-cars dataset using Python (pandas, matplotlib, seaborn).
The notebook goes from loading the data to nine charts, each with a short business insight.

## Project files

| File | Description |
|---|---|
| `cars_eda.ipynb` | The analysis notebook (code, charts, and insights) |
| `cars_dataset_100_rows.csv` | The dataset (100 cars, 11 columns) |
| `README.md` | This file |

## Dataset

| Column | Meaning |
|---|---|
| `Car_ID` | Unique car identifier |
| `Brand`, `Model` | Car make and model |
| `Year` | Model year (2016–2025) |
| `Mileage_km` | Distance driven in km |
| `Engine_CC` | Engine size in cubic centimeters |
| `Fuel_Type` | Fuel type (all cars are Petrol, so it is not used in charts) |
| `Transmission` | Automatic, CVT, or DSG |
| `Horsepower` | Engine power |
| `Condition` | Excellent, Good, or Fair |
| `Price_USD` | Price in US dollars |

The data has no missing values and no duplicate rows.

## Charts and insights

| # | Chart | Question | Key insight |
|---|---|---|---|
| 1 | Histogram | Which model years are most common? | Spread across 2016–2025; 2024 has the most cars (15) |
| 2 | Density plot | How are prices distributed? | Right-skewed; mean ($14,995) is above median ($13,550) |
| 3 | Bar plot | Which brands appear most? | Honda and Toyota lead with 14 cars each |
| 4 | Countplot | Which transmission is most common? | Automatic: 52 of 100 cars |
| 5 | Box plot | Are there unusual prices? Does condition matter? | 3 high-price outliers; median price rises with condition |
| 6 | Scatter plot | Is mileage related to price? | Weak negative relationship (about -0.17) |
| 7 | Correlation matrix | Which numeric columns move together? | Engine_CC and Horsepower are strongly related (0.66) |
| 8 | Heatmap | Same, with color | Price has only weak links to other columns |
| 9 | Pairplot | Several variables together | No strong pattern apart from a mild price increase with newer year |

## Main takeaways

- Honda and Toyota are the most common brands, and Automatic is the most common transmission.
- Prices are right-skewed, with a few expensive outliers up to $35,000.
- Price depends only weakly on year and mileage; cars in better condition have higher median prices.
- With only 100 rows, these are patterns in this sample, not proof about the whole market.

## How to run

```bash
pip install pandas matplotlib seaborn notebook
jupyter notebook cars_eda.ipynb
```

Keep the CSV in the same folder as the notebook. You can also open the notebook in Google Colab and upload the CSV.
