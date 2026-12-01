<h1 align="center">Hi there 👋, I'm Nguyen Tien Dat</h1>
<h3 align="center">Data Science / Data Engineering Intern | Final-year IT (Data Science) Student @ HUIT</h3>

<p align="center">
  <a href="https://linkedin.com/in/ngtiendat2306"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:datnguyen23062005@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=flat&logo=gmail&logoColor=white"/></a>
  <img src="https://komarev.com/ghpvc/?username=Tienndat2306&label=Profile%20views&color=0e75b6&style=flat" alt="profile views"/>
</p>

---

### 🚀 About Me

- 🎓 Final-year **Information Technology (Data Science)** student at **Ho Chi Minh City University of Industry and Trade (HUIT)**, GPA **3.66 / 4.0**
- 🧠 Building **end-to-end machine learning pipelines** on large-scale data: EDA → leakage-safe feature engineering → model benchmarking → probability calibration → explainability
- 🏗️ Hands-on with **data engineering**: Medallion Lakehouse with PySpark and Airflow, ETL, data quality gates, and dimensional modeling
- 📊 Interested in **experimentation and statistics**: A/B testing, hypothesis testing, uplift modeling
- 🔎 Looking for a **Data Science Intern** or **Data Engineer Intern** position
- 📫 Reach me at **datnguyen23062005@gmail.com**

---

### 🛠️ Tech Stack

