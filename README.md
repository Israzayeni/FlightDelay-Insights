# Understanding and Predicting US Flight Delays

## Project overview

Flight delays cost airlines, airports and passengers time and money. This project analyzes delays of US domestic flights following the **CRISP-DM** methodology, from understanding and preparing the data to extracting insights and building an application.

### Objectives

- Understand **when, where and why** flights are delayed (by airline, airport, hour, month and weather conditions).
- Group **airports by delay behavior** using clustering, and explain what each group means.
- Deliver an **application** that [predicts / visualizes] flight delays.

### Dataset

- **Source:** [flight data source, e.g. US Bureau of Transportation Statistics] merged with [weather source, e.g. Open-Meteo].
- **Period:** [start date] to [end date]
- **Size after preparation:** 2,633,029 flights and 112 columns.
- **Target:** `class` (0 = on time, 1 = delayed), where a flight is delayed when [arrival delay >= 15 minutes].
- **Content:** flight identity (date, airline, origin, destination), scheduled and actual times, delays and delay causes, distance, and weather variables at the airport.

The full dataset is not stored in this repository because of its size (about 400 MB). Download it here: [Google Drive link].

### Methodology (CRISP-DM)

1. **Business understanding:** define the delay problem and objectives.
2. **Data understanding:** collection, sampling, merging with weather data, data dictionary.
3. **Data preparation:** missing values, duplicates, data types, outliers, encoding, normalization, new features.
4. **Analysis:** descriptive statistics and visualizations, then clustering of airports.
5. **Deployment:** delay application (due in January).

### Deliverables

| Deliverable | Content | Due date |
|---|---|---|
| Livrable 1 | Data understanding, preparation, descriptive analysis and clustering | [date] |
| Livrable 2 | Application | January [year] |

### Key results so far

K-Means clustering of 351 airports (8 features, K=4, silhouette 0.44) reveals four groups:

- medium and small airports with low delays (285 airports),
- large northern and coastal hubs, cooler and windier (12),
- large southern and eastern hubs, warm and rainy (14),
- small seasonal, resort and island airports with the worst delays (40).

Big hubs are not the most delayed. The worst delays appear in small airports with no bad weather on average, so weather alone does not explain them. A second method (hierarchical clustering) agrees with this structure (Adjusted Rand Index of 0.71).

### Team

| Person | Role | Name |
|---|---|---|
| P1 | Subject framing and business understanding |
| P2 | Data collection and merging | 
| P3 | Cleaning (part A) |
| P4 | Cleaning (part B) | 
| P5 | Descriptive analysis and visualization |
| P6 | Clustering and report assembly |
