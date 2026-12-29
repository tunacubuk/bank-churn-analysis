# Bank Customer Churn Analysis

Exploratory analysis of 10,000 bank customers with Python, pandas and matplotlib.

## Question
Which customers are leaving the bank, and which groups should the bank focus on?

## Key findings
Overall churn rate: **20.4%**

| Group | Churn rate |
| --- | --- |
| Age 50-59 / age 30-39 | 56% / 11% |
| Germany / France / Spain | 32% / 16% / 17% |
| Inactive / active members | 27% / 14% |
| 1 product / 2 products | 28% / 8% |
| Female / male | 25% / 17% |

## Recommendations
1. Design a retention programme for customers aged 40-59.
2. Re-engage inactive members and test the effect with a control group.
3. Survey customers in Germany to understand the higher churn.

## Limitations
The results show relationships, not causes. Each factor was examined on its own.

## How to run
1. Download `Churn_Modelling.csv` from [Kaggle](https://www.kaggle.com/datasets/shrutimechlearn/churn-modelling) into this folder.
2. `pip install pandas matplotlib notebook`
3. Open `churn_analysis.ipynb` and run all cells.