**Programming & Databases**
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![DuckDB](https://img.shields.io/badge/-DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black)
![NoSQL](https://img.shields.io/badge/-NoSQL-47A248?style=flat&logo=mongodb&logoColor=white)

**Data Science & ML**
![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/-XGBoost-006ACC?style=flat)
![LightGBM](https://img.shields.io/badge/-LightGBM-9ACD32?style=flat)
![Optuna](https://img.shields.io/badge/-Optuna-1F77B4?style=flat)
![SHAP](https://img.shields.io/badge/-SHAP-FF0051?style=flat)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/-Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)

**Statistics & Experimentation**
![SciPy](https://img.shields.io/badge/-SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![statsmodels](https://img.shields.io/badge/-statsmodels-4051B5?style=flat)
`Hypothesis Testing` `A/B Testing` `Power Analysis` `Uplift Modeling` `Probability Calibration`

**Big Data & Data Engineering**
![Spark](https://img.shields.io/badge/-Apache%20Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Airflow](https://img.shields.io/badge/-Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![Flink](https://img.shields.io/badge/-Flink-E6526F?style=flat&logo=apacheflink&logoColor=white)
![Parquet](https://img.shields.io/badge/-Parquet-50ABF1?style=flat&logo=apacheparquet&logoColor=white)
`Medallion Architecture` `ETL / ELT` `Data Quality Gates` `Dimensional Modeling`

**Visualization & BI**
![Power BI](https://img.shields.io/badge/-Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![ECharts](https://img.shields.io/badge/-ECharts-AA344D?style=flat&logo=apacheecharts&logoColor=white)
![Matplotlib](https://img.shields.io/badge/-Matplotlib-11557C?style=flat)
![Plotly](https://img.shields.io/badge/-Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)
![Excel](https://img.shields.io/badge/-Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)

**Tools**
![Git](https://img.shields.io/badge/-Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/-GitHub-181717?style=flat&logo=github&logoColor=white)
![Jupyter](https://img.shields.io/badge/-Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/-Flask-000000?style=flat&logo=flask&logoColor=white)

---

### 📌 Featured Projects

#### ✈️ [Flight Delay Prediction and Aircraft Gate Reassignment (Predict-then-Optimize)](https://github.com/Tienndat2306/aeolus-gate-optimization)
*Bachelor thesis, team of 3. My part: EDA, feature architecture, and prediction models.*
- EDA with **DuckDB** on the Aeolus dataset (NeurIPS 2025): **54.7M** U.S. flights (2016–2024) across 320 airports, joined with hourly Meteostat weather and stored as partitioned Parquet
- Designed a **61-feature**, 4-tier feature architecture with a T−2h prediction cutoff, a leakage audit, and a temporal Train/Val/Test split (2016–22 / 2023 / 2024)
- Benchmarked Logistic Regression, Random Forest, XGBoost, and Stacking on 5M rows (delay ≥15 min); Optuna-tuned XGBoost reached **0.659 ROC-AUC** on a 300K-flight 2024 holdout
- Calibrated probabilities with Isotonic Regression (**ECE 7.71% → 1.42%**) and explained them with TreeSHAP; the calibrated risk fed a team-built CP-SAT gate optimizer, validated on 1,500 Atlanta flights
- `Python` `DuckDB` `Parquet` `Scikit-learn` `XGBoost` `Optuna` `SHAP`

#### 🧪 [A/B Testing and Uplift Modeling on a Randomized Email Experiment](https://github.com/Tienndat2306/uplift-ab-testing-email)
Analysis of a randomized email marketing experiment (64,000 customers, Hillstrom MineThatData dataset) from data-quality checks to a targeting decision.
- Validated the experiment (sample-ratio-mismatch test, covariate balance) and estimated treatment effects with Holm-corrected tests and bootstrap confidence intervals: visit rate **+6.1 pp** (95% CI [5.5, 6.6])
- Built T- and S-learner uplift models (LightGBM) and simulated targeting policies under cost assumptions: selective targeting pays off only when the cost per email approaches break-even
- `Python` `SciPy` `statsmodels` `LightGBM`

#### 🏗️ [Sentiment Analysis of Online Product Reviews on Tiki and Lazada](https://github.com/Tienndat2306/Sentiment_Analysis_of_Online_Product_Reviews)
End-to-end Lakehouse and ML pipeline for Vietnamese e-commerce reviews.
- **Medallion (Bronze, Silver, Gold)** architecture with PySpark, processing **225,659** reviews stored as Parquet
- Silver ETL with Unicode normalization, deduplication, and automated **data quality gates**; Gold fact table and **5 data marts**, orchestrated by **2 Airflow DAGs**
- Labeled reviews with PhoBERT and Gemini (5,419 star-versus-text conflicts flagged); LinearSVC reached **92.33% accuracy** and **0.7845 Macro-F1**, benchmarked against Spark MLlib
- FastAPI and ECharts dashboard with 5 tabs and a live prediction API
- `Python` `PySpark` `Spark MLlib` `Airflow` `Parquet` `PhoBERT` `FastAPI`

#### 🕵️ [Deepfake Detection using EfficientNet-B4 + Transformer](https://github.com/Tienndat2306/Deepfake_Detection)
End-to-end deepfake video detection system combining EfficientNet-B4 with a Transformer temporal head.
- Unified corpus of **13,692 processed face images** from FaceForensics++, DFDC, and Celeb-DF
- MediaPipe BlazeFace face-cropping, multi-frame classification, focal loss training
- **0.977 validation ROC-AUC**, deployed as an interactive Flask web demo
- `Python` `PyTorch` `EfficientNet-B4` `Transformer` `Flask`

#### 📊 [Flight Delay Analytics and Prediction using Machine Learning](https://github.com/Tienndat2306/Flight_Delay_Analytics)
Predictive analytics pipeline on **3 million U.S. domestic flight records** (2019–2023).
- Data preparation, EDA, and clustering to uncover delay patterns across airlines, airports, and seasons
- Random Forest, XGBoost, and LightGBM models with SHAP-based interpretability
- Interactive **Power BI** dashboard for delay trends, airline and airport performance, and geographic visualization
- `Python` `Pandas` `Scikit-learn` `XGBoost` `LightGBM` `SHAP` `Power BI`

---

### 🎓 Education

**Ho Chi Minh City University of Industry and Trade (HUIT)**
Bachelor of Information Technology — Data Science | 2023 – 2027 | GPA 3.66 / 4.0

🏅 Excellent Academic Scholarship, Semester 2, 2024–2025 · 🗣️ English: TOEIC 825

---

### 📫 Let's Connect

- ✉️ [datnguyen23062005@gmail.com](mailto:datnguyen23062005@gmail.com)
- 💼 [linkedin.com/in/ngtiendat2306](https://linkedin.com/in/ngtiendat2306)
