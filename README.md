# What Drives the Price of a Car?

## Overview

This project analyzes a dataset of 426K used car listings from Kaggle to identify the key factors that influence used car prices. The analysis follows the **CRISP-DM** (Cross-Industry Standard Process for Data Mining) framework and provides actionable recommendations for a used car dealership client.

## Summary of Findings

### Key Price Drivers
- **Vehicle Age**: Newer vehicles command significantly higher prices. Each additional year of age reduces the price substantially.
- **Odometer Reading**: Lower mileage vehicles are valued higher. Mileage is one of the strongest predictors of price.
- **Manufacturer & Type**: Luxury and truck/pickup manufacturers (e.g., Ferrari, Tesla, Porsche) drive prices up, while economy brands are associated with lower prices. Trucks and pickups tend to hold value better than sedans.
- **Fuel Type**: Diesel and electric vehicles carry a price premium over standard gasoline vehicles.
- **Condition**: Vehicles in excellent or like-new condition command higher prices compared to fair or salvage condition.
- **Drive Type**: 4WD vehicles are priced higher than FWD vehicles.
- **Transmission**: Automatic transmissions are more desirable in the used market.
- **Cylinders**: Vehicles with more cylinders (8-cylinder, 10-cylinder) tend to be priced higher.

### Recommendations for the Dealership
1. **Stock newer, low-mileage vehicles** — these are the top two price drivers
2. **Prioritize trucks, pickups, and SUVs** — these vehicle types hold value better
3. **Consider diesel and 4WD inventory** — both carry meaningful price premiums
4. **Invest in vehicle condition** — reconditioning vehicles before sale can increase margins
5. **Target luxury brands strategically** — higher price points but potentially slower turnover

### Modeling Approach
Multiple regression models were evaluated:
- Linear Regression (baseline)
- Ridge Regression (L2 regularization, with GridSearchCV)
- Lasso Regression (L1 regularization, with GridSearchCV)

Models were evaluated using Mean Squared Error (MSE), Root Mean Squared Error (RMSE), and R-squared (R²) metrics with cross-validation.

## Repository Structure
```
practical-application-II/
├── README.md                # This file
├── prompt_II.ipynb          # Main analysis notebook
├── data/
│   └── vehicles.csv         # Used car listings dataset
└── images/
    ├── kurt.jpeg            # Header image
    └── crisp.png            # CRISP-DM framework diagram
```

## How to Run
1. Clone this repository
2. Ensure Python 3.x is installed with the following libraries: pandas, numpy, matplotlib, seaborn, scikit-learn
3. Open `prompt_II.ipynb` in Jupyter Notebook or JupyterLab
4. Run all cells sequentially

## Data Source
The dataset is sourced from [Kaggle](https://www.kaggle.com/) and contains information on 426,880 used car listings across the United States.

**Note:** The `vehicles.csv` data file (~50MB) is not included in this repository due to size constraints. Place the file in the `data/` directory before running the notebook.
