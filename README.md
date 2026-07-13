# 🎬 Netflix Movie Data Analysis

An exploratory data analysis of ~9,800 movie titles, uncovering genre popularity, rating patterns, and release-year trends through data cleaning, feature engineering, and visualization.

**Dataset: 9,827 titles | 19 genres | Fully cleaned, zero missing values or duplicates**

---

## 📌 Overview

This project explores a large movie metadata dataset to answer key questions about what makes content popular:
- Which genre appears most often on the platform?
- Which genres earn the highest audience ratings?
- What single movie stands out as most (and least) popular — and why?
- Which year saw the most releases in the dataset?

The analysis moves from raw, messy data through cleaning, feature engineering, and binning, into genre-level and time-based visual analysis.

---

## 📊 Dataset

- **Source:** Movie metadata dataset — 9,827 rows, 9 original columns
- **Key fields:** Title, Release_Date, Popularity, Vote_Count, Vote_Average, Genre, Overview, Original_Language, Poster_Url

---

## 🧹 Data Cleaning & Feature Engineering

- Verified the dataset had **no missing values and no duplicate rows** out of the box
- Converted `Release_Date` to datetime and extracted the **release year** for time-based analysis
- Dropped non-analytical columns (`Overview`, `Original_Language`, `Poster_Url`) to focus on structured, quantitative fields
- **Binned `Vote_Average`** into 4 interpretable categories (`not_popular`, `below_avg`, `average`, `popular`) using quartile-based cut points, making rating patterns easier to analyze and visualize than raw decimal scores
- **Split and exploded multi-genre entries** — since a single movie could list multiple genres, each was split into a list and exploded into one row per genre, ensuring accurate genre-level counts instead of undercounting multi-genre titles

---

## 📈 Analysis & Key Findings

### 1. What is the most frequent genre on the platform?

![Genre Distribution](images/genre_distribution.png)

**Drama is the most frequent genre**, appearing in more than **14%** of all titles across 19 genres — a clear signal of where the platform's content library is concentrated.

### 2. Which genres earn the highest audience ratings?

![Vote Average Distribution](images/vote_average_distribution.png)

**25.5% of the dataset falls into the "popular" rating tier** (6,520 rows), and **Drama again leads**, accounting for over **18.5%** of all popularly-rated movies — meaning Drama isn't just the most common genre, it's also disproportionately well-received.

### 3. Highest and lowest popularity titles

| | Title | Popularity Score | Genres |
|---|---|---|---|
| 🔺 Highest | **Spider-Man: No Way Home** | 5,083.95 | Action, Adventure, Science Fiction |
| 🔻 Lowest | **The United States vs. Billie Holiday** / **Threads** | 13.35 | Music, Drama, War, Sci-Fi, History |

The gap between the highest and lowest popularity scores is enormous (5,083.95 vs. 13.35) — showing just how disproportionately blockbuster franchise titles dominate attention compared to the long tail of the catalog.

### 4. Which year had the most releases?

![Release Year Distribution](images/release_year_distribution.png)

**2020 had the highest number of filmed movies** in the dataset, marking the peak release year.

---

## 🔑 Summary of Insights

- **Drama dominates** both in volume (most frequent genre) and in audience approval (highest share of popular ratings)
- **Blockbuster franchise content** (e.g., Spider-Man: No Way Home) drives massively outsized popularity compared to the median title
- **2020** stands out as the peak year for release volume in this dataset

---

## 🛠️ Tech Stack

- **Language:** Python
- **Data handling:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/mayankpanwar15376-tech/Netflix-Movie-Data-Analysis.git
cd Netflix-Movie-Data-Analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn

# Launch the notebook
jupyter notebook movie_data_analysis_netflix.ipynb
```

---

## 📁 Repository Structure

```
├── movie_data_analysis_netflix.ipynb   # Full analysis notebook
├── mymoviedb.csv                       # Dataset
├── images/                             # Chart exports used in this README
└── README.md
```

---

## 📈 Possible Next Steps

- Analyze genre trends over time (is Drama's dominance growing or shrinking year over year?)
- Build a simple recommender using genre and popularity features
- Correlate `Vote_Count` with `Popularity` to distinguish "critically rated" vs. "mainstream popular" titles

---

## 👤 Author

**Mayank Panwar**
[GitHub](https://github.com/mayankpanwar15376-tech) · [LinkedIn](https://www.linkedin.com/in/mayank-panwar-9a988725a)
