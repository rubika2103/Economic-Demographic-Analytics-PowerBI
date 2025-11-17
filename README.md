# Global Economic & Demographic Trends Analysis

This project analyzes global population, GDP, health indicators, and demographic trends using data from SQL and Excel sources. The objective is to clean, transform, analyze, and visualize insights through an interactive Power BI dashboard.

---

## 📁 Data Sources

### **1. SQL Database (CountriesWorld)**
Fields include:
Country, Country Code, Region, Population, Area, Density, Coastline, Net Migration,  
Infant Mortality, GDP per Capita, Literacy, Phones, Arable %, Climate, Birthrate,  
Deathrate, Agriculture %, Industry %, Service %.

### **2. Excel Files**
- **PopulationPerCountry** → Population data (1960–2017)  
- **MetaData** → Region, Income Group, Country Info  
- **GDP 1960–2016** → GDP growth data across 56 years  

---

## 🧹 Data Cleaning & Transformation

Performed in **Power Query**:
- Removed duplicates & missing values  
- Standardized country & code formats  
- Checked data types and fixed inconsistencies  
- Unpivoted year columns for time-series analysis  
- Merged tables using Country Name / Country Code  
- Built a star-schema data model  

---

## Descriptive Statistical Analysis

- Mean, median & standard deviation of population  
- Average GDP per capita by country & region  
- Highest & lowest GDP countries  
- Infant mortality distribution (min, max, SD)  
- Average literacy rate across regions  
- Growth trends (population, GDP, infant mortality) from 1960–2017  

---

##  DAX Measures

Examples used:
- **Population Growth Rate**  
- **GDP Growth Rate**  
- **GDP per Capita Calculation**  
- **Regional Aggregations**  
- **Correlation indicators (e.g., Literacy vs GDP)**  

---

##  Visualizations Included

- Population trends (1960–2017)  
- GDP per capita by country  
- Region-wise literacy rates  
- Population density map  
- Infant mortality vs GDP correlation  
- Growth trend lines  
- Regional comparisons & rankings  

Dashboard features:
- Slicers for Region, Income Group, Year  
- Interactive maps  
- Drill-through pages  
- Tooltips for extra insights  

---

##  Key Insights

- Countries in high-income groups show strong GDP growth and low infant mortality.  
- Literacy rate has a positive relationship with GDP.  
- Population growth rates vary significantly across regions.  
- Some countries show declining mortality trends over decades.  
- Regional GDP contributions are highly uneven worldwide.  

---
##  Conclusion

This project integrates multiple data sources, cleans and transforms them in Power BI, applies descriptive statistics and DAX calculations, and presents a clear visual narrative of global economic and demographic patterns through an interactive dashboard.

