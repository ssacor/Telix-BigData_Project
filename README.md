# CCS3309 Big Data Group Project
## Telecommunication Network Quality & Coverage Analytics

**A Big Data + Machine Learning project that analyzes real telecommunication network performance data across Sri Lanka and predicts next-quarter download speeds and speed categories for measured locations.**

- **Course:** CCS3309 — Big Data (Group Project, 12 weeks, 3 members)
- **Technologies:** Python, PySpark, Hive, Parquet, Shapely, Streamlit
- **Dataset:** Ookla Speedtest Open Data (2019 Q1 – 2026 Q3, Sri Lanka — 771,347 quarterly tile records)


**Team Members**

| Name | Student ID | Role |
|---|---|---|
| Shalitha Sachithra | CIT-24-01-0084 | Leader |
| Buddhisha Wijerathne | CIT-24-01-0118 | Member |
| Omaya Nayagara | CIT-24-01-0373 | Member |

> **Start here:** The **Branch Structure** below is the most important part. Read it first so everyone knows where to work and how to save their work.

---

## 🌿 Branch Structure (Read This First)

Our repository has **one `main` branch and four working branches** (three for our members and one for common code).

| Branch | Type | Purpose | Used By |
|---|---|---|---|
| **`main`** | Final / production | The final, approved version of the project. Protected — **do not push directly to it**. | Everyone (final merge only) |
| **`shalitha`** | Member branch | Shalitha's personal work branch. | Shalitha Sachithra (Leader) |
| **`buddhisha`** | Member branch | Buddhisha's personal work branch. | Buddhisha Wijerathne |
| **`omaya`** | Member branch | Omaya's personal work branch. | Omaya Nayagara |
| **`development`** | Common code branch | Shared code that all members use together (common pipeline, shared functions, merged member work). | All members |

### How the branches work together

```
  shalitha ─┐
  buddhisha ├──▶  development  ──▶  main (final, approved)
  omaya ───┘
```

- **Work on your own member branch first** (`shalitha`, `buddhisha`, or `omaya`).
- **Common code goes to `development`** — shared functions, the main pipeline, and merged member work that everyone uses.
- **`main` is the final version** — we merge into `main` only after the work is checked and approved. **Never push directly to `main`.**

### Branch Rules (Important)

1. **Always work on your own member branch** — never work directly on `main` or `development`.
2. **Commit with your own GitHub account** — do not commit for another member.
3. **Push your member branch often** so your work is saved and your teammates can see it.
4. **Open a pull request to `development`** when your code is ready to be shared.
5. **`main` is protected** — only the leader merges final, approved work into `main`.

### Quick git commands for your branch

```bash
# 1. Clone the repository
git clone https://github.com/ssacor/Telix-BigData_Project.git
cd Telix-BigData_Project

# 2. Checkout your member branch
git checkout shalitha        # or buddhisha / omaya

# 3. Make your changes, then save them
git add notebooks/data_analysis.ipynb
git commit -m "Added dataset loading and exploration"
git push origin shalitha
```

---

## 📖 About This Project

This project builds a **Big Data + Machine Learning pipeline** that analyzes real telecommunication network performance data and predicts the **next-quarter download speed and speed category** (Low / Medium / High) for measured locations in Sri Lanka.

**What it does (planned pipeline):**
- Processes the original Ookla dataset in batches using PySpark, extracts Sri Lankan records, and stores them in partitioned Parquet and Hive tables.
- Uses Spark SQL for analysis and compares data processing methods and storage formats.
- Trains **Machine Learning models** to predict next-quarter download speed and classify speed categories.
- Builds an **interactive Streamlit dashboard** to show measured network performance, predictions and areas for investigation.

**Why this project:**
- It solves a **real-world problem** that telecom operators face.
- It demonstrates **Big Data technologies** (batch processing and partitioned storage) and **Machine Learning**.
- It is **visual and demo-able** — great for presentations and portfolios.

## 🗂️ Repository Structure

