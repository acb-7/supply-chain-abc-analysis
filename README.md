<div align="center">

# 📦 ABC Inventory Analysis & Product Segmentation

### Using Python for Supply Chain Analytics & Inventory Optimization

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-black?style=for-the-badge&logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-blue?style=for-the-badge&logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange?style=for-the-badge)
![Supply Chain](https://img.shields.io/badge/Domain-Supply%20Chain-success?style=for-the-badge)

---

**A Supply Chain Analytics project demonstrating how ABC Inventory Classification can optimize procurement, inventory control, and warehouse planning using Python.**

</div>

---

# 📖 Project Overview

Inventory managers often manage thousands of SKUs, but not every product contributes equally to business performance.

This project applies the **Pareto Principle (80/20 Rule)** to classify inventory into **A, B, and C categories**, allowing businesses to:

- Prioritize high-impact inventory
- Improve procurement decisions
- Reduce inventory carrying costs
- Focus inventory control efforts
- Support data-driven replenishment planning

---

# 🎯 Business Problem

Managing every SKU with the same level of attention leads to:

- Excess inventory
- Stockouts of critical products
- Poor procurement prioritization
- Higher warehouse costs
- Inefficient inventory planning

The objective of this project is to identify which products deserve the highest operational focus.

---

# 🛠️ Methodology

The workflow followed in this project is shown below.

```
Raw Transaction Data
        │
        ▼
Data Cleaning
        │
        ▼
Demand Aggregation
        │
        ▼
Pareto Analysis
        │
        ▼
ABC Classification
        │
        ▼
Coefficient of Variation
        │
        ▼
Inventory Segmentation
        │
        ▼
Business Insights
```

---

# 📊 Project Workflow

✔ Data Cleaning

✔ SKU Aggregation

✔ Annual Demand Calculation

✔ Pareto Analysis

✔ ABC Classification

✔ Coefficient of Variation (CV)

✔ Product Segmentation

✔ Data Visualization

---

# 📈 Visualizations

## 1️⃣ Pareto Analysis of SKU Demand

The Pareto chart illustrates how a relatively small percentage of SKUs contributes to the majority of total demand.

<p align="center">
<img src="images/pareto_chart.png" width="900">
</p>

### Business Insight

- Approximately **20% of SKUs contribute to around 63% of total demand.**
- Around **38% of SKUs account for nearly 80% of cumulative demand.**
- These products should receive the highest procurement and inventory management priority.

---

## 2️⃣ ABC Inventory Classification

Products are segmented according to their demand contribution and demand variability.

<p align="center">
<img src="images/abc_scatter.png" width="900">
</p>

### Business Insight

- 🔵 **A Items** → High demand, require strict inventory control
- 🔴 **B Items** → Moderate importance, periodic review
- 🟢 **C Items** → Low contribution, simpler replenishment policies

This segmentation helps optimize procurement effort while reducing inventory costs.

---

# 📌 Key Findings

✅ High-value SKUs were successfully identified using Pareto Analysis.

✅ ABC Classification enables focused procurement and inventory planning.

✅ Demand variability was measured using the Coefficient of Variation (CV), providing additional insight into inventory behavior.

✅ Inventory control policies can be differentiated based on product importance rather than treating every SKU equally.

---

# 💼 Business Applications

This project can be applied in:

- Supply Chain Analytics
- Inventory Optimization
- Procurement Planning
- Warehouse Management
- Manufacturing
- Distribution Centers
- Retail Inventory Control

---

# 🧠 Supply Chain Concepts Demonstrated

- ABC Analysis
- Pareto Principle (80/20 Rule)
- Inventory Segmentation
- SKU Prioritization
- Demand Analysis
- Procurement Analytics
- Inventory Control
- Coefficient of Variation
- Business Visualization

---

# 🖥️ Technologies Used

| Tool | Purpose |
|-------|----------|
| Python | Data Analysis |
| Pandas | Data Manipulation |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Jupyter Notebook | Development Environment |

---

# 📂 Repository Structure

```
Supply-Chain-ABC-Analysis/
│
├── README.md
├── ABC Analysis & Product Segmentation.ipynb
├── requirements.txt
│
├── images/
│   ├── pareto_chart.png
│   └── abc_scatter.png
│
├── data/
│   └── transactions.csv
│
└── LICENSE
```

---

# 🚀 Future Enhancements

- XYZ Analysis
- ABC-XYZ Matrix
- EOQ Model
- Safety Stock Calculation
- Reorder Point Optimization
- Inventory Dashboard (Power BI)
- Demand Forecasting
- Supplier Performance Dashboard

---

# 🎯 Skills Demonstrated

- Inventory Management
- Supply Chain Analytics
- Procurement Analytics
- Python Programming
- Data Cleaning
- Data Visualization
- Business Analysis
- Decision Support

---

# 👨‍💼 About Me

Mechanical Engineer transitioning into Supply Chain & Procurement with a strong interest in inventory optimization, procurement analytics, logistics, and data-driven decision-making.

I'm actively building projects that combine business understanding with analytical tools to solve real-world supply chain challenges.

Feel free to connect or provide feedback!

---

## ⭐ If you found this project useful, consider giving it a star!
