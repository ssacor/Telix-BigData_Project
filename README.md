# CCS3309 Big Data Group Project
## Telecommunication Network Quality & Coverage Analytics

**A Big Data + Machine Learning project that analyzes real telecommunication network performance data across Sri Lanka and predicts the network coverage quality for any location.**

- **Course:** CCS3309 — Big Data (Group Project, 12 weeks, 3 members)
- **Team:** Shalitha Sachithra (Leader), Buddhisha Wijerathne, Omaya Nayagara
- **Technologies:** Python, PySpark, Hive, Streamlit
- **Dataset:** Ookla Speedtest Open Data (Q3 2026, Sri Lanka — 17,796 tiles)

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
4. **Send a merge request to `development`** when your code is ready to be shared.
5. **`main` is protected** — only the leader merges final, approved work into `main`.

### Quick git commands for your branch

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/CCS3309_BigData_Project.git
cd CCS3309_BigData_Project

# 2. Checkout your member branch
git checkout shalitha        # or buddhisha / omaya

# 3. Make your changes, then save them
git add notebooks/data_analysis.ipynb
git commit -m "Added dataset loading and exploration"
git push origin shalitha
```

> **Tip:** Use a clear commit message that says **what you did**. Examples: *"Added dataset loading and EDA"*, *"Saved dataset as Hive table"*, *"Added speed prediction model"*.

---

## 📖 About This Project

This project builds a **Big Data + Machine Learning pipeline** that analyzes real telecommunication network performance data and predicts the **network coverage quality** (Good / Fair / Poor) for any location in Sri Lanka.

**What it does:**
- Loads and stores a real network-performance dataset.
- Trains **Machine Learning models** to predict download speed and classify coverage quality.
- Builds an **interactive Streamlit dashboard** where a user can pick a location and get an instant predicted network quality.

**Why this project:**
- It solves a **real-world problem** that telecom operators face.
- It demonstrates **Big Data technologies** (distributed storage and processing) and **Machine Learning**.
- It is **visual and demo-able** — great for presentations and portfolios.

## 🗂️ Repository Structure

```
CCS3309_BigData_Project/
├── app/                      # Streamlit interactive dashboard (our demo)
├── dataset/                  # Our dataset files (Ookla CSV + original zip)
├── models/                   # Saved trained ML models
├── notebooks/                # Jupyter notebooks (EDA, modeling)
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
| **`dataset/`** | `sri_lanka_ookla_mobile_2026Q3.csv`, the original Ookla zip, and dataset info |
| **`models/`** | Saved trained ML models (e.g., speed prediction, classification) |
| **`notebooks/`** | Jupyter notebooks for EDA, feature engineering, and modeling |
| **`source_code/`** | Python scripts: data loading, pipeline, models, utilities |
| **`results/`** | Model metrics, evaluation results, and visualizations |
| **`presentation/`** | Progress and final presentation slides |
| **`proposal/`** | The project proposal |
| **`report/`** | The final technical report |

## 🛠️ Technologies & Tools

| Technology | Role in the Project |
|---|---|
| **Python** | Main programming language |
| **PySpark** | Big Data processing + Machine Learning (core engine) |
| **Hive** | Big Data storage and SQL-style queries (core storage) |
| **Streamlit** | The interactive dashboard (our demo) |
| **Jupyter Notebooks** | Data exploration and modeling |
| **Folium / Plotly** | Coverage maps and visualizations |
| **Git & GitHub** | Version control and code hosting |

## 📊 The Dataset

- **Source:** Ookla Speedtest Open Data (AWS Open Data)
- **Period:** Q3 2026 (quarter starting 2026-07-01), **mobile (cellular) tiles**
- **Area:** Sri Lanka — **17,796 tiles**
- **License:** CC BY-NC-SA 4.0 (free for academic use with attribution)

**Fields:** `quadkey`, `avg_d_kbps` (download speed), `avg_u_kbps` (upload speed), `avg_lat_ms` (latency), `tests`, `devices`, `lon`, `lat`.

**Coverage classes:** **Good (≥ 40 Mbps)** 🟢 · **Fair (10–40 Mbps)** 🟠 · **Poor (< 10 Mbps)** 🔴

**Citation (required in the report):**
> Speedtest by Ookla Global Fixed and Mobile Network Performance Maps, Q3 2026. Provided by Ookla, accessed 2026-12-03 from https://registry.opendata.aws/speedtest-global-performance.

## 🤖 The Machine Learning Tasks

We build **two core models** (two models are enough) with **PySpark MLlib**:

1. **Speed Prediction (Regression)** — predicts the download speed at a location. Models: Random Forest / XGBoost. Measured by RMSE and R².
2. **Coverage Classification (Good / Fair / Poor)** — classifies a location's coverage. Models: Logistic Regression / Random Forest. Measured by accuracy.

**Optional bonus task:**
3. **Hotspot Clustering (K-Means)** — finds coverage clusters and dead zones. Do this only if we finish the core tasks early.

## 🖥️ The Interactive Dashboard (Streamlit)

**Location:** `app/` folder — a **Streamlit** app (e.g., `app/coverage_dashboard.py`).

We use **Streamlit** (not HTML/CSS/JavaScript) for our interactive dashboard. Streamlit lets us build the demo entirely in **Python**, which is simple and works well with our ML models.

**What the dashboard does:**
- **Color-coded coverage map** of Sri Lanka (green = Good, amber = Fair, red = Poor).
- **Select a location** (or click on the map) to get an instant **predicted download speed** and **coverage class**.
- **Adjust the k slider** to retrain the model live.
- **Preset cities**: Colombo, Negombo, Kandy, Jaffna, Anuradhapura, Galle, Matara, Trincomalee, Kurunegala, Badulla.
- **Model metrics** (MAE, R², accuracy) shown on the screen.

**How to run it:**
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
3. **Load the dataset** from `dataset/sri_lanka_ookla_mobile_2026Q3.csv`.
4. **Follow the project guide** step by step (see the related guides below).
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

Our project guides (can be added to the repo for reference):

- **Project Guide** — full details of the project (`CCS3309_Project_Guide_Idea3.pdf`)
- **Team Work Guide** — step-by-step work guide for our team (`CCS3309_Team_Work_Guide_Idea3.pdf`)
- **Big Data Technologies Guide** — simple explanations of all Big Data tools (`CCS3309_BigData_Technologies_Guide.pdf`)
- **Proposal** — the project proposal (`CCS3309_Proposal_Idea3.pdf`)

## ⚠️ Important Rules

1. **Cite the dataset** (Ookla) in the report — required by academic integrity rules.
2. **Never fabricate results** — always use real metrics (RMSE, R², accuracy).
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

**Made by our team:** Shalitha Sachithra (Leader) · Buddhisha Wijerathne · Omaya Nayagara
