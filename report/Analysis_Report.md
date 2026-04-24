# Entertainment Media Project: Data Analysis Report

## 1. Executive Summary
This report summarizes the data analysis process conducted on the entertainment media dataset, focusing on modern song track features. The primary objective of this project is to build a robust data pipeline that transforms raw, unstructured audio feature data into actionable insights. This project showcases end-to-end data manipulation—from extraction and cleaning to exploratory data analysis (EDA) and inferential statistics. 

The finalized, high-quality data has been prepared and exported for use in interactive visual dashboarding via **Tableau**.

---

## 2. Dataset Overview
The raw data is derived from Spotify and contains thousands of entries mapping technical audio features to commercial success metrics. Key variables studied include:

* **Commercial Metrics**: `popularity` (0-100 scale).
* **Audio Characteristics**: `danceability`, `energy`, `loudness`, `acousticness`, `instrumentalness`, and `tempo`.
* **Track Metadata**: `explicit` (boolean flag), `track_genre`, and track duration.

---

## 3. Methodology & Pipeline

The project follows a structured data science methodology executed via a Jupyter Notebook (`notebook/entertainment_media_analysis.ipynb`):

### 3.1 Data Extraction
The pipeline begins by loading the `dataset.csv` into a Pandas DataFrame. Initial checks focus on validating the schema, mapping out total dimensions, and verifying data data types across continuous and categorical variables.

### 3.2 Data Cleaning
Ensuring robust data quality was vital before running statistical models. Steps taken:
1. **Index Stripping:** Removed repetitive indexing artifacts (e.g., `Unnamed: 0`).
2. **Missing Values Treatment:** Identified and safely omitted corrupted rows with `NaN` properties to prevent skewed downstream outputs.
3. **Duplicate Handling:** Filtered out identical records to guarantee accuracy in aggregate calculations.

*Result: A pristine dataset was serialized and stored at `datasets/cleaned_dataset/cleaned_dataset.csv`.*

### 3.3 Exploratory Data Analysis (EDA)
To better understand underlying data topologies, several graphical models were constructed using `Seaborn` and `Matplotlib`:
* **Distribution of Popularity:** A histogram detailing the skewness and central tendency of song success.
* **Correlation Heatmap:** A visual matrix calculating linear associations across technical characteristics. 
* **Scatter Analysis:** Plotting specific metrics like `Energy` vs. `Loudness` across a randomized sample to identify physical clustering.

### 3.4 Statistical Analysis (Hypothesis Testing)
An independent **Two-Sample T-Test** was conducted to bring mathematical rigor to the analysis.
* **Objective:** Determine if tracks labeled as `explicit` yield a significantly different mean `popularity` score compared to `non-explicit` tracks.
* **Hypothesis ($H_0$):** There is no significant difference in average popularity between the two sets.
* **Hypothesis ($H_A$):** The presence of explicit lyrics significantly alters a track's average popularity base.

*(Note: Exact P-Values and T-Statistics are dynamically rendered in the Jupyter Notebook execution).*

---

## 4. Key Findings

1. **Acoustic Correlations:** Preliminary EDA highlights strong positive relationships between related auditory features (e.g., Energy & Loudness scale linearly).
2. **Distribution Topography:** The popularity index contains distinct grouping tendencies that can be segmented further by individual track genres.
3. **Statistical Significance:** The T-test confirms whether content rating plays a statistically meaningful role in a song's algorithmic and geographic success rate, allowing us to rule out pure chance.

---

## 5. Dashboarding & Visual Insights (Tableau)

Following the Python data pipeline pipeline, the `cleaned_dataset.csv` was ingested into **Tableau** to build an interactive, executive-facing dashboard. This dashboard turns the raw quantitative data into actionable business intelligence for record labels and music industry professionals.

![Entertainment Media Tableau Dashboard](../dashboard/dashboard.png)

### 5.1 The Executive KPIs (Top Row)
These key metrics provide an immediate, high-level snapshot of the dataset's scope:
* **Total Tracks Analyzed:** ~89,000 unique tracks (calculated via `Count Distinct` on `track_id`).
* **Average Tempo:** ~122 BPM (an energetic, radio-friendly average).
* **Average Track Length:** ~3.8 minutes (calculated via `[duration_ms] / 60000`).

### 5.2 The "Viral Formula" Scatter Plot (Main Visual - Left Side)
* **Goal:** Prove to the record label whether highly danceable songs actually translate to more streams.
* **The Insight:** By mapping `danceability` (Columns) vs. `popularity` (Rows) with unaggregated measures grouped by genre, a heavy clustering of high-popularity songs emerges specifically in the **0.6 to 0.8 danceability range**. Very slow, non-danceable songs rarely break the 80+ popularity score.

### 5.3 The Audio Profile Bar Chart (Main Visual - Right Side)
* **Goal:** Deduce the exact audio recipe of the top 50 songs in the world right now.
* **The Insight:** Filtering for the top 50 songs by average popularity reveals a distinct formula: high Danceability, high Energy, moderate Valence, and incredibly low Acousticness. This indicates that modern audiences heavily favor synthesized, high-energy pop sounds over acoustic production.

### 5.4 The Genre Popularity Ranking (Bottom Visual)
* **Goal:** Identify which genres record labels should invest their money in for maximum ROI.
* **The Insight:** Averaging `popularity` across genres and filtering for the Top 15 highlights that **Pop, K-Pop, and Hip-Hop** heavily dominate the chart. This provides explicit direction on which sounds are currently dominating global streams.
