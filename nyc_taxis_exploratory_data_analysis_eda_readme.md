# NYC Taxis Exploratory Data Analysis (EDA)

A Jupyter notebook performing data inspection and univariate exploratory data analysis on Seaborn's built-in `taxis` dataset (`6,433` rows, `14` columns).

## What's Inside

* **Setup & Data Loading**
  * Suppresses warnings and configures Pandas display options (`display.max_columns = None`, `display.width = 1000`).
  * Lists available Seaborn datasets and loads `sns.load_dataset('taxis')`.
* **Data Understanding**
  * Checks dataset dimensions `(6433, 14)`, column names, sample rows (`head()`), schema/memory usage (`info()`), and summary statistics (`describe()`).
  * Audits data quality: `0` duplicate rows, with missing values in:
    * `payment`: 44
    * `pickup_zone`: 26
    * `dropoff_zone`: 45
    * `pickup_borough`: 26
    * `dropoff_borough`: 45
* **Univariate Analysis**
  * **Pickup & Dropoff:** Confirms all pickup timestamps are in `2019` (`6,432` in March, `1` in February—row `6203`, a green taxi cash trip in Queens), and plots hourly pickup histograms/KDEs.
  * **Passengers:** Computes percentage breakdowns (1 passenger is `72.72%`, 0 passengers is `1.49%`) and renders a count plot.
  * **Distance, Fare, Tip, Tolls, Total:** Prints/inspects series values and generates distribution/KDE plots (`fare` and `total` use `sns.kdeplot`, `tolls` uses `sns.histplot`, and `distance`/`tip` call `sns.displot` with `plt.xlim`).
  * **Color:** Counts taxi colors (`yellow`: 5,451; `green`: 982) and plots a count chart.

## Requirements

* Python 3.x
* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`
* Jupyter / IPython environment

## Usage

1. Open the notebook in JupyterLab, VS Code, or another compatible runner.
2. Run cells sequentially from top to bottom. *(Note: the dataset is fetched via Seaborn, so internet access may be required on first load if not already cached.)*
3. Note that the current notebook ends during the **Color** univariate section; remaining columns (`payment`, `pickup_zone`, `dropoff_zone`, `pickup_borough`, `dropoff_borough`) and bivariate/cleaning steps are not yet implemented.

## Key Observations

* **Temporal skew:** Virtually the entire sample comes from March 2019, with a single late-February record.
* **Occupancy & Distance anomalies:** Solo riders dominate at `72.72%`, while `0`-passenger trips (`1.49%`) and `0.00`-mile minimum distances warrant checking during future data cleaning steps.
* **Fleet mix:** Yellow cabs account for roughly `84.7%` (`5,451 / 6,433`) of the records.

## Next Steps (Planned)

* Complete univariate analysis for `payment`, `pickup_zone`, `dropoff_zone`, `pickup_borough`, and `dropoff_borough`.
* Handle missing values and investigate `0`-passenger / `0.00`-mile records.
* Perform bivariate and multivariate analysis (e.g., fare vs. distance, tips by payment type and borough).