# Screen Time Analysis and Usage Prediction

**Portfolio project by Kevin Ihab Maher**

A data analysis and machine-learning project that studies daily Instagram and WhatsApp screen-time records over 27 days (26 August – 21 September 2022).

![Screen Time Analysis cover](images/01_cover.png)

## Preview

![Daily usage](images/02_daily_usage.png)

![Relationships](images/03_relationships.png)

![App comparison](images/04_app_comparison.png)

## What this project does

- Cleans and prepares the dataset (date conversion, app-name standardization, missing-value and duplicate checks).
- Compares Instagram and WhatsApp by total usage, notifications, and app openings.
- Analyzes daily usage patterns with interactive Plotly charts.
- Studies the relationships between usage, notifications, and app openings using correlation analysis.
- Builds and compares two regression models (Linear Regression and Random Forest) to predict app usage.
- Evaluates the models with MAE, RMSE, and R², and checks feature importance.

## Key findings

- WhatsApp accounts for **76.1%** of total recorded usage (2,671 of 3,512).
- Daily usage ranges from **28** to **297**, averaging about **130.07** per day.
- Usage correlates strongly with app openings (**r = 0.82**) and notifications (**r = 0.77**).
- Linear Regression performed best: **MAE = 30.03**, **RMSE = 35.77**, **R² = 0.697**.
- `Times opened` is the most important feature for predicting usage.

## Files

| File | Description |
|---|---|
| `Screen_Time_Analysis.ipynb` | Executed Jupyter notebook with the full analysis |
| `screen_time_app_details.csv` | Dataset (54 records) |
| `requirements.txt` | Python libraries needed to run the notebook |

## How to run

1. Install the libraries: `pip install -r requirements.txt`
2. Open `Screen_Time_Analysis.ipynb` in Jupyter or Google Colab.
3. Keep `screen_time_app_details.csv` in the same folder as the notebook.
4. Run all cells from top to bottom.

## Tools

Python, Pandas, NumPy, Plotly, Scikit-learn.

## Limitations

The dataset is small (54 records, 2 applications, 27 days), so the model results are indicative rather than final. The unit of the `Usage` column is not specified in the source data, so results are reported in the recorded usage units.
