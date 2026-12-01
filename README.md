# Customer Churn Analysis (Telecom)

**SaiKet Systems Data Analysis Internship**
**Intern:** Rodiat Jimoh

## Overview
An analysis of a telecom company's customer data to understand who churns, why, and how customers can be grouped. The work is split into four notebooks, one per task.

## Dataset
Telco Customer Churn data: 7,043 customers and 21 columns (demographics, services, contract, billing, and whether the customer left).
Source: [add the link to where you downloaded it]

## Notebooks

| # | Notebook | What it does |
|---|---|---|
| 1 | `01_Data_Cleaning.ipynb` | Checks for duplicates and missing values, fixes `TotalCharges` (text to number), saves a clean file and a one-hot encoded file |
| 2 | `02_Exploratory_Analysis.ipynb` | Overall churn rate, customer demographics, tenure distribution, churn by contract type and payment method |
| 3 | `03_Customer_Segmentation.ipynb` | Segments customers by tenure, total charges, and contract type with K-Means (K = 3), then profiles each segment |
| 4 | `06_Visualisation.ipynb` | Box plot, violin plot, pair plot, correlation heatmap, and churn by internet service |

Run them in order, because the notebooks after the first read `churn_clean.csv`, which Task 1 creates.

## Tools Used
Python, pandas, numpy, scikit-learn (OneHotEncoder, StandardScaler, KMeans), matplotlib, seaborn, Jupyter Notebook

## Key Findings
- **Overall churn:** 26.54% of customers (1,869 of 7,043) churned. The data is imbalanced, with about 73% staying.
- **Tenure:** customers who churned have a median tenure of 10 months, against 38 months for those who stayed. Most churn happens early.
- **Contract:** month-to-month customers churn at 42.71%, against 11.27% for one-year and 2.83% for two-year contracts.
- **Payment method:** electronic check customers churn at 45.29%, about three times the rate of credit card customers (15.24%).
- **Internet service:** fiber optic customers churn at 41.9%, against 19.0% for DSL and 7.4% for customers with no internet service.
- **Segments:** K-Means found three groups. The largest, new customers on flexible contracts (3,755 customers), churns at 41.52%, while mid-tenure committed customers churn at only 3.97% and loyal high-value customers at 14.08%.

## How to Run
1. Install the libraries: `pip install pandas numpy matplotlib seaborn scikit-learn`
2. Download the dataset (link above) and save it in the same folder as `telco_customer_churn.csv`.
3. Open the notebooks in Jupyter Notebook and run them in order, starting with Task 1.

## Limitations
- The analysis shows relationships between customer features and churn, not causes.
- The segments partly reflect how long customers have stayed, since total charges grow with tenure.

## Next Steps
Tasks 4 and 5 (churn prediction model and retention strategies) are planned and will be added to this repository later.
