# The Entertainment Media Project 

A comprehensive data analytics project answering the pivotal question: **"What makes a song go viral?"**

This project demonstrates a full end-to-end data pipeline, navigating from raw data extraction and intensive cleaning in **Python** (Pandas) to sophisticated visual insight generation in **Tableau**. It is built specifically to provide actionable, data-driven intelligence for record labels and music industry professionals.

![Tableau Dashboard Preview](dashboard/dashboard.png)

---

## Project Objectives
1. **Data Engineering:** Build a programmatic pipeline to extract, transform, and clean raw audio feature data.
2. **Exploratory Analytics (EDA):** Identify distributions, statistical anomalies, and correlations between technical audio features (like Energy, Danceability, and Acousticness).
3. **Statistical Modeling:** Perform Hypothesis Testing (Two-Sample T-Tests) to bring mathematical rigor to assumptions about explicit lyrics and geographical success.
4. **Business Intelligence:** Develop an interactive Tableau dashboard offering high-level KPIs and drill-down capabilities for genre-specific trends.

---

## Tech Stack & Tools
* **Language:** Python 3
* **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`
* **Environment:** Jupyter Notebook
* **Data Visualization / BI:** Tableau

---

## Project Structure
```text
The-Entertainment-Media-Project/
│
├── datasets/
│   ├── raw_datasets/            # Original uncleaned data (e.g., dataset.csv)
│   └── cleaned_dataset/         # Processed data, optimized for Tableau
│
├── notebook/
│   └── entertainment_media_analysis.ipynb  # The core Python data pipeline
│
├── dashboard/
│   └── dashboard.png            # High-res export of the final Tableau dashboard
│
├── report/
│   └── Analysis_Report.md       # In-depth executive summary & methodology breakdown
│
└── Readme.md                    # Project documentation
```

---

## Key Executive Insights
Using the finalized `cleaned_dataset.csv` imported into Tableau, several key truths about modern hit music were uncovered:
* **The "Viral Formula":** The vast majority of top-tier songs share a very strict `danceability` score between **0.6 and 0.8**. If a song cannot be danced to, it mathematically struggles to break an 80+ popularity score.
* **The Audio Profile:** The Top 50 global songs right now follow a distinct recipe: *High Energy, High Danceability, Moderate Valence (happiness), and almost zero Acousticness*. Synthesizers heavily outperform acoustic instruments in modern chart rankings.
* **Profitable Genres:** If a label is looking to maximize ROI, the data objectively points to **Pop, K-Pop, and Hip-Hop** as the most consistently dominant and scalable genres for streaming.

*(Read the complete methodology and statistical findings in the [Analysis Report](report/Analysis_Report.md))*

---

## How to Run Locally

1. **Install prerequisite libraries:**
   ```bash
   pip install pandas numpy matplotlib seaborn scipy
   ```
2. **Run the Notebook:**
   ```bash
   cd notebook
   jupyter notebook entertainment_media_analysis.ipynb
   ```
3. **Analyze the Final Dashboard:**
   The output `cleaned_dataset.csv` can be imported directly into Tableau to recreate or expand upon the dynamic dashboard.
