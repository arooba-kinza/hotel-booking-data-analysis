# Hotel Booking EDA

## Project Summary

Exploratory Data Analysis of hotel booking records to investigate booking behavior, data quality, cancellation patterns, and relationships between variables. This project involves data inspection, cleaning, statistical analysis, correlation investigation, outlier analysis, and automated HTML profiling using Python.

## Dataset

The **Hotel Booking Demand Dataset** contains reservation records from City Hotels and Resort Hotels, including booking lead time, guest information, arrival dates, length of stay, booking channels, customer characteristics, and cancellation status.

- Original dataset: **119,390 rows × 32 columns**
- Cleaned dataset: **87,396 rows × 32 columns**
- Source: [Hotel Booking Demand — Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)

## Methods Applied

- **Data Inspection:** Examined dataset shape, columns, data types, and initial observations.
- **Data Quality Assessment:** Investigated missing values, duplicate records, and data quality issues.
- **Data Cleaning:** Identified and removed exact duplicate records.
- **Automated EDA:** Generated HTML profiling reports for the original and cleaned datasets.
- **Correlation Analysis:** Used Spearman rank correlation to investigate relationships between numerical variables.
- **Manual Statistical Verification:** Calculated Spearman correlation manually, accounting for tied ranks, and verified the result against Pandas.
- **Outlier Analysis:** Investigated unusual observations and variable distributions.
- **Data Imbalance Analysis:** Examined the distribution of categorical and numerical variables.

## Key Findings

- **Duplicate Records:** Identified 31,994 duplicate records (approximately 26.8% of the original dataset). Removing them resulted in 87,396 records.
- **Missing Values:** The `company` column contained approximately 94.3% missing values, while `agent` contained approximately 13.7% missing values.
- **Lead Time & Cancellation:** Observed a positive Spearman correlation of approximately **0.226** between `lead_time` and `is_canceled`, suggesting that bookings made further in advance tend to have a higher cancellation tendency.
- **Data Imbalance:** Approximately 99% of bookings contained zero babies, making bookings involving babies a highly underrepresented group.
- **Correlation Patterns:** Investigated relationships between numerical variables and explored booking-related characteristics through correlation analysis.
- **Distribution Analysis:** Identified highly skewed variables and distributions containing a high proportion of zero values, highlighting the importance of examining data distributions before modeling.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- ydata-profiling
- Google Colab

## Repository Structure

```text
hotel-booking-eda/
│
├── hotel_bookings.ipynb
├── README.md
├── hotel_bookings.csv
│
└── reports/
    ├── hotel_bookings_raw.html
    ├── hotel_bookings_cleaned.html
    └── hotel_bookings_minimal.html
```

## HTML Profiling Reports

- [Raw Dataset Report](reports/hotel_bookings_raw.html)
- [Cleaned Dataset Report](reports/hotel_bookings_cleaned.html)
- [Minimal Profiling Report](reports/hotel_bookings_minimal.html)

## How to Run

1. Clone this repository.
2. Open `hotel_bookings.ipynb` in Jupyter Notebook or Google Colab.
3. Ensure the dataset CSV is available in the notebook's working directory.
4. Run the notebook cells sequentially to reproduce the analysis.

## Future Improvements

- Investigate cancellation behavior across hotel types, customer segments, and booking channels.
- Explore booking lead time and cancellation patterns in greater depth.
- Develop context-aware strategies for handling missing values.
- Further investigate outliers and highly skewed variables.
- Build a booking cancellation prediction model.
- Evaluate model performance using appropriate metrics and validation techniques.
- Address class imbalance where necessary and investigate performance across different customer groups.
- Prevent data leakage by carefully selecting features available at prediction time.

---

*This project demonstrates practical experience in data inspection, cleaning, exploratory analysis, statistical investigation, and automated data profiling using Python.*
