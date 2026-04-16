# Aviation Accident Analysis (1983-2023)

## Project Overview
This project provides a comprehensive analysis of aviation accident data to identify the safest aircraft makes and models for commercial and private use. Commissioned by an aviation insurance firm, the study focuses on identifying aircraft with low rates of total destruction and minimal risks of fatal or serious passenger injuries.

## Business Problem
An airline/airplane insurer needs to determine which aircraft types represent the lowest risk for their portfolio. The analysis specifically addresses:
1.  **Safety Performance**: Which manufacturers and models exhibit the lowest casualty rates and structural failure (total destruction) in accidents?
2.  **Risk Segmentation**: How do safety profiles differ between small aircraft (≤ 20 passengers) and large commercial jets?
3.  **Environmental Factors**: How do external conditions, specifically weather (VMC vs. IMC), impact the severity of accidents?

## Data Description
The analysis utilizes aviation accident data from 1948 to 2023, with a primary focus on the **1983-2023** timeframe to ensure relevance to modern insurance standards and active aircraft fleets.

*   **Initial Dataset**: 88,889 records.
*   **Filtered Dataset**: ~70,000 records, excluding amateur-built/experimental aircraft.
*   **Target Segments**:
    *   **Small Aircraft**: ≤ 20 passengers (~96% of data).
    *   **Large Aircraft**: > 20 passengers.

## Methodology

### 1. Data Cleaning & Standardization
*   **Name Normalization**: Standardized manufacturer names (e.g., consolidating "Piper" and "Piper Aircraft").
*   **Missing Value Imputation**: Imputed injury counts to zero where appropriate to allow for cumulative metric calculations.
*   **Filtering**: Focused on professional builds from the last 40 years; removed columns with >60% missing data (e.g., Latitude/Longitude).

### 2. Feature Engineering
*   **CasualtyRate**: Calculated as `(Fatal + Serious Injuries) / Total Passengers`.
*   **IsDestroyed**: A binary flag derived from `Aircraft.damage` status.
*   **TotalPassengers**: Derived from the sum of all injury categories and uninjured counts.

## Key Insights
*   **Safety Leaders (Large)**: **Boeing** and **Airbus** exhibit the lowest mean casualty rates and highest structural resilience among large commercial fleets.
*   **Safety Leaders (Small)**: **Aviat** and **DeHavilland** show the highest structural integrity and lowest injury profiles for regional/private operations.
*   **Weather Impact**: Accidents occurring in **IMC (Instrument Meteorological Conditions)** are roughly **twice as likely** to result in total aircraft destruction compared to those in VMC.

## Strategic Recommendations
*   **Commercial Portfolios**: Prioritize coverage for Boeing and Airbus fleets due to their proven safety redundancy.
*   **Regional Operators**: Offer competitive rates for Aviat or DeHavilland models.
*   **Risk Mitigation**: Implement a "Weather Premium" or surcharges for operators frequently flying in IMC-prone regions, especially when using models with high destruction ratios in such conditions.

## Visualizations
*(Note: To view these visualizations, please run the analysis notebook. Below are descriptions of key findings)*
*   **Weather Impact on Aircraft Damage**: A comparison of VMC vs. IMC conditions showing the spike in "Destroyed" status during instrument conditions.
*   **Manufacturer Safety Comparison**: Rankings of top makes by casualty rate for both small and large aircraft segments.

## Project Structure
```text
├── .gitignore                              # Git ignore rules
├── requirements.txt                        # Python dependencies
├── Aviation_Accidents_Cleaning.ipynb       # Data preprocessing and cleaning
├── Aviation_Accidents_Data_Analysis.ipynb  # EDA and visualization
├── data/
│   ├── AviationData.csv                    # Raw dataset
│   ├── AviationData_Cleaned.csv            # Processed dataset
│   └── USState_Codes.csv                   # Supplemental location data
├── presentation_content.md                 # Summary of findings
└── README.md                               # Project documentation
```

## How to Run
1. Clone the repository.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run `Aviation_Accidents_Cleaning.ipynb` to generate the cleaned dataset.
4. Run `Aviation_Accidents_Data_Analysis.ipynb` to view the full analysis and visualizations.

## License
This project is licensed under the terms of the LICENSE file included in the repository.

