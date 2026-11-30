# District wise-Climate-Change-Index-of-Maharashtra

Ranks 36 districts of Maharashtra based on four climate indicators using Principal Component Analysis (PCA). The project analyzes long-term climate trends and variability in rainfall, maximum temperature, minimum temperature, and Diurnal Temperature Range (DTR), and presents district-wise Climate Change Index (CCI) rankings through an interactive map.

## Live Demo

🌐 **Streamlit App:** (https://maharashtra-climate-index-vc8brerjjdmz6fjxmgu2mi.streamlit.app/)

## About the Project

This project was developed as part of a B.Sc. Statistics academic project. It aims to analyze district-wise climate change patterns across Maharashtra over the period 2000–2025.

The study uses Principal Component Analysis (PCA) to combine multiple climate indicators into a single Climate Change Index (CCI), allowing comparative ranking of the 36 districts.

## Method

- Collected daily district-wise climate data for 36 districts of Maharashtra from 2000 to 2025.
- Selected four climate indicators: Rainfall, Maximum Temperature (Tmax), Minimum Temperature (Tmin), and Diurnal Temperature Range (DTR).
- Converted daily data into monthly data.
- Analyzed long-term climate trends using trend slope and statistical significance.
- Calculated normalized trend and variability scores for each climate indicator.
- Combined trend and variability scores to obtain individual district-wise climate indicator scores.
- Standardized the four climate indicator scores using Z-score standardization.
- Applied Principal Component Analysis (PCA) to the standardized indicators.
- Used the first principal component (PC1) to derive PCA-based Climate Change Index scores.
- Ranked all 36 districts according to their PCA-based CCI scores.
- Developed an interactive district-wise climate map and deployed the application using Streamlit.

## Climate Indicators

1. **Rainfall:** Measures changes in rainfall patterns and variability.
2. **Maximum Temperature (Tmax):** Measures changes in maximum daily temperature.
3. **Minimum Temperature (Tmin):** Measures changes in minimum daily temperature.
4. **Diurnal Temperature Range (DTR):** Measures the difference between maximum and minimum daily temperatures.

## Data Sources

- Open-Meteo Historical Climate Data (2000–2025).
- District-wise geographical boundary data (GeoJSON).
- Monthly climate statistics derived from daily observations.

## Map

The interactive map displays PCA-based Climate Change Index rankings across the 36 districts of Maharashtra.

- Districts are coloured according to their CCI ranking groups.
- Users can click on a district to view its name, PCA-based CCI score, and rank.
- The map provides a geographical comparison of climate change patterns across Maharashtra.

## Tools Used

Python, Pandas, NumPy, SciPy, Scikit-learn, GeoPandas, Plotly, Streamlit, Google Colab, Excel, GitHub.

## Files

- `app.py` – Streamlit application code.
- `Maharashtra_36_Districts_PCA_CCI_Final_Ranking.xlsx` – PCA calculations, indicator scores, loadings, weights, and final district rankings.
- `Maharashtra_Districts_36.geojson` – Maharashtra district geographical boundaries.
- `requirements.txt` – Required Python libraries.

## Note

The PCA-based Climate Change Index represents a relative comparison of the 36 districts using four selected climate indicators over the period 2000–2025.

The index is based on the first principal component (PC1), which captures the maximum possible variance among the standardized climate indicators.

The rankings depend on the selected indicators, study period, standardization method, and PCA results. They do not directly represent the overall climate vulnerability, disaster risk, or socioeconomic impact of each district.
