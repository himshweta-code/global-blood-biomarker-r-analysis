# Global Blood Biomarker & Preventive Health Statistical Modeling (R)

## Business & Healthcare Objective
Preventive diagnostics and nutraceutical platforms rely on population biomarker trends to tailor regional health interventions and commercial product recommendations. Analyzing **2.28 million+ aggregated blood test panels** across **130 country-month cohorts in Europe, North America, and South America (2025–2026)**, this project evaluates:
1. Whether overall population health scores differ significantly across global regions.
2. How cardiovascular, metabolic syndrome, and Vitamin D deficiency burdens shift geographically.
3. Whether macro-level biomarker averages linearly predict population health scores or preventive supplement recommendation demand.

## Tools & Methodology (R)
* **`tidyverse` (`dplyr`, `tidyr`):** Wrangled and aggregated 130 country-month diagnostic cohorts across 49 clinical, demographic, and commercial engagement variables.
* **Statistical Modeling (`stats::aov`, `stats::lm`):**
  * Conducted **One-Way ANOVA** to test regional variance in `avg_health_score`.
  * Built **Multiple Linear Regression** models evaluating clinical drivers (`avg_cardiovascular_risk_score`, `avg_metabolic_risk_score`, `avg_nutrient_score`, `biomarker_abnormal_rate`) of population health scores, as well as micronutrient deficiency drivers (`condition_vitamin_d_deficiency_pct`, `condition_vitamin_b12_deficiency_pct`, `condition_anemia_pct`) of commercial supplement requests.
* **`ggplot2`:** Created publication-grade comparative visualizations highlighting geographic shifts in cardio-metabolic vs. micronutrient burdens.

## Key Analytical Findings
* **Geographic Divergence in Clinical Morbidity:** While regional `Mean_Health_Score` remained statistically uniform (**71.04 – 72.24**; One-Way ANOVA $F = 1.644, p = 0.197$), underlying clinical risk profiles shifted sharply by geography:
  * **North America** recorded the highest cardiovascular (**45.8%**) and metabolic syndrome (**31.2%**) prevalence.
  * **Europe** exhibited the highest Vitamin D deficiency (**27.9%**, compared to **19.0%** in North America and **16.9%** in South America).
* **Macro-Aggregation Limitation (Ecological Fallacy):** Multiple linear regression across country-month macro averages yielded low explanatory power ($R^2 = 0.036, \text{Adjusted } R^2 = 0.005, p = 0.335$), and commercial supplement demand remained uniformly high (**38.7% – 39.8%**) regardless of regional deficiency rates ($R^2 = 0.002, p = 0.967$).

## Strategic & Commercial Recommendations
1. **Region-Tailored Clinical Messaging:** Preventive health campaigns should prioritize **cardio-metabolic risk screening** in North America and **Vitamin D supplementation programs** in Europe rather than applying a uniform global template.
2. **Patient-Level Trigger Segmentation:** Because macro regional averages obscure individual patient risk variance, diagnostic platforms should deploy **individual biomarker threshold triggers** (e.g., automated supplement/nutrition prompts when a patient's Vitamin D or LDL falls out of range) rather than macro-regional targeting.

## Visualizations
![Regional Health Score](r_chart1_regional_health_score.png)
![Nutrient Score vs Health Score Regression](r_chart2_nutrient_vs_health_lm.png)
![Regional Disease Burden Comparison](r_chart3_regional_disease_burden.png)
