# 🏖️ UAE Tourism Behavior Analysis (EDA Project)

A comprehensive **Exploratory Data Analysis (EDA)** project examining tourist behavior and spending patterns in the **United Arab Emirates**.  
This notebook showcases **data storytelling, visualization, and insight generation**, ideal for portfolio presentation or job interviews.

---

## 📘 Project Overview

Tourism is one of the UAE’s fastest-growing economic sectors.  
This analysis explores the **motivations, preferences, and spending behavior** of international tourists visiting the UAE.

**Main Objectives**
1. Identify which countries contribute most visitors.  
2. Understand travel purposes and accommodation preferences.  
3. Explore how spending patterns relate to stay duration and family status.  
4. Provide actionable insights for tourism strategy and marketing.

---

## 🧠 Skills Demonstrated
- Data Cleaning & Preprocessing (Pandas, NumPy)  
- Visualization (Matplotlib, Seaborn)  
- Descriptive & Inferential Analysis  
- Correlation and Regression Interpretation  
- Storytelling with Data for Business Insights  

---

## 📊 Dataset Overview

| Column | Description |
|--------|--------------|
| `Tourist_ID` | Unique identifier for each tourist |
| `Country` | Country of origin |
| `Age` | Age of the tourist |
| `Gender` | Gender category |
| `Travel_Purpose` | Purpose of visit (Leisure, Business, Medical, Education) |
| `Preferred_Destination` | Destination type (Beach, City, Mountain, etc.) |
| `Stay_Duration_Days` | Total number of days spent in UAE |
| `Spending_USD` | Total spending during the trip |
| `Accommodation_Type` | Type of lodging (Hotel, Resort, Hostel, Airbnb) |
| `Travel_Frequency_per_Year` | Trips per year |
| `Average_Spending_*` | Average spending breakdown (Accommodation, Transport, Food) |
| `Average_Cost_Per_Day_AED` | Cost per day in AED |
| `With_Family` | Indicates if the tourist traveled with family |

**Dataset Source:**  
[Kaggle – Tourism Behavior Analysis in UAE](https://www.kaggle.com/datasets/muhamamdumeraliriaz/tourism-behavior-analysis-in-uae)

---

## 🧹 Data Cleaning & Transformation Notes

- **Rows Dropped:** Removed 3 duplicates and minor incomplete rows (mostly missing spending values).  
- **Imputation:**  
  - Numerical NaNs (e.g. `Average_Cost_Per_Day_AED`) → replaced with column **median**.  
  - Categorical NaNs (e.g. `Accommodation_Type`) → filled with column **mode**.  
- **Transformations:**  
  - Standardized text casing (`'male' → 'Male'`, `'business' → 'Business'`).  
  - Derived new features:
    - `Average_Spending_Total_USD` = Accommodation + Transport + Food.
    - `AgeGroup` = categorical bins (`<18`, `18–24`, `25–34`, etc.).
    - Converted USD → AED using **1 USD = 3.67 AED**.  
  - Removed extreme outliers above the **99th percentile** for spending metrics.  
- **Reproducibility:**  
  - All cleaning steps scripted in the notebook under *Data Cleaning & Preprocessing*.  
  - Running the notebook from start reproduces identical results.

---

## 📈 Exploratory Visualizations

### 🌍 Demographics
- Top tourist nationalities: **Germany, Canada, and the UK** lead, followed by **India and China**.  
- Balanced gender and age distribution (25–60 years dominates).  
- Slight rise among **65+ travelers**, suggesting growth in senior tourism.

![Demographics](assets/demographics.png)

---

### 🎯 Travel Preferences
- **Leisure and Education** are the top travel purposes.  
- **Beaches, Cities, and Mountains** are most popular destinations.  
- **Resorts and Hotels** dominate accommodation choices.

![Preferences](assets/preferences.png)

---

### 💰 Spending & Stay Behavior
- Longer stays → higher total spending, though with diminishing returns per day.  
- **Accommodation** forms nearly **50% of total spending**, followed by food and transport.  
- Spending distribution shows two clear segments — **budget vs premium travelers**.  
- Families spend about **1.5% more** on average, mostly on lodging and meals.

![Spending](assets/spending.png)

---

### 📊 Correlation & Drivers of Spending
- Strongest correlations:  
  - `Average_Spending_Accommodation_USD` ↔ `Average_Spending_Total_USD` (r = 0.79).  
  - `Transport` and `Food` also positively correlated with total spending.  
- OLS regression confirms **accommodation spending** as the main driver of total expenditure.  
- Family status and stay duration show weak influence after controlling for cost variables.

![Correlation](assets/correlation.png)

---

## 🏁 Conclusion & Recommendations

### Key Insights
- **Diverse & Balanced Tourism:** Visitors span all age groups and genders, from multiple continents.  
- **Purpose Mix:** Leisure and education are leading reasons to visit, followed by medical and business travel.  
- **Spending Drivers:** Accommodation costs dominate; families and long-stay guests offer upsell potential.  
- **Market Segments:** Distinct budget and premium traveler profiles exist.

### Strategic Recommendations
1. **Enhance Family Travel Packages** — bundled stays, meals, and leisure activities.  
2. **Differentiate Premium vs Budget Segments** — promote tailored experiences.  
3. **Promote Longer Stays** — incentives like “stay 7 nights, pay 6”.  
4. **Build Hotel Partnerships & Loyalty Programs** — leverage the highest-spend segment.  
5. **Encourage Non-Accommodation Spending** — cultural tours, dining, events.

---

## 🚀 Future Enhancements
- Add **seasonality or time-series** data for forecasting.  
- Use **clustering** to group tourists by behavioral profile.  
- Build an **interactive dashboard** (Plotly or Streamlit) for stakeholders.  
- Integrate **geospatial heatmaps** to visualize country-wise visitor flows.

---

## ⚙️ How to Run the Project

```bash
# Clone this repository
git clone https://github.com/<your-username>/uae-tourism-behavior-eda.git

# Navigate to the folder
cd uae-tourism-behavior-eda

# Install required dependencies
pip install -r requirements.txt

# Launch the notebook
jupyter notebook Notebook_UAE_tourism_behavior.ipynb

