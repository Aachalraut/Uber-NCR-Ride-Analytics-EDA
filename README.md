# Uber-NCR-Ride-Analytics-EDA
Exploratory Data Analysis (EDA) on 150,000 Uber NCR ride bookings using MySQL, Python, and Power BI.
# Uber NCR Ride Analytics — Exploratory Data Analysis (EDA)

## Project Overview
An end-to-end data analysis project exploring **150,000 ride bookings** across the Delhi NCR region (Jan–Dec 2024) using **MySQL**, **Python (Pandas, NumPy, Matplotlib, Seaborn)**, and **Power BI**.

## Project Workflow
1. **Data Gathering:** Imported Kaggle dataset into MySQL (`uber_project`) and connected to Jupyter Notebook via `SQLAlchemy` and `PyMySQL`.
2. **Data Cleaning & Feature Engineering:** Verified 0 duplicates, converted datatypes, extracted `Hour`, `Day_of_Week`, and `Is_Weekend`, imputed missing values (Median/Mode), and handled outliers using the IQR method (`147,182` clean rows).
3. **Exploratory Data Analysis:** Analyzed peak demand hours, vehicle distribution, trip distances, turnaround durations (`Avg VTAT`, `Avg CTAT`), cancellation patterns, and weekday vs. weekend trends.
4. **Visualization:** Built an interactive **Power BI** dashboard from `Cleaned_Uber_NCR_Dataset.csv`.

## Key Findings
- **Completion Rate:** 62.7% completed rides (92,223) vs. 37.3% unfulfilled requests.
- **Peak Demand Hours:** 10:00 AM (~9,500 rides) and 6:00 PM (12,500+ rides).
- **Top Vehicle Tier:** Auto leads with 24.9% of bookings (36,706 rides), followed by Go Mini and Go Sedan.
- **Cancellations:** Driver cancellations (27,000) are 2.7x higher than customer cancellations (9,869).
- **Weekday Share:** Weekdays account for 71.4% of total ride volume.
