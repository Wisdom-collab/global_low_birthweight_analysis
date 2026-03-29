# 🌍 Global Low Birthweight (LBW) Analysis Dashboard

This repository presents a **comprehensive analysis of global low birthweight trends** from 2000 to 2020, using estimates provided by UNICEF and WHO. The dashboard highlights regional variations, global trends, data reliability, and socio-economic disparities in LBW prevalence.

The project details can be found here:

[[Project details](https://docs.google.com/document/d/1PZeI1tRc_C4fvwQEj5pnM0QGOCNrR8lcHva1lYt1Wis/edit?tab=t.0)]

---

## 📌 Project Overview

Low birthweight (LBW), defined as **live births weighing less than 2,500 grams (5.51 pounds)**, is a critical indicator of maternal and newborn health. Babies with LBW face increased risk of morbidity, mortality, and long-term developmental challenges.

This project focuses on:

- **Global and regional LBW trends (2000–2020)**
- **Uncertainty and data reliability analysis**
- **Socioeconomic classification of LBW prevalence**
- **Interactive visualizations and insights for policymakers**

The aim is to provide a **single-view dashboard** for researchers, public health professionals, and policymakers to track LBW trends and identify high-priority regions.

---

## 📊 Dashboard Highlights

### **1. Key Metrics**

| Metric | Value |
|--------|-------|
| **Average LBW Range** | 2.60 |
| **Global LBW Estimate** | 15.43% |

> These values are dynamically calculated from the dataset and reflect global averages over the 2000–2020 period.

---

### **2. Global Trends (2000–2020)**

<img width="396" height="167" alt="Global trend chart" src="https://github.com/user-attachments/assets/5844128d-4d9d-465d-b377-cc756e810af2" />
  
*Figure 1: Line chart showing global LBW estimates and the average range (credible interval) over time.*

**Insights:**
- Global LBW rates **declined from ~16.6% in 2000 to ~14.7% in 2020**.
- The trend indicates slow but steady improvement, with notable reductions in high-burden regions.
- The **average range (credible interval)** shows **uncertainty in data**, narrowing slightly over time.

---

### **3. Degree of Uncertainty Across Regions**

<img width="383" height="160" alt="Degree of uncertainty chart" src="https://github.com/user-attachments/assets/1bfa13a1-b0fa-45d8-bc02-df54ef60bedc" />

*Figure 2: Line chart displaying the credible interval width (uncertainty) for major regions.*

**Insights:**
- **Africa and Asia** have the widest credible intervals, indicating **higher data uncertainty**.  
- **Europe and Oceania** show very narrow intervals, reflecting **high data reliability**.  
- Policymakers can focus **data collection improvements** in high-uncertainty regions.

---

### **4. Data Reliability Across Reporting Groups**

| Group | Average LBW Estimate (%) | Average Range (CI Width) |
|-------|-------------------------|--------------------------|
| Global | 15.43 | 2.27 |
| SDG Regions | 12.42 | 2.82 |
| UN Regions | 11.30 | 2.25 |
| UNICEF Programme Regions | 11.03 | 2.42 |
| UNICEF Reporting Regions | 12.14 | 2.46 |
| WB Income Groups O'22 | 12.94 | 2.15 |

*Table 1: Summary of LBW estimates and uncertainty by reporting group.*

**Insights:**
- **Global estimate** is slightly higher than subgroup averages due to inclusion of high-burden regions.  
- **WB income classification** shows consistent LBW reductions but still highlights **socioeconomic disparities**.

---

### **5. LBW by World Bank Income Classification**

<img width="393" height="187" alt="LBW by income classification" src="https://github.com/user-attachments/assets/89024166-74ad-4f14-b870-9305985e373f" />
  
*Figure 3: Horizontal bar chart showing LBW prevalence by World Bank income groups.*

**Insights:**
- **Low- and lower-middle income regions** have the **highest LBW prevalence**.  
- **High- and upper-middle income regions** show significantly lower rates.  
- Socioeconomic development and maternal care interventions are closely correlated with LBW reduction.

---

## 🔍 Key Insights & Recommendations

### **Global Insights**
1. **Global LBW rate** has decreased modestly over 20 years, but the **pace is insufficient** to meet SDG targets.
2. Regions with **higher LBW prevalence** (Southern Asia, Sub-Saharan Africa) require targeted **maternal and neonatal care programs**.
3. **Credible intervals** reveal data quality gaps — wider intervals indicate **uncertain or incomplete reporting**.

### **Policy Recommendations**
1. **Scale up maternal nutrition programs** in high-burden regions.  
2. **Strengthen antenatal and neonatal care services**, particularly in Sub-Saharan Africa and Southern Asia.  
3. **Improve data collection systems** where credible intervals are wide to enhance **decision-making reliability**.  
4. Use **low-LBW regions (Europe, Oceania)** as **best-practice benchmarks** for program design.  
5. **Integrate LBW monitoring** into SDG progress reports for targeted interventions.

---

### **Dashboard Preview**
![LBW Dashboard](https://github.com/user-attachments/assets/1dfc68f3-87e6-4b37-b121-06508e6417e7)


---

## 📂 Dataset & Resources

- **Dataset:** [[UNICEF/WHO LBW Estimates 2000–2020](https://drive.google.com/file/d/1xp8L7ZP4y2AzTnIGdHnE1BZtyde-iO99/view)]  

---

## 🛠 Tools Used

- **Power BI Desktop** for data cleaning, transformation (Power Query), and dashboard creation.  
- **DAX measures** to calculate:
  - Global LBW estimates
  - Credible intervals and CI widths
- **Power Query** for:
  - Unpivoting year columns
  - Standardizing region names and measures
  - Filling section headers down

---

## 📎 References

- UNICEF & WHO. *Low Birthweight Estimates, 2000–2020.*  
- World Bank. *Income Classification 2022.*  
- Sustainable Development Goals (SDG) Target 3.2

---

## 📬 Contact
**Wisdom Daberechukwu Nwachukwu**  
📧 ndwisdom96@gmail.com  
🔗 https://www.linkedin.com/in/wisdom-nwachukwu-651522228  

---

## ⭐ If you found this useful
Give this project a ⭐ and feel free to fork or contribute!

> 🚀 This dashboard provides **insights into LBW prevalence and uncertainty**, empowering global health researchers and policymakers to **target interventions where they are most needed**.
