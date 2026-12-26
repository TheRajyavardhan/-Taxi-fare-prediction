# NYC Taxis Fare Prediction (EDA & ML)

## About the Data
This project uses Seaborn's built-in `taxis` dataset (`6,433` rows and `14` columns) containing NYC yellow and green taxi trip records from 2019. It includes trip timestamps (`pickup`, `dropoff`), `passengers`, `distance`, payment details (`fare`, `tip`, `tolls`, `total`, `payment`), taxi `color`, and location data (`pickup_zone`, `dropoff_zone`, `pickup_borough`, `dropoff_borough`).

## Goal of This Project
* **EDA:** Inspect data quality (missing values, duplicates, and anomalies like `0`-passenger or `0.00`-mile trips) and understand the distributions and patterns across trip features.
* **ML Setup:** Prepare the cleaned data to build a regression model that predicts taxi `fare` while avoiding target leakage (such as excluding `total`).