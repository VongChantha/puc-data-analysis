# YouTube Data Analytics Project (2020–2026)

## Goal
End-to-end Data Analytics project analyzing **1.07M+ YouTube trending video rows (2020–2026)** across 4 countries (`US`, `GB`, `CA`, `IN`) and **18,408 labeled YouTube comments** from Kaggle — all cleanly inside one self-contained Jupyter Notebook.

## Key Findings
- **Views vs. Engagement:** **Entertainment (176.4B views)** and **Music (144.3B views)** lead in total views, while **Comedy (7.07%)**, **Education (5.71%)**, and **Science & Tech (5.23%)** lead in median engagement rate. **Sports** has the lowest engagement (**1.84%**).
- **Virality ≠ Engagement:** Correlation between views and engagement rate is near zero (`r = 0.058`).
- **Country Speed:** **India (`IN`)** trends **2× faster** (**2.56 median days**) than `US` (5.34), `GB` (5.33), and `CA` (5.15).
- **Titles & Timing:** Videos with **emojis in titles** earn **5.63% median engagement vs. 3.97% without** (**+42% lift**). Best upload time is **17:00–20:00 UTC**.
- **Comment Sentiment:** NLTK VADER achieved **70.9% accuracy** vs. ground-truth labels across **17,839 cleaned comments**.

## Data Sources (Kaggle)
- **Trending Videos (2020–2026):** https://www.kaggle.com/datasets/rsrishav/youtube-trending-video-dataset
- **Labeled Comments:** https://www.kaggle.com/datasets/atifaliak/youtube-comments-dataset

## Project Structure
```text
youtube_analytics_project/
├── data/
│   ├── raw/            # Raw Kaggle CSVs + category JSON
│   └── processed/      # Exported clean CSV, JSON & SQLite DB (youtube_analytics.db)
├── notebooks/
│   └── YouTube_Analytics_End_to_End.ipynb   # Complete self-contained project notebook
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run
1. Install packages: `pip install -r requirements.txt`
2. Open `notebooks/YouTube_Analytics_End_to_End.ipynb` in VS Code and click **Run All**.
