# 🎬 Movies & TV Shows Analytics Dashboard

An end-to-end Power BI business intelligence solution that transforms raw, messy cinematic metadata into structured, actionable insights. This project models financial performance, viewership trends, audience sentiment, and cast analytics across over 7 interconnected datasets.

---

## 📌 Project Overview

The entertainment industry generates massive volumes of content metadata, financial metrics, and user reviews. This project serves as a comprehensive data pipeline and visualization ecosystem designed to answer critical business questions:

* Which genres yield the highest **Return on Investment (ROI)** despite lower budgets?
* How does audience sentiment correlate with box office revenue versus critical acclaim?
* What structural patterns drive the longevity of high-rated TV series?

---

## 🗂️ Data Architecture & Schema

The project ingests **7 core datasets** containing comprehensive metadata for films, television series, reviews, and industry professionals.

### The 7 Datasets

1. `Movies`: Core metadata (budgets, revenues, genres) uniquely identified by `tmdb_id`.
2. `TV_Shows`: Television ecosystem tracking (seasons, episodes, network data) via `tmdb_id`.
3. `People`: Industry professional directory (demographics, popularity, credits) via `tmdb_id`.
4. `Movie_Reviews`: Granular text and numerical user reviews mapped back to films.
5. `TV_Reviews`: Granular text and numerical user reviews mapped back to shows.
6. `Orphan_Movies` & `Orphan_TV`: Supplementary reference datasets tracking recommended/similar media missing from the primary tables.

### The Data Model (Star/Snowflake Schema)

To optimize performance and enable time-intelligence calculations, a specialized **Date Table** was engineered. The relationship architecture is explicitly designed to handle complex filter contexts:

```text
       [ DateTable ]
             │
      ┌──────┴──────┐
(Active)         (Inactive)
      ▼             ▼
  [Movies]      [TV_Shows]
      ▲             ▲
  (*:1)         (*:1)
      │             │
[Movie_Reviews] [TV_Reviews]

[People] -------- (Standalone Lookup via DAX String Matching)
[Orphan Tables] -- (Standalone Reference Tables)

```

> ⚠️ **Architectural Note:** The `People` table is maintained as a standalone lookup because cast and director records are stored as comma-separated values. Joining them directly would violate first normal form (1NF) and degrade performance; hence, relationships are evaluated dynamically via DAX.

---

## ⚙️ Pipeline Stages & Engineering Detail

### Phase 1: Advanced ETL & Data Sanitization (Power Query)

Data normalization was executed strictly within Power Query prior to data loading to ensure a thin, performance-optimized model.

* **Strict Typing & Deduplication:** Enforced absolute column validation types across dates, currencies, and unique keys (`tmdb_id`), followed by exact-match deduplication.
* **Smart Null Isolation:** Financial blanks were preserved as structural nulls rather than zeroed out to prevent skewing average ROI metrics, while text fields were normalized with placeholder data (`"Unknown"`).
* **Feature Engineering:** * Extracted `primary_genre` utilizing conditional string delimiters.
* Segmented movie runtimes into logical categorical buckets (`Short`, `Standard`, `Long`, `Epic`).
* Dynamically calculated TV series lifespans (`years_on_air`) using duration logic.



### Phase 2: DAX Measure Engineering

Over 20 production-grade DAX measures were written, organized cleanly inside a dedicated `_Measures` table. Key formulas leverage advanced filtering and time-intelligence:

* **Year-over-Year (YoY) Growth:**
```dax
YoY Movie Growth = 
VAR CurrentYear = CALCULATE([Total Movies], YEAR(Movies[release_date]) = YEAR(TODAY()))
VAR PriorYear = CALCULATE([Total Movies], YEAR(Movies[release_date]) = YEAR(TODAY()) - 1)
RETURN DIVIDE(CurrentYear - PriorYear, PriorYear, 0)

```


* **Dynamic Sentiment Aggregations:**
```dax
Positive Reviews % (Movies) = 
DIVIDE(
    COUNTROWS(FILTER(Movie_Reviews, Movie_Reviews[sentiment] = "Positive")),
    COUNTROWS(FILTER(Movie_Reviews, Movie_Reviews[sentiment] <> "No Rating")),
    0
)

```



---

## 📊 Dashboard Architecture & Insights

The finalized report features a professional **Dark/Cinematic UI** theme designed for maximum visual contrast and immediate scannability. It is divided into 5 specialized reporting horizons:

### 1. Executive Overview 🏠

* **Target Audience:** C-Suite & Strategic Decision Makers.
* **Key Visuals:** High-level KPI cards, Content distribution over time (Line Chart), Genre split analysis (Clustered Bar).
* **Strategic Value:** High-level summary showing the current state of the entire content catalog.

### 2. Movie Deep Dive 🎬

* **Target Audience:** Content Acquisition & Finance Teams.
* **Key Visuals:** Budget vs. Revenue Scatterplot (ROI Spread), Top 10 Earners, Runtime Distribution (Donut Chart).
* **Strategic Value:** Uncovers whether longer runtime correlates with higher profit margins and isolates optimal genre sweet-spots.

### 3. TV Show Deep Dive 📺

* **Target Audience:** Programming Directors & Showrunners.
* **Key Visuals:** Status Breakdown (Ended vs Returning), Average Seasons by Genre, Network Popularity Index.
* **Strategic Value:** Highlights content retention health and identifies shelf-life trends across platforms.

### 4. Ratings & Reviews Analysis ⭐

* **Target Audience:** Product Management & Marketing Teams.
* **Key Visuals:** Review Sentiment Splits, Correlation matrix of TMDB Score vs. Raw User Sentiment.
* **Strategic Value:** Flags discrepancies where audience reviews diverge sharply from traditional studio rating metrics.

### 5. People & Cast Insights 👥

* **Target Audience:** Talent Agencies & Casting Directors.
* **Key Visuals:** Department Demographics, Global Talent Birthplace Map, Actor/Director Popularity Tracking.

---

## 🏎️ Performance Optimization Suite

To ensure sub-second visual rendering speeds, the following optimizations were baked in:

1. **Disabled Auto Date/Time:** Swapped Microsoft’s background date tables for a highly optimized, explicit custom date model.
2. **Column Pruning:** Removed redundant streaming telemetry markers (`watch_tr_*`, etc.), shaving data model size down significantly.
3. **Measure Dependency:** Replaced calculated columns with dynamic on-demand DAX calculations to protect the RAM footprint.

---

## 🚀 How to Experience the Dashboard

1. Clone this repository to your local directory.
2. Download and install [Power BI Desktop](https://powerbi.microsoft.com/).
3. Open the file: `FinalProject_[YourIndexNumber].pbix`
4. Use the dynamic **Bookmark Navigation Pane** at the top of the interface to seamlessly cycle through the analytical viewpoints.

---

### 🛠️ Technology Stack

* **Engine:** Power BI Desktop (May 2026 Build)
* **ETL:** M Code (Power Query Engine)
* **Modeling Language:** DAX (Data Analysis Expressions)

---

*Developed as a high-fidelity business intelligence case study.*
