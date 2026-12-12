# Global Blood Biomarker & Preventive Health Statistical Modeling (R)

## Business & Healthcare Question
**Can preventive health platforms and supplement brands rely on macro-regional health averages to segment markets, or do population-level aggregates mask patient-level biomarker risk?**

Analyzing **2.28 million+ aggregated blood test panels** across **130 country-month cohorts in Europe, North America, and South America (2025–2026)**, this project evaluates:
1. **Regional Health Baseline:** Whether composite population health scores (`avg_health_score`) differ significantly across global geographic regions.
2. **Geographic Morbidity Shifts:** How cardiovascular risk, metabolic syndrome, and Vitamin D deficiency burdens diverge across continents.
3. **Macro-Predictive Validity:** Whether country-month biomarker averages linearly predict population health scores or commercial preventive supplement demand.

---

## Tools & Methodology (R)
* **Data Wrangling (`tidyverse` — `dplyr`, `tidyr`):** Cleaned and structured 130 country-month diagnostic cohorts across 49 clinical, demographic, and commercial engagement metrics.
* **Hypothesis Testing (`stats::aov`):** Executed One-Way ANOVA ($\alpha = 0.05$) to test mean differences in `avg_health_score` across global regions.
* **Multiple Linear Regression (`stats::lm`):**
  * **Model 1 (Health Score Drivers):** Regressed `avg_health_score` against clinical risk indicators (`avg_cardiovascular_risk_score`, `avg_metabolic_risk_score`, `avg_nutrient_score`, and `biomarker_abnormal_rate`).
  * **Model 2 (Commercial Supplement Drivers):** Regressed regional supplement request rates against micronutrient deficiency prevalence (`condition_vitamin_d_deficiency_pct`, `condition_vitamin_b12_deficiency_pct`, and `condition_anemia_pct`).
* **Visualization (`ggplot2`):** Built comparative bar and linear regression plots contrasting uniform composite scores against sharp underlying morbidity shifts.

---

## Key Analytical Findings
* **Uniform Composite Scores Mask Sharp Regional Morbidity Shifts:** One-Way ANOVA confirmed no statistically significant difference in regional `Mean_Health_Score` (**71.04 – 72.24**; $F = 1.644, p = 0.197$). However, underlying disease burdens diverged sharply by geography:
  * **North America** recorded the highest cardiovascular risk (**45.8%**) and metabolic syndrome (**31.2%**) prevalence.
  * **Europe** exhibited the highest Vitamin D deficiency (**27.9%**, compared to **19.0%** in North America and **16.9%** in South America).
* **Weak Macro-Level Explanatory Power (Ecological Fallacy):**
  * **Health Score Model:** Country-month clinical risk averages explained almost none of the variance in composite health scores ($R^2 = 0.036, \text{Adjusted } R^2 = 0.005, p = 0.335$), with `avg_nutrient_score` showing a near-flat linear slope against `avg_health_score`.
  * **Supplement Demand Model:** Commercial supplement request rates remained uniformly high (**38.7% – 39.8%**) regardless of regional deficiency prevalence ($R^2 = 0.002, \text{Adjusted } R^2 = -0.022, p = 0.967$).

---

## Strategic & Commercial Recommendations
1. **Region-Tailored Clinical Campaigns:** Preventive health messaging should prioritize **cardio-metabolic screening** in North America and **Vitamin D supplementation programs** in Europe rather than applying a uniform global campaign.
2. **Patient-Level Biomarker Trigger Segmentation:** Because macro-regional averages obscure individual patient variance, diagnostic platforms should deploy **individual biomarker threshold triggers** (e.g., automated supplement or nutrition prompts when a patient's Vitamin D or LDL falls out of reference range) rather than macro-regional segmentation.

---

## Visualizations
![Regional Health Score](r_chart1_regional_health_score.png)
![Nutrient Score vs Health Score Regression](r_chart2_nutrient_vs_health_lm.png)
![Regional Disease Burden Comparison](r_chart3_regional_disease_burden.png)
