# Healthcare System Performance in Africa
### A Data Analytics Case Study | Python | World Bank Data

## Overview
This project analyses health system performance across 
53 African countries from 2010 to 2024 using World Bank 
open data. It examines physician density, nurse 
availability, hospital bed capacity and health 
expenditure to identify performance gaps, regional 
patterns and country-level trends.

## Key Findings
- Only 4 of 53 African countries meet the WHO minimum 
  standard for physician availability (1.0 per 10,000)
- Only 2 countries meet all three WHO workforce 
  thresholds simultaneously
- 28 countries (53%) meet none of the three thresholds
- Health expenditure correlates strongly with all three 
  workforce indicators (r > 0.74)
- Senegal lost 65.7% of its physician ratio over 10 
  years, consistent with accelerating brain drain
- North Africa is the only region where the median 
  country meets the WHO physician minimum. East Africa, 
  the most populous region, records the lowest median 
  at 0.143 per 10,000

## Project Structure

```
healthcare-africa-analysis/
├── healthcare_africa_analysis_v2.ipynb
├── requirements.txt
├── data/
│   ├── raw_doctors.csv
│   ├── raw_nurses.csv
│   ├── raw_beds.csv
│   ├── raw_expenditure.csv
│   ├── raw_population.csv
│   ├── 02_processed_latest.csv
│   └── 02_processed_panel.csv
└── charts/
    ├── chart1_physician_availability.png
    ├── chart2_expenditure_vs_doctors.png
    ├── chart3_regional_performance.png
    ├── chart4_physician_trends.png
    └── chart5_compliance_scorecard_light.png
```


## How to Reproduce
1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Open `healthcare_africa_analysis_v2.ipynb` in 
   Jupyter Notebook or VS Code
4. Run all cells from top to bottom
5. Data is loaded from saved CSV files - no API 
   call required after first run

## Tools and Libraries

- Python 3.14
- pandas 3.1.1
- numpy 2.5.5
- matplotlib 3.11.2
- seaborn 0.13.2
- requests 2.34.2
- Jupyter Notebook
- Visual Studio Code

## Data Source
World Bank Open Data API
- Indicators: Physicians per 10,000 (SH.MED.PHYS.ZS), 
  Hospital beds per 10,000 (SH.MED.BEDS.ZS), 
  Nurses per 10,000 (SH.MED.NUMW.P3), 
  Health expenditure per capita (SH.XPD.CHEX.PC.CD), 
  Total population (SP.POP.TOTL)
- Coverage: 53 African countries, 2010-2024
- Access: https://data.worldbank.org

## Author

**Chris Awoke**

Data Analyst and Co-founder of Wikrena Limited, 
a data education and AI company. Author of 
*The Self-Taught Data Analyst*. Focused on 
healthcare systems analytics in Africa and building 
toward operational intelligence for the oil and 
gas sector.

- Portfolio: [chrisawoke.com/portfolio](chrisawoke.com/portfolio)
- LinkedIn: [linkedin.com/in/chrisawoke](linkedin.com/in/chrisawoke)
- Website: [chrisawoke.com](chrisawoke.com)

## Case Study

The full written case study including problem statement, 
methodology, findings, recommendations and limitations 
is published at:

[View Full Case Study](https://chrisawoke.com/portfolio/healthcare-africa)
