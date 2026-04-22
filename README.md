# 📊 Material Consumption Forecast Analysis

## 🌐 Overview
This project analyzes material consumption data to evaluate forecast accuracy and identify risks related to stockouts and overstock.

Data was ingested into Google BigQuery, where an enriched analytical view was created to calculate error metrics and enable deeper analysis across materials, categories, and time.

⚠️ Note: This project was developed based on a fictional business scenario for analytical purposes.

---

## 🛠️ Tech Stack
- ☁️ Google BigQuery (data storage & transformation)
- 🧠 SQL (data modeling & analytics)
- 📊 Looker Studio (dashboard & visualization)

---

## 📊 Dashboard
[![Dashboard View](material_consumption_forecast_logo.png)](https://datastudio.google.com/s/vqtY1ljDX7Y)

🔗 Click on the image above or access it directly via the link: 
[https://datastudio.google.com/s/vqtY1ljDX7Y](https://datastudio.google.com/s/vqtY1ljDX7Y)

---

## 📥 Data Source
- Source: CSV dataset manually uploaded to BigQuery
- Raw table: `material_consumo_raw`

---

## 🔄 Data Modeling

An enriched analytical view was created in BigQuery to support downstream analysis:

`material_consumo_enriched`

### Key transformations:
- Extraction of **year and month**
- Calculation of:
  - Absolute error
  - Percentage error
- Classification of forecast deviation:
  - Small deviation
  - Medium deviation
  - Large deviation
- Aggregations using window functions:
  - Total consumption per material (monthly)
  - Total consumption per family
  - Total consumption per category

---

## 🧠 SQL Logic

```sql
-- Absolute error between forecast and actual
ABS(qtd_realizada - qtd_prevista) AS absolute_error,

-- Percentage error
SAFE_DIVIDE(qtd_realizada - qtd_prevista, qtd_prevista) AS percentage_error
```

---

## 📈 Key Insights
- Forecast accuracy has a direct impact on business outcomes, with significant deviation observed (see presentation, page 3)
- Stockout risk and overstock are both driven by forecast errors
- Smooth demand items show higher average error, while erratic items are more volatile (page 6)
- 10 materials concentrate a large share of financial impact (~R$235M annually) (page 7)
- Forecast bias detected: actual demand exceeds forecast in 11 out of 12 months (page 9)
- Strong seasonality effect, especially in peak months like June and July (page 10)

---

## 📊 Analytical Approach
- Time-based analysis (monthly)
- Analysis segmented by:
    - Material
    - Material family
    - Demand category (Smooth vs Erratic)
- KPI:
    - MAPE (Mean Absolute Percentage Error)

---

## 💡 Business Impact
- Forecast errors lead to:
    - Stockouts → lost sales
    - Overstock → tied-up capital
    - Replanning → operational inefficiency

---

## 🚀 Recommendations
- Apply differentiated forecasting strategies for Smooth vs Erratic demand
- Investigate root causes for top-impact materials
- Implement seasonality adjustments in forecasting models

---

## 📄 Business Presentation

This project includes a business-oriented analysis with strategic insights:

📥 See presentation: [Analytics Engineer Case](./presentation_en.pdf)

---

## 🔮 Next Steps
- Improve forecasting models
- Automate monitoring through dashboards
- Implement alerting for high deviation scenarios