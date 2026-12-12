# 🚗 Road Accident Analysis Dashboard | Tableau

Analyzing road accident patterns, casualty severity, vehicle involvement and road conditions using Tableau.

**Tableau Public · Data Analytics · Data Visualization · Interactive Dashboards**

## 01. What is this?

Road accidents are a major public safety concern. Understanding accident frequency, casualty severity, vehicle involvement, weather conditions and road characteristics helps identify patterns in road safety data.

This project is an interactive Tableau dashboard built using Road Accident Data. It explores accident distribution across different years, locations, vehicle types, weather conditions and road surface conditions.

The dashboard combines KPI cards, comparative analysis, interactive filters, charts and geographic visualizations to provide insights into road accident patterns and casualty trends.

## 02. Dashboard Preview

![Road Accident Analysis Dashboard](Screenshots/road_accident_dashboard.png)

## 03. Features

🚗 **Accident Overview:** Displays total accidents and casualties through KPI cards.

⚠️ **Casualty Severity Analysis:** Examines fatal, serious and slight casualties.

📅 **Year-wise Comparison:** Compares accident and casualty trends between the current and previous years.

🚙 **Vehicle Analysis:** Identifies casualty patterns across different vehicle types.

🗺️ **Geographic Distribution:** Visualizes accident locations across the UK.

🌦️ **Weather Analysis:** Explores casualty distribution under different weather conditions.

🛣️ **Road Surface Analysis:** Examines casualties across different road surface conditions.

🎛️ **Interactive Filters:** Explore the dashboard using year and accident severity filters.

## 04. Dashboard Overview

The dashboard presents key performance indicators and visualizations to understand road accident patterns.

| Analysis | Dashboard Representation |
|---|---|
| Total Accidents | KPI Card |
| Total Casualties | KPI Card |
| Fatal Casualties | KPI Card |
| Serious Casualties | KPI Card |
| Slight Casualties | KPI Card |
| Yearly Comparison | Comparative Charts |
| Vehicle-wise Analysis | Bar Chart |
| Geographic Distribution | Map |
| Weather Conditions | Chart |
| Road Surface Conditions | Chart |

**Key Analysis Areas**

- Comparison of accident and casualty figures across years.
- Distribution of casualties by severity.
- Identification of vehicle types associated with higher casualty counts.
- Geographic exploration of accident locations.
- Comparison of casualties under different weather conditions.
- Analysis of road surface conditions and casualty patterns.

## 05. Data Cleaning & Preprocessing

The raw Road Accident dataset was inspected and prepared for analysis using Tableau.

The data preparation workflow involved:

**1. Data Import**
- Connected the CSV dataset to Tableau.
- Examined the available records, columns and data structure.

**2. Data Quality Checks**
- Checked the dataset for exact duplicate rows.
- Identified 19 exact duplicate records in the supplied source dataset.
- Reviewed missing values across relevant columns.

**3. Missing Value Analysis**

The following missing values were identified in the source dataset:

| Column | Missing Values |
|---|---:|
| Weather Conditions | 14,128 |
| Road Type | 4,520 |
| Road Surface Conditions | 726 |
| Longitude | 26 |
| Latitude | 25 |
| Urban or Rural Area | 15 |

**4. Data Type Validation**
- Reviewed numerical, categorical, geographic and date fields.
- Checked fields such as Accident Date, Number of Casualties, Number of Vehicles, Latitude and Longitude.

**5. Data Preparation**
- Identified relevant dimensions and measures for dashboard development.
- Prepared accident severity, vehicle type, weather and road condition fields for analysis.

**6. Dashboard Development**
- Used the prepared data to create visualizations and KPI representations.
- Combined individual visualizations into an interactive dashboard.

*Note: The duplicate and missing-value figures above describe the supplied source CSV. They do not imply that these records were removed or replaced.*

## 06. Data Analysis & Visualization

The dataset was analyzed to explore accident patterns and casualty distribution across multiple dimensions.