```
Telix-BigData_Project/
├── app/                      # Streamlit interactive dashboard (our demo)
├── dataset/                  # Dataset information and download link
├── models/                   # Saved trained ML models (planned)
├── notebooks/                # Jupyter notebooks (extraction, EDA, modeling)
├── presentation/             # Progress + final presentation slides
├── proposal/                 # Project proposal (Deliverable 01)
├── report/                   # Final technical report
├── results/                  # Results, metrics, and visualizations
├── source_code/              # Python source code (pipeline, models, utilities)
├── .gitignore                # Git ignore rules
├── requirements.txt          # Python package requirements
└── README.md                 # This file
```

**What goes in each folder:**

| Folder | What it contains |
|---|---|
| **`app/`** | Our **Streamlit dashboard** — the interactive demo app |
| **`dataset/`** | [Dataset information and download link](dataset/README.md) for CSV, partitioned Parquet and source files |
| **`models/`** | Saved trained ML models when available (speed prediction, classification) |
| **`notebooks/`** | Jupyter notebooks for data extraction, EDA, feature engineering, and modeling |
| **`source_code/`** | Python scripts: data loading, pipeline, models, utilities |
| **`results/`** | Model metrics, evaluation results, and visualizations |
| **`presentation/`** | Progress and final presentation slides |
| **`proposal/`** | The project proposal |
| **`report/`** | The final technical report |

## 🛠️ Technologies & Tools

| Technology | Role in the Project |
|---|---|
| **Python / Shapely** | Main programming language and geographic boundary filtering |
| **PySpark / Spark SQL / MLlib** | Big Data processing, SQL analysis and Machine Learning (core engine) |
| **Hive / Parquet** | Hive tables over partitioned Parquet files for storage and queries |
| **Streamlit** | The interactive dashboard (our demo) |
| **Google Colab / Jupyter Notebooks** | Data extraction, exploration and modeling |
| **Folium / Plotly** | Coverage maps and visualizations |
| **Git & GitHub** | Version control and code hosting |

## 📊 The Dataset

- **Source:** Ookla Speedtest Open Data (AWS Open Data)
- **Period:** 2019 Q1 – 2026 Q3 (31 quarters), **mobile and fixed broadband tiles**
- **Original dataset:** 301,440,856 records across 62 Parquet files (15.68 GB)
- **Area:** Sri Lanka — **771,347 quarterly tile records** (414,129 fixed; 357,218 mobile)
- **License:** CC BY-NC-SA 4.0 (with attribution, non-commercial use and share-alike conditions)
- **Download:** [Dataset information and download link](dataset/README.md)

**Fields:** `quadkey`, `avg_d_kbps` (download speed), `avg_u_kbps` (upload speed), `avg_lat_ms` (latency), `tests`, `devices`, `lon`, `lat`, `network_type`, `year`, `quarter`.

