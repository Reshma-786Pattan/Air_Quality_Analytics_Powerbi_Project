# Air Quality Analytics Dashboard | Power BI

## Project Overview

The **Air Quality Analytics Dashboard** is an interactive Power BI project developed to analyze air quality monitoring data across **India, China, and the United States** from 2014 to 2022.

The project uses approximately **1.99 million cleaned records** to explore pollutant distributions, country-wise air quality patterns, geographical monitoring locations, and temporal variations.

The dashboard provides interactive visualizations and filters to help users explore air quality data from multiple perspectives.

## Project Objectives

- Analyze air quality monitoring records across three countries.
- Understand the distribution of different air pollutants.
- Compare pollutant concentrations across countries.
- Explore geographical patterns in monitoring locations.
- Analyze yearly, monthly, and seasonal variations.
- Present findings through interactive Power BI dashboards.

## Dataset Information

| Description | Details |
|---|---|
| Countries | India, China, USA |
| Time Period | 2014–2022 |
| Original Records | Approximately 2 million |
| Cleaned Records | 1,986,585 |
| Monitoring Locations | Approximately 4,508 |
| Pollutants | 8 |
| Data Sources | 33 |

### Key Dataset Columns

- `location`
- `area_name`
- `country`
- `pollutant`
- `value`
- `timestamp`
- `unit`
- `source_name`
- `averaged_over_in_hours`
- `latitude`
- `longitude`
- `location_geom`

Additional time-based columns include `Year`, `Month`, and `Month_Number`.

## Dashboard Pages

### 1. Air Quality Overview

Provides a high-level summary of air quality monitoring data.

**Key Performance Indicators (KPIs):**
- Total Records
- Monitoring Locations
- Pollutants Monitored
- Countries Covered

**Visualizations:**
- Pollutant Monitoring Distribution Across Countries
- Average PM2.5 Concentration by Country
- Monthly PM2.5 Concentration Trends by Country
- Monitoring Records by Data Source
- Country-wise Monitoring Records by Pollutant
- Pollutant-wise Monitoring Records Distribution

### 2. Pollutant Analysis

Focuses on analyzing pollutant values and comparing their variations.

**Key Performance Indicators:**
- Average Pollutant Value
- Median Pollutant Value
- Maximum Pollutant Value
- Total Records

**Visualizations:**
- Area-wise Pollutant Values by Country
- Year-wise Average Pollutant Values
- Monthly Average Pollutant Values by Country

### 3. Geographical Analysis

Explores the geographical distribution of air quality monitoring locations across India, China, and the USA.

**Key Performance Indicators:**
- Monitoring Locations
- Areas Covered
- Countries Covered

**Visualizations:**
- Geographical distribution of air quality monitoring locations using map visualization.

### 4. Temporal & Seasonal Analysis

Analyzes changes in pollutant values and monitoring records over time.

**Visualizations:**
- Year-wise Average Pollutant Values
- Year-wise Monitoring Record Distribution
- Year and Month-wise Analysis using a matrix

This page helps explore yearly and monthly patterns in the available air quality records.

## Interactive Features

The dashboard includes interactive slicers for:

- Country
- Pollutant
- Year
- Measurement Unit

These filters allow users to explore specific countries, pollutants, time periods, and measurement units.

## Tools & Technologies

- **Power BI Desktop** – Dashboard development and data visualization
- **Power Query** – Data transformation and preparation
- **DAX** – Measures and analytical calculations

## Key Highlights

- Analyzed approximately 1.99 million cleaned air quality records.
- Developed a four-page interactive Power BI dashboard.
- Compared air quality monitoring patterns across three countries.
- Explored pollutant distributions and concentration trends.
- Used geographical and time-based visualizations to analyze monitoring data.

## How to Use the Dashboard

1. Download or clone this repository.
2. Open the `.pbix` file using Power BI Desktop.
3. If required, update the dataset source path in Power Query.
4. Refresh the data.
5. Navigate through the four dashboard pages.
6. Use the slicers to explore different countries, pollutants, years, and units.

## Project Outcome

Developed an interactive Power BI dashboard that transforms large-scale air quality monitoring data into meaningful visual insights, enabling country-wise, pollutant-wise, geographical, and time-based analysis.
