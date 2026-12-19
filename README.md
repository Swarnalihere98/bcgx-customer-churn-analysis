# Customer Churn Analysis — BCGX Data Science Job Simulation

<img width="1123" height="796" alt="Completion_Certificate" src="https://github.com/user-attachments/assets/fa6f380f-c068-41a5-8598-d3c09818f18c" />


An end-to-end customer churn analysis completed as part of the **BCGX Data Science Job Simulation** on Forage (Nov–Dec 2026). The project walks through 

- problem framing
- exploratory data analysis
- feature engineering
- Random Forest modeling
- executive-level recommendations.

## Business Problem

Customer churn directly impacts recurring revenue. The goal of this analysis is to **identify the key drivers of churn**, **evaluate whether price sensitivity plays a significant role**, and **build a predictive model to flag at-risk customers** for targeted retention efforts.

## Workflow & Methodology
1. **Business Framing:** Defined the core churn problem, scoped key hypotheses, and identified essential client data required for investigation.
2. **EDA & Data Cleaning:** Explored distributions, missing values, and churn patterns across customer segments using Python (`Pandas`, `NumPy`) and data visualization (`Matplotlib`/`Seaborn`).
3. **Feature Engineering:** Created and transformed features to capture pricing dynamics, customer tenure, and usage behavior.

<img width="1189" height="806" alt="Feature_Engineering_Heatmap" src="https://github.com/user-attachments/assets/17602393-1fc9-48ec-8797-1cc678a47887" />


4. **Modeling & Evaluation:** Built, tuned, and evaluated a **Random Forest Classifier** to predict churn, optimizing around **recall (50%)** to better catch at-risk customers.
5. **Executive Summary:** Synthesized technical findings and model limitations into a concise set of actionable recommendations for non-technical stakeholders.

## Key Result

<img width="2688" height="1512" alt="Executive_Summary" src="https://github.com/user-attachments/assets/c9425c0b-1d5d-462c-8f88-af385229a1ed" />





- **Model:** Random Forest Classifier
- **Recall Rate:** 50% on predicting customer churn
- **Takeaway:** Net/gross margin on electricity, 12-month consumption, and power subscription margin emerged as the dominant drivers of churn—followed by active months, tenure, and months since the last contract update. Retention efforts should prioritize high-margin, high-consumption accounts approaching contract review milestones.

## Repository Structure
```text
├── 01_exploratory_data_analysis.ipynb
├── 02 - feature_engineering.ipynb
├── 03_Predictive_ Modelling.ipynb
├── 04_Executive_Summary.pdf
├── Completion_Certificate.png
└── README.md