**Data preparation:** Tile centres within the [geoBoundaries Sri Lanka boundary](https://www.geoboundaries.org/api/current/gbOpen/LKA/ADM0/) were selected using PySpark and Shapely. All 62 batches were processed, with no duplicate records or missing values in the saved dataset. Hive integration, benchmarking, analysis, ML and the dashboard are the next project stages.

**Speed categories:** **High** 🟢 · **Medium** 🟠 · **Low** 🔴 (thresholds defined using training data only, separately for each network type). Coverage refers to locations with available measurements, not signal strength or confirmed service availability. Areas without measurements are unassessed.

**Citation (required in the report):**
> Speedtest by Ookla Global Fixed and Mobile Network Performance Maps, 2019 Q1 – 2026 Q3. Provided by Ookla, accessed 2026-12-23 from https://registry.opendata.aws/speedtest-global-performance. CC BY-NC-SA 4.0.

## 🤖 The Machine Learning Tasks

We plan **two core tasks** with **PySpark MLlib**, using mobile and fixed broadband data separately:

1. **Speed Prediction (Regression)** — predicts next-quarter download speed. Models: Linear Regression / Random Forest. Measured by MAE, RMSE and R².
2. **Speed Classification (Low / Medium / High)** — predicts the next-quarter speed category. Models: Logistic Regression / Random Forest. Measured by accuracy and macro F1-score.

Use the latest observed speed or category as a baseline. The 103,207 usable consecutive-quarter pairs have at least 5 tests and 2 devices in both quarters. Split by target quarter: training through 2024, validation in 2025, and testing in 2026. Fit preprocessing and speed thresholds on training data only.

**Additional analysis:**
3. **Areas for investigation** — identify repeated low speeds and insufficient measurements. Compare the historical ranking with latest-speed ranking using the same number of selected areas, and evaluate future low-speed outcomes.

**Optional bonus tasks:**
4. **Gradient-Boosted Trees / XGBoost** — compare an additional regression model if suitable.
5. **Hotspot Clustering (K-Means)** — find geographical groups with similar network performance. Do these only if we finish the core tasks early.

## 🖥️ The Interactive Dashboard (Streamlit)

**Location:** `app/` folder — a **Streamlit** app (e.g., `app/coverage_dashboard.py`).

We will use **Streamlit** (not HTML/CSS/JavaScript) for our interactive dashboard. Streamlit lets us build the demo entirely in **Python**, which is simple and works well with our planned ML models.

**What the dashboard will do:**
- **Color-coded speed map** of Sri Lanka (green = High, amber = Medium, red = Low; unassessed locations marked separately).
- **Select a measured location** and network type to view its data and next-quarter prediction where available.
- **Quarterly trends** in download speed, upload speed, latency and test counts.
- **Areas for investigation** with repeated low speeds or insufficient measurements.
- **Optional k slider** to rerun clustering live if the K-Means feature is implemented.
- **Model metrics** (MAE, RMSE, R², accuracy and macro F1-score) shown on the screen.

**How to run it (once the dashboard is implemented):**
```bash
# 1. Install all required packages
pip install -r requirements.txt

# 2. Start the Streamlit dashboard
streamlit run app/coverage_dashboard.py
```
Then open the local address in your browser (Streamlit shows it automatically).

## 🚀 How to Get Started

1. **Clone** the repository and checkout your member branch (see the branch commands above).
2. **Install** the required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. **Download the dataset** from [dataset/README.md](dataset/README.md).
4. **Run the extraction notebook** if you need to reproduce the dataset: open [01_Ookla_PySpark_Extraction.ipynb](notebooks/01_Ookla_PySpark_Extraction.ipynb) in Google Colab and place `source_manifest.csv` and `geoboundaries_LKA_ADM0.geojson` in the `TELIX` folder in My Drive. Run the cells in order.
5. **Commit and push** your work to your member branch.

## 📅 Project Timeline (12 Weeks)

| Phase | Weeks | Main Work |
|---|---|---|
| 1 — Setup & Approval | 1–4 | Group formation, proposal, lecturer approval |
| 2 — Data & Storage | 5–6 | Load data, store in Hive, EDA, features |
| 3 — ML Models | 7 | Train speed prediction + classification models |
| 4 — Demo & Results | 8–9 | Progress presentation, Streamlit dashboard, maps |
| 5 — Final Results | 10 | Testing, evaluation, visualizations |
| 6 — Report & Presentation | 11–12 | Final report + final presentation |

## 🤝 How We Work Together

- **We all do all the jobs together** — every member works on every part of the project.
- **Meet regularly** to share progress and solve problems together.
- **Everyone commits their own work** with their own GitHub account.
- **All three members contribute** to the proposal, code, report, and presentation.

## 📁 Related Guides

Our project guides (can be added to the repo for reference; the finalized proposal takes priority over older planning guides):

- **Proposal** — the finalized project proposal in the [proposal folder](proposal/)

## ⚠️ Important Rules

1. **Cite the dataset** (Ookla) in the report — required by academic integrity rules.
2. **Never fabricate results** — always use measured processing performance and real model metrics (MAE, RMSE, R², accuracy, macro F1-score).
3. **Do not push directly to `main`** — it is the final, protected branch.
4. **Commit with your own account** — never commit for another member.
5. **All members contribute** to every deliverable.

## 🔗 Useful Links

- Ookla Open Data: https://registry.opendata.aws/speedtest-global-performance
- Apache Spark: https://spark.apache.org/
- Apache Hive: https://hive.apache.org/
- Spark MLlib: https://spark.apache.org/docs/latest/ml-guide.html
- Streamlit: https://streamlit.io/

---

**Made by our team:** Shalitha Sachithra (Leader)    Buddhisha Wijerathne    Omaya Nayagara
