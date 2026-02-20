# Philadelphia Police Interaction Analytics Dashboard

## Overview

The **Philadelphia Police Interaction Dashboard** is an interactive civic analytics application built with Python and Dash. It enables exploratory analysis of police stop and interaction data in Philadelphia through geographic visualization, demographic breakdowns, and operational performance indicators.

The application transforms raw police interaction records into an intuitive, filterable analytics interface designed for:

- Public transparency research  
- Policy analysis  
- Civic data journalism  
- Bias and outcome pattern exploration  
- Open-data reproducibility  

This project demonstrates applied data engineering, geospatial visualization, and interactive analytics system design.

---

## Video Demo

https://github.com/user-attachments/assets/d1693920-6d2c-4e16-b9fd-4708c9c1185c

## Key Features

### 1. KPI Metrics (Operational Indicators)

The dashboard calculates real-time performance metrics based on selected filters:

- **Total Stops** – Count of filtered police interactions  
- **Arrest Rate (%)** – Percentage of stops resulting in arrest  
- **Contraband Rate (%)** – Percentage of stops where contraband was found  

All KPIs dynamically update as filters change.

---

### 2. Interactive Geospatial Map

Using Plotly Mapbox, the dashboard visualizes police interactions geographically across Philadelphia.

- Latitude/Longitude-based plotting  
- Sampling logic for performance optimization (up to 25,000 records)  
- Optional district boundary overlay via GeoJSON  
- Dark-themed cartographic styling  

This enables spatial pattern analysis and clustering detection.

---

### 3. Demographic Distribution Analysis

A dynamic race distribution bar chart provides insight into:

- Subject race frequency  
- Relative distribution patterns under selected filters  

This supports demographic trend analysis and exploratory equity research.

---

### 4. Temporal Analysis

The dashboard extracts and aggregates time-based features:

- Hour-of-day activity distribution  
- Identification of peak enforcement windows  
- Temporal pattern recognition  

This allows investigation of operational timing patterns.

---

### 5. District-Level Comparison

District comparison visualizations allow users to:

- Compare enforcement volume by district  
- Identify concentration differences  
- Observe spatial administrative disparities  

---

### 6. Advanced Filtering

Users can filter by:

- Interaction type  
- Police district  
- Date range  

All visualizations and KPIs update reactively through Dash callbacks.

---

### 7. Data Export

Filtered results can be exported directly as a CSV file using the integrated download function.

This supports:

- Independent analysis  
- Academic research  
- Journalistic workflows  

---

## Technical Architecture

### Stack

- Python  
- Pandas – Data cleaning and aggregation  
- Dash – Web application framework  
- Plotly Express – Interactive visualization  
- Dash Bootstrap Components – Responsive UI styling  
- GeoJSON – District boundary overlays  

---

### Data Processing Pipeline

1. Raw CSV data is loaded via Pandas.
2. Date and time columns are merged into a unified datetime field.
3. Coordinates are cleaned and validated.
4. Hour features are extracted for temporal aggregation.
5. Dropdown filter options are generated dynamically.
6. Dash callbacks handle reactive filtering and visualization updates.

All calculations occur server-side in memory for responsive performance.

---

## Performance Considerations

- Map rendering is capped at 25,000 sampled points to maintain responsiveness.
- Data is preprocessed once at startup.
- Aggregations are performed only on filtered subsets.

This architecture supports moderate-scale datasets efficiently in a cloud deployment environment (e.g., Render).

---

## Data Source

This project utilizes publicly available police interaction data for Philadelphia (Open Policing dataset format).

Due to GitHub file size limits, raw datasets are not stored in this repository.

To run locally:

1. Download the dataset.
2. Place it inside the Data folder

## Running Locally

Install dependencies:

```
pip install -r requirements.txt
```

## Run the application:

run:
```
python app.py
```

visit:
```
http://127.0.0.1:8050
```


---

## Deployment

The application is compatible with:

- Render  
- Heroku-style platforms  
- Docker-based deployments  

For production deployment, the dataset can be hosted externally and downloaded at runtime to comply with repository size constraints.

---

## Project Objectives

This project was designed to demonstrate:

- Civic data engineering  
- Geospatial analytics  
- Interactive dashboard architecture  
- Policy-relevant data interpretation  
- Cloud-ready Python application deployment  

It reflects an applied approach to public-sector analytics and open data transparency.

---

## Future Enhancements

Planned extensions may include:

- Multi-year aggregation  
- Per-capita normalization  
- Heatmap (hour × weekday matrix)  
- Predictive pattern modeling  
- PostgreSQL/PostGIS backend scaling  
- Automated anomaly detection  
- Bias metric modeling  

---

## Author

Jamir Banks  
  
