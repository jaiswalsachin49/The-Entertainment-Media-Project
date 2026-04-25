# Audio Profiling & Viral Track Characteristics

A comprehensive data analytics portfolio project answering the pivotal question: **"What makes a song go viral?"** This project uncovers the fundamental audio recipes behind the world's most popular streaming tracks.

![Tableau Dashboard Preview](dashboard/dashboard.png)

---

## Problem Statement and Stakeholder Context

The modern music industry processes thousands of new song uploads daily. Historically, finding a hit has relied on subjective "gut feelings." However, in the streaming era, record labels need objective, data-driven frameworks to guarantee a Return on Investment (ROI) on the tracks they distribute and promote.

* **Stakeholders:** A&R (Artists and Repertoire) Representatives, Music Producers, and Record Label Executives.
* **The Problem:** We need to structurally define what mathematical audio characteristics (e.g., danceability, energy, tempo) dictate whether a song will achieve a "viral" popularity score (80+) on global streaming charts.

---

## Dataset Source and Scope

* **Source:** Audio feature tracking dataset representing Spotify API data metrics.
* **Scope:** Analyzed over ~89,000 unique tracks across over 100 global micro-genres.
* **Key Variables Studied:** `popularity` (the Target variable), `danceability`, `energy`, `valence` (musical positiveness), `tempo`, `acousticness`, and `duration_ms`.

---

## Cleaning and Transformation Summary

A programmatic ETL/Cleaning pipeline was executed in Python (`notebook/entertainment_media_analysis.ipynb`) to ensure data hygiene before moving to Tableau:
1. **Schema Standardization:** Dropped indexing artifacts (e.g., `Unnamed: 0`) and unused metadata layers.
2. **Missing & Duplicate Handling:** Purged null-values safely to prevent skewed aggregations and systematically removed duplicate track uploads to ensure unique counting.
3. **Calculated Feature Engineering:** Converted raw milliseconds into readable `Duration (Minutes)` for easier executive dashboarding.
4. **Export:** Resulted in a pristine `cleaned_dataset.csv` acting as the sole source of truth for the Tableau environment.

---

## KPI Framework

To allow label executives to track macro trends at a glance, the following KPIs were established in the executive dashboard:
* **Total Tracks Analyzed:** Snapshot of the total analytical scope (~89k tracks).
* **Average Tempo (BPM):** ~122 BPM, establishing the baseline rhythm of the global market.
* **Average Track Length:** ~3.8 minutes, monitoring audience attention span thresholds.
* **Average Popularity by Genre:** To dynamically track which genre categories are outperforming others.

---

## 3-5 Key Insights

1. **The "Viral Formula" (Danceability clustering):** Scatter plot analysis proves that the vast majority of high-popularity (80+) hits share a very strict `danceability` score between **0.6 and 0.8**. Highly popular, non-danceable songs are statistically rare outliers.
2. **The Modern Pop Profile:** By filtering specifically for the Top 50 songs globally, a distinct audio recipe emerges: *High Energy, High Danceability, Moderate Valence, and almost zero Acousticness*. 
3. **Synthesizers Over Guitars:** The incredibly low acousticness in chart-topping songs indicates that modern streaming audiences heavily favor digital/synthesized production over organic acoustic instruments.
4. **Profitable Genre Dominance:** When adjusting for average popularity (rather than total volume of uploads), **Pop, K-Pop, and Hip-Hop** mathematically dominate the top tiers, proving them to be the safest bets for mainstream investment.

---

## Recommendations and Expected Impact

1. **A&R Scouting Targeting:** 
   * **Recommendation:** Label scouts should pass demo submissions through an audio analyzer. Tracks hitting the 0.6–0.8 `danceability` and 120ish BPM sweet spot should be prioritized for signing.
   * **Impact:** Removes subjectivity from the signing process, directly increasing the hit-rate of newly signed artists.
2. **Production/Studio Budgets:** 
   * **Recommendation:** Shift mainstream studio budgets towards electronic and synthesized production rather than funding large acoustic ensembles.
   * **Impact:** Better aligns the label's master recordings with the proven algorithmic desires of the streaming market, maximizing stream-count ROI.

---

## Tech Stack & Repository Structure

* **Language/Libraries:** Python 3 (Pandas, Numpy, Matplotlib, Seaborn, Scipy)
* **Visualization:** Tableau
* **Environment:** Jupyter Notebook

```text
The-Entertainment-Media-Project/
│
├── datasets/
│   ├── raw_datasets/            # Original uncleaned data (e.g., dataset.csv)
│   └── cleaned_dataset/         # Processed data, optimized for Tableau
│
├── notebook/
│   └── entertainment_media_analysis.ipynb  # ETL, EDA & Statistical Pipeline
│
├── dashboard/
│   └── dashboard.png            # Tableau dashboard screenshot
│
├── report/
│   └── Analysis_Report.md       # In-depth executive summary
│
└── Readme.md                    # Project documentation
```

### How to Run Locally
1. Clone the repository and navigate to the project directory.
2. Install prerequisite libraries: `pip install pandas numpy matplotlib seaborn scipy`
3. Open `notebook/entertainment_media_analysis.ipynb` via Jupyter Notebook.
4. Execute the cells to generate the finalized `cleaned_dataset.csv`.
5. Import the csv into Tableau to interact with the visualizations!
