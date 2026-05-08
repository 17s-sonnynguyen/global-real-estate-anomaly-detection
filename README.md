# Global Real Estate Anomaly Detection

## Project Overview

This project applies anomaly detection techniques to a large-scale world real estate dataset containing more than 140,000 property listings across multiple countries.

Instead of building a traditional house price prediction model, the project focuses on identifying unusual real estate listings that differ significantly from normal market behavior.

The main objective is to detect:

* luxury market outliers
* suspicious property listings
* pricing inconsistencies
* potential investment opportunities
* abnormal property structures

The project follows a real-world data science workflow including:

* data cleaning
* exploratory data analysis
* feature engineering
* anomaly detection modeling
* business interpretation

---

## Dataset

The dataset contains international real estate listings with features such as:

* property price
* country and location
* total area
* living area
* number of rooms
* number of bathrooms
* construction year
* floor information

Dataset size after cleaning:

* 143,621 property listings

---

## Technologies Used

* Python
* JupyterLab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Project Structure

```text
1. Problem Statement
2. Dataset Understanding
3. Data Cleaning
4. Exploratory Data Analysis
5. Feature Engineering
6. Anomaly Detection Modeling
7. Interpreting the Anomalies
8. Business Applications
9. Conclusion
```

---

## Feature Engineering

Several engineered features were created to improve anomaly detection performance:

* price_per_m2
* room_density
* bathroom_room_ratio
* property_age
* relative_price_to_country
* log_price
* log_area

These features help the model better understand normal and abnormal market behavior.

---

## Machine Learning Model

The project uses the Isolation Forest algorithm for anomaly detection.

### Why Isolation Forest?

* efficient for large datasets
* widely used in industry
* effective for unsupervised anomaly detection
* robust to noisy real-world data

The model assigns:

* anomaly labels
* anomaly scores

to each property listing.

---

## Key Findings

The model successfully identified:

* ultra-luxury properties
* extreme price-per-square-meter listings
* suspicious pricing behavior
* possible undervalued properties

### Major anomaly markets included:

* UAE (Dubai)
* Turkey (Istanbul)
* Italy
* Spain

### Additional findings:

* approximately 2% of listings were classified as anomalies
* more than 67% of anomalies were luxury properties

---

## Business Applications

This project demonstrates how anomaly detection can be applied in real-world real estate systems for:

* fraud detection
* pricing validation
* automated quality control
* luxury market monitoring
* investment opportunity discovery

---

## Example Visualizations

The project includes:

* price distribution analysis
* area vs price scatterplots
* anomaly visualization
* country-level anomaly analysis
* correlation heatmaps

---

## Future Improvements

Possible future enhancements include:

* geographic clustering
* interactive dashboards
* deep learning anomaly detection
* geospatial analysis
* external economic data integration

---

## Author

Data Science Project — Real Estate Anomaly Detection