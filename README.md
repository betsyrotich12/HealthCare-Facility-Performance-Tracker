# Healthcare Facility Performance Tracker

## Business Challenge
A regional health ministry overseeing public healthcare delivery across African countries noticed wide variations in patient volume and coverage, but lacked a consolidated view of actual ground-level performance. The goal of this project was to clean, standardize, and transform messy public health indicator exports into a structured Google Sheets performance tracker to help programme directors quickly identify performance gaps and pinpoint units requiring immediate intervention.

## Tools Used
* **Google Sheets:** Data cleaning, conditional formatting, pivot table aggregation, dashboard visualization.
* **Microsoft Excel:** Local data export format validation.
* **WHO Global Health Observatory (GHO):** Data source.

## Dataset Information & Limitations
* **Source:** [WHO Global Health Observatory — Health Service Coverage Data](https://www.who.int/data/gho)
* **Indicator:** UHC Service Coverage Index (0–100) (2018–2023)
* **Known Limitation:** Per WHO GHO specifications, data is aggregated at national and regional levels rather than facility levels. For the purposes of this tracker, individual country reporting units (e.g., Ethiopia, Ghana, Kenya, Nigeria, Rwanda, South Africa) are treated as regional reporting facilities.

---

## Key Findings
1. **Regional Upward Trend:** Overall average service coverage improved steadily across regions from **49.0 in 2018 to 52.7 in 2023**, with Southern Africa consistently maintaining the highest regional benchmark (~62.0 in 2023).
2. **Top Performers:** **South Africa (74)**, **Rwanda (59)**, and **Kenya (57)** lead performance with sustained upward progress over the 5-year evaluation window.
3. **Critical Underperformers Flagged:** **Ethiopia (33)** and **Nigeria (47)** represent the lowest-performing units, remaining substantially below the regional baseline and flagged for **Urgent Attention** and targeted resource allocation.

---

## Visual Dashboard
### Health Facility Performance Comparison (2023)
![Facility Performance Comparison](<images/Health Facility Performance Comparison.png>)

### Regional Service Coverage Trend (2018–2023)
![Regional Coverage Trend](<images/Service Coverage trend by region.png>)

---

## Reflection & Analytical Insights

### 1. Significant Data Quality Issue & Resolution
* **Issue:** The raw export contained inconsistent column headers, redundant UUID identifiers, and blank rows that caused `#DIV/0!` errors in pivot aggregations.
* **Resolution:** Filtered out null records and blank date periods, standardized reporting names, and logged every transformation in a dedicated `Cleaning_Log` tab.

### 2. What Story Does the Dashboard Tell That Raw Tables Do Not?
* While raw score tables only display disconnected numbers, the visual charts instantly separate high performers from lagging facilities. The column comparison immediately spotlights the severe 41-point gap between the top performer (South Africa at 74) and critical laggards (Ethiopia at 33), making it instantly clear where intervention is most urgently needed.
  
### 3. Ministry Presentation Lead (3 Sentences)
> *"Over the last five years, average service coverage has steadily risen from 49.0 to 52.7 across our network, but significant regional disparity remains. While facilities in Rwanda and Kenya are thriving at scores near 60, critical intervention is required for Ethiopia (33) and Nigeria (47), which lag far behind. We recommend an immediate operational audit to direct targeted resources and staffing to these two priority facilities."*

---

## AI Assistance Disclosure
AI assistance was consulted during this project to troubleshoot pivot table layout errors, format decimal precision, and review clarity for analytical documentation. All data interpretations, calculations, and final recommendations were independently validated.