| Analysis | Visualization | Purpose |
|---|---|---|
| Total Accidents | KPI Card | Displays total accident records |
| Total Casualties | KPI Card | Shows total recorded casualties |
| Casualty Severity | KPI Cards | Compares fatal, serious and slight casualties |
| Yearly Comparison | Comparative Charts | Examines year-wise changes |
| Vehicle Analysis | Bar Chart | Compares casualties by vehicle type |
| Geographic Analysis | Map | Displays accident locations |
| Weather Analysis | Chart | Examines casualties by weather conditions |
| Road Surface Analysis | Chart | Compares casualties across road surfaces |

**Key Calculations & Measures**

The dashboard uses measures and calculations for:

- Total accident count.
- Total casualty count.
- Fatal, serious and slight casualty counts.
- Vehicle-wise casualty comparison.
- Current-year and previous-year comparison.
- Year-wise accident and casualty analysis.

## 07. System Architecture

The following architecture represents the data workflow used to develop the Tableau dashboard.

```mermaid
flowchart TD
    A["Road Accident Dataset (CSV)"] --> B["Data Connection"]
    B --> C["Data Inspection & Quality Checks"]
    C --> D["Data Preparation"]
    D --> E["Dimensions & Measures"]
    E --> F["Calculated Fields & KPIs"]
    F --> G["Tableau Visualizations"]
    G --> H["Interactive Dashboard"]
    H --> I["Accident Overview"]
    H --> J["Casualty Severity"]
    H --> K["Vehicle & Weather Analysis"]
    H --> L["Geographic & Road Analysis"]
```

**Dashboard Interaction Workflow**

```mermaid
flowchart TD
    A["Interactive Dashboard"] --> B["Year Filter"]
    A --> C["Accident Severity Filter"]
    B --> D["Filtered Data"]
    C --> D
    D --> E["Updated KPI Cards"]
    D --> F["Updated Charts & Maps"]
    E --> G["Accident Pattern Analysis"]
    F --> G
```

## 08. Dataset

**Road Accident Data**

The project uses a road accident dataset containing accident records with information about severity, casualties, vehicles, geographic coordinates and environmental conditions.

**Dataset Overview**

| Information | Details |
|---|---:|
| Total Records | 660,679 |
| Total Columns | 14 |
| Total Casualties | 896,568 |
| Date Range | 2019–2022 |
| Geographic Coverage | United Kingdom |

**Dataset Attributes**

- Accident index and accident date.
- Accident severity.
- Latitude and longitude.
- District area.
- Number of casualties.
- Number of vehicles.
- Vehicle type.
- Road type.
- Road surface conditions.
- Weather conditions.
- Light conditions.
- Urban or rural area.

**Accident Severity Distribution**

| Severity | Accident Records |
|---|---:|
| Slight | 563,801 |
| Serious | 88,217 |
| Fatal | 8,661 |

**Vehicle Type Categories**

The dataset includes different vehicle categories such as:

- Cars.
- Vans and goods vehicles.
- Buses and coaches.
- Motorcycles.
- Taxis and private hire vehicles.
- Other vehicle categories.

## 09. Technology Stack

| Technology | Purpose |
|---|---|
| Tableau Public | Dashboard development |
| CSV | Dataset source |
| Tableau Calculations | KPI and analytical calculations |
| Data Analytics | Accident and casualty analysis |
| Data Visualization | Charts, maps and KPI representation |
| Interactive Filters | Dynamic dashboard exploration |

## 10. Project Structure

```text
Tableau-Dashboard/
│
├── Dashboard/
│   └── Road-Accident-Analysis.twbx
│
├── Dataset/
│   └── accident data.csv
│
├── Screenshots/
│   └── road_accident_dashboard.png
│
└── README.md
```

## 11. Quick Start

**1. Clone the Repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Open the Project**

Navigate to the downloaded project folder.

**3. Open the Dashboard**

Open `Road-Accident-Analysis.twbx` using Tableau Desktop or Tableau Public.

**4. Explore**

Use the available filters, KPI cards, charts and geographic visualizations to explore road accident and casualty patterns.

## 12. Future Scope

- Extend the analysis with additional years of accident data.
- Explore more detailed regional accident comparisons.
- Analyze additional factors associated with accident severity.
- Enhance dashboard interactivity and filtering.
- Develop deeper insights into vehicle-wise and environmental accident patterns.

---

**Disclaimer:** This project is intended for educational and analytical purposes. The dataset represents recorded road accident information. The observed patterns should not be interpreted as proof of causation.