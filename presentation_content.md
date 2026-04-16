**Presentation: Aviation Accident Analysis (1983-2023)**  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANklEQVR4nO3OQQmAABRAsSfYxZo/kC1sYQLPJrCCNxG2BFtmZquOAAD4i3Ot7mr/egIAwGvXA4qzBdC53Vr8AAAAAElFTkSuQmCC)  
**Initial Data Exploration Findings**  
**Key Insights from the Dataset**  
- **Timeframe Focus**: The analysis focused on 1983-2023 (40-year limit) to ensure relevance for current aircraft insurance and safety standards.  
- **Dataset Composition**:  
- Initial: 88,889 records.  
- Filtered: ~70,000 professional builds (excluding amateur/experimental builds).  
- Majority are **Small Aircraft (<= 20 passengers)** representing ~96% of the data.  
- **Safety Leaders**:  
- **Large Aircraft**: Boeing and Airbus exhibit the lowest mean casualty rates.  
- **Small Aircraft**: Aviat and DeHavilland show the highest structural integrity and lowest injury profiles.  
- **Severity Factors**: Accidents in  **IMC (Instrument Meteorological Conditions)** are significantly more likely to result in total aircraft destruction than those in VMC.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANElEQVR4nO3OQQmAABRAsad4EjtY9fewnUms4E2ELcGWmTmrKwAA/uLeqrU6vp4AAPDa/gDzWAM6QQXRdAAAAABJRU5ErkJggg==)  
** **  
**Business Question for Further Analysis**  
**"How does the interaction between weather and aircraft age impact insurance risk for regional operators?"**  
- **The Trend**: While modern large jets have high safety redundancy, regional/small aircraft safety is highly sensitive to external conditions.  
- **Visualization (from analysis)**: The "Impact of Weather Condition" bar chart clearly shows that:  
- **IMC conditions** roughly *double* the likelihood of total aircraft destruction compared to VMC.  
- **Casualty rates** also spike in IMC, regardless of manufacturer.  
- **Further Analysis**: Could a "Weather Premium" be applied specifically to operators in regions with high IMC frequency? We should investigate the correlation between pilot certification levels and these outcomes.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AABAAsSPBCUbfEm6YmFDBhAU2QtIq6DIzW7UHAMBfnGt1V8fXEwAAXrse/w8F7pbTa1oAAAAASUVORK5CYII=)  
** **  
**Identified Data Cleaning Tasks**  
**Ensuring Data Quality and Standardization**  
- **Standardization**:  
- Make and Model names were converted to lowercase and stripped of whitespace (e.g., "BOEING" -> "boeing").  
- Consolidated duplicates (e.g., "Piper Aircraft" vs "Piper").  
- **Null Handling**:  
- Injury columns (Total.Fatal.Injuries, etc.) had missing values imputed to 0 to allow for cumulative metric calculations.  
- Rows missing critical Model identifiers were dropped to preserve analytical integrity.  
- **Feature Engineering**:  
- Created CasualtyRate: (Fatal + Serious) / Total Passengers.  
- Created IsDestroyed: Binary flag derived from the Aircraft.damage status.  
- **Filtering**:  
- Filtered out columns with >60% missing data (e.g., Latitude, Longitude, Schedule).  
- Isolated Amateur.Built = "No" to focus on professional manufacturing.  
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnEAAAACCAYAAAA3pIp+AAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAANUlEQVR4nO3OMQ2AUBBAsUfyRTCh9VRgEBGsWGAjJK2CbjNzVGcAAPzFtapV7V9PAAB47X4AEWgEMAY9+pUAAAAASUVORK5CYII=)  
** **  
**Summary & Recommendations**  
**Strategic Path Forward**  
- **Large Commercial**: Prioritize coverage for  **Boeing/Airbus** fleets.  
- **Regional/Small**: Offer competitive rates for  **Aviat** or  **DeHavilland** models; consider surcharge for models with historically high IsDestroyed ratios in IMC.  
- **Next Steps**: Expand analysis to include  **Phase of Flight** (Landing/Takeoff) to refine risk assessments for specific airport hubs.  
