Project Name: E-Commerce User Churn Prediction & Retention Strategy

Dataset Source: [UCI Online Retail II] (https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)

1. Business Problem (业务背景):

针对某非订阅制电商平台（UCI Online Retail 数据集），解决用户流失定义模糊及高价值用户流失难预测的问题。

目标：构建流失预警模型，并输出针对性的用户挽留策略。

2. Tech Stack (技术栈):

Data Warehouse: SQLite, Python Pandas (ETL)

Feature Engineering: SQL (Window Functions, RFM Analysis, Cohort filtering)

Modeling: XGBoost, Logistic Regression

Interpretation: SHAP Values

3. Key Methodology (核心方法):

Time-Window Splitting: 严格构建“观察期”与“表现期”，防止未来数据泄露 (Data Leakage)。

Advanced Features: 构建了“平均购买周期 (Avg Gap)”与“退货率 (Return Rate)”特征，解决了传统 RFM 模型无法衡量用户满意度的缺陷。

Explainable AI: 使用 SHAP 归因分析，发现“长周期未复购”是流失的首要因子。
<img width="741" height="343" alt="0ec09985-a9d8-43f8-a60b-c2f654f34682" src="https://github.com/user-attachments/assets/8cc45f4b-d344-4f5f-9a66-05c9a156ea98" />

4. Results & Strategy (成果与策略):

模型 AUC 达到 0.82。

策略落地： 将用户划分为“高价值高风险”、“低价值高风险”等四象限，并针对性输出了差异化运营方案。
