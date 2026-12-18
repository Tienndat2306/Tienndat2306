<h1 align="center">Nguyen Tien Dat</h1>
<p align="center">
  <strong>Data Science / Data Engineering Intern</strong><br>
  Final-year IT (Data Science) Student @ HUIT
</p>
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=3000&pause=2000&color=4B90DB&center=true&vCenter=true&width=520&lines=Building+reliable+data+pipelines;Developing+end-to-end+ML+systems;Turning+data+into+actionable+insights" alt="Building reliable data pipelines, developing ML systems, and turning data into insights" />
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/ngtiendat2306"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:datnguyen23062005@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://komarev.com/ghpvc/?username=Tienndat2306&label=Profile%20views&color=64748b&style=flat-square" alt="Profile views"/>
</p>
---
About Me
Final-year Information Technology (Data Science) student at Ho Chi Minh City University of Industry and Trade (HUIT).
Building end-to-end data pipelines with ingestion, ETL, orchestration, data quality checks, and dimensional modeling.
Developing machine learning systems from EDA and leakage-safe feature engineering to benchmarking, calibration, explainability, and deployment.
Interested in scalable data platforms, recommendation systems, applied ML, and statistical experimentation.
Open to Data Engineer Intern and Data Science Intern opportunities.
Featured Projects
<table>
  <tr>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/Tienndat2306/CineMatch">CineMatch: Self-Updating Movie &amp; TV Recommendation Platform</a></h3>
      <p><em>Personal project · Data Engineering &amp; Recommendation Systems</em></p>
      <ul>
        <li>Built daily and weekly Airflow pipelines ingesting TMDB, IMDb, and MovieLens into a Bronze/Silver/Gold PostgreSQL warehouse, with Pydantic validation, payload hashing, and quarantined invalid records.</li>
        <li>Modeled the warehouse with dbt: <strong>12 models, 22 data tests</strong>, an SCD Type 2 snapshot, and freshness checks; resumable backfills reached <strong>2,370 embedded titles</strong>.</li>
        <li>Served hybrid recommendations via pgvector HNSW search and item-based collaborative filtering, exposed through FastAPI, containerized with Docker Compose and tested in GitHub Actions CI.</li>
      </ul>
      <p><sub><strong>Stack:</strong> Python · Airflow · dbt · PostgreSQL · pgvector · FastAPI · Docker</sub></p>
      <p><a href="https://github.com/Tienndat2306/CineMatch"><img src="https://img.shields.io/badge/View%20repository-374151?style=flat-square&amp;logo=github&amp;logoColor=white" alt="View CineMatch repository"/></a></p>
    </td>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/Tienndat2306/Sentiment_Analysis_of_Online_Product_Reviews">Sentiment Analysis of Online Product Reviews on Tiki and Lazada</a></h3>
      <p><em>Personal project · Lakehouse &amp; NLP</em></p>
      <ul>
        <li>Built a PySpark and Delta Lake Medallion Lakehouse processing <strong>225,659</strong> Vietnamese e-commerce reviews; implemented normalization, deduplication, and data quality gates.</li>
        <li>Created a Gold fact table and <strong>5 data marts</strong>, with <strong>2 Airflow DAGs</strong> defined. Used Delta Lake MERGE, time travel, schema evolution, and Z-ORDER optimization.</li>
        <li>Flagged <strong>5,419</strong> star-versus-text conflicts with PhoBERT and Gemini; LinearSVC reached <strong>92.33% accuracy</strong> and 0.7845 Macro-F1. Delivered a FastAPI/ECharts dashboard, prediction API, tests, and CI.</li>
      </ul>
      <p><sub><strong>Stack:</strong> Python · PySpark · Delta Lake · Airflow · Scikit-learn · PhoBERT · FastAPI · Docker</sub></p>
      <p><a href="https://github.com/Tienndat2306/Sentiment_Analysis_of_Online_Product_Reviews"><img src="https://img.shields.io/badge/View%20repository-374151?style=flat-square&amp;logo=github&amp;logoColor=white" alt="View Sentiment_Analysis_of_Online_Product_Reviews repository"/></a></p>
    </td>
  </tr>
  <tr>
    <td valign="top" colspan="2">
      <h3><a href="https://github.com/Tienndat2306/aeolus-gate-optimization">Flight Delay Prediction &amp; Aircraft Gate Reassignment (Predict-then-Optimize)</a></h3>
      <p><em>Bachelor thesis · Team of 3 · My scope: EDA, feature architecture &amp; prediction models</em></p>
      <ul>
        <li>Analyzed <strong>54.7M</strong> U.S. flights (2016–2024) across 320 airports from Aeolus (NeurIPS 2025) using DuckDB; joined hourly Meteostat weather and stored partitioned Parquet.</li>
        <li>Designed a <strong>61-feature</strong>, four-tier architecture with a T−2h cutoff, leakage audit, and temporal train/validation/test split (2016–22 / 2023 / 2024).</li>
        <li>Benchmarked Logistic Regression, Random Forest, XGBoost, and Stacking on 5M rows (delay ≥15 min); Optuna-tuned XGBoost achieved <strong>0.659 ROC-AUC</strong> on a 300K-flight 2024 holdout.</li>
        <li>Isotonic Regression improved ECE from <strong>7.71% to 1.42%</strong>; explained predictions via TreeSHAP and fed calibrated risk into the team-built CP-SAT optimizer, validated on 1,500 Atlanta flights.</li>
      </ul>
      <p><sub><strong>Stack:</strong> Python · DuckDB · Parquet · Scikit-learn · XGBoost · Optuna · SHAP</sub></p>
      <p><a href="https://github.com/Tienndat2306/aeolus-gate-optimization"><img src="https://img.shields.io/badge/View%20repository-374151?style=flat-square&amp;logo=github&amp;logoColor=white" alt="View aeolus-gate-optimization repository"/></a></p>
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/Tienndat2306/Deepfake_Detection">Deepfake Detection using EfficientNet-B4 + Transformer</a></h3>
      <p><em>Personal project · Computer Vision</em></p>
      <ul>
        <li>Unified <strong>13,692 processed face images</strong> from FaceForensics++, DFDC, and Celeb-DF.</li>
        <li>Implemented MediaPipe BlazeFace cropping, multi-frame classification, focal loss, and a Transformer temporal head.</li>
        <li>Achieved <strong>0.977 validation ROC-AUC</strong>; deployed as a Flask web demo.</li>
      </ul>
      <p><sub><strong>Stack:</strong> Python · PyTorch · EfficientNet-B4 · Transformer · Flask</sub></p>
      <p><a href="https://github.com/Tienndat2306/Deepfake_Detection"><img src="https://img.shields.io/badge/View%20repository-374151?style=flat-square&amp;logo=github&amp;logoColor=white" alt="View Deepfake_Detection repository"/></a></p>
    </td>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/Tienndat2306/Flight_Delay_Analytics">Flight Delay Analytics and Prediction using Machine Learning</a></h3>
      <p><em>Personal project · Predictive Analytics &amp; BI</em></p>
      <ul>
        <li>Analyzed <strong>3 million</strong> U.S. domestic flight records (2019–2023) using data preparation, EDA, and clustering.</li>
        <li>Built Random Forest, XGBoost, and LightGBM models with SHAP-based interpretation.</li>
        <li>Created an interactive Power BI dashboard for delay trends, airline/airport performance, and geography.</li>
      </ul>
      <p><sub><strong>Stack:</strong> Python · Pandas · Scikit-learn · XGBoost · LightGBM · SHAP · Power BI</sub></p>
      <p><a href="https://github.com/Tienndat2306/Flight_Delay_Analytics"><img src="https://img.shields.io/badge/View%20repository-374151?style=flat-square&amp;logo=github&amp;logoColor=white" alt="View Flight_Delay_Analytics repository"/></a></p>
    </td>
  </tr>
</table>
Tech Stack
Programming & Databases
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4B5563?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![NoSQL](https://img.shields.io/badge/NoSQL-47A248?style=flat-square&logo=mongodb&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square)
Data Engineering
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Flink](https://img.shields.io/badge/Flink-E6526F?style=flat-square&logo=apacheflink&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-003366?style=flat-square)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Parquet](https://img.shields.io/badge/Parquet-50ABF1?style=flat-square&logo=apacheparquet&logoColor=white)
![PyArrow](https://img.shields.io/badge/PyArrow-4B5563?style=flat-square)
Data Science & ML
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-006ACC?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-4B5563?style=flat-square)
![Optuna](https://img.shields.io/badge/Optuna-1F77B4?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-4B5563?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
Statistics & Experimentation
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat-square)
Visualization & BI
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![ECharts](https://img.shields.io/badge/ECharts-AA344D?style=flat-square&logo=apacheecharts&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
Development & MLOps
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-4B5563?style=flat-square&logo=flask&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
---
GitHub Activity
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=Tienndat2306&amp;theme=github-dark&amp;hide_border=true&amp;area=true"/>
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=Tienndat2306&amp;theme=github-light&amp;hide_border=true&amp;area=true" alt="GitHub contribution activity graph" width="100%"/>
  </picture>
</p>
<!-- The snake images are generated by .github/workflows/snake.yml. -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Tienndat2306/Tienndat2306/output/github-contribution-grid-snake-dark.svg"/>
    <img src="https://raw.githubusercontent.com/Tienndat2306/Tienndat2306/output/github-contribution-grid-snake.svg" alt="Animated snake eating GitHub contribution squares" width="100%"/>
  </picture>
</p>
---
Education
Ho Chi Minh City University of Industry and Trade (HUIT)  
Bachelor of Information Technology — Data Science | 2023–2027  
GPA: 3.66 / 4.0 · TOEIC: 825  
Excellent Academic Scholarship — Semester 2, 2024–2025
Let's Connect
Email: datnguyen23062005@gmail.com
LinkedIn: linkedin.com/in/ngtiendat2306
