# 🎬 Movie Recommendation System

A Python recommendation system that suggests movies based on patterns in user ratings. The project implements **user-based collaborative filtering** using **cosine similarity**, then evaluates top-10 recommendations using held-out MovieLens ratings.

This is a **notebook-based, data/algorithm-focused project** — no web frontend is required.

## Highlights

- Explores and preprocesses **100,836 ratings** from **610 users** and **9,742 movies**.
- Builds a **user–movie rating matrix** and measures **98.30% sparsity**.
- Uses cosine similarity to find users with similar rating patterns.
- Predicts movie ratings with a **similarity-weighted average** of neighbors' ratings.
- Excludes movies the target user already rated and requires a minimum of **three neighbor ratings** for each recommendation.
- Evaluates recommendations using **Precision@10, Recall@10, and F1@10**.
- Compares **5, 10, 20, and 30 nearest neighbors** on a validation set.

## Technologies

**Python · Pandas · NumPy · Scikit-learn · Jupyter Notebook**

## How the recommender works

1. **Load MovieLens data:** Read `movies.csv` and `ratings.csv`.
2. **Prepare ratings:** Create a user–movie matrix; missing entries mean a movie was not rated.
3. **Find similar users:** Fill missing entries with zero **for the cosine-similarity calculation only**, then calculate pairwise user similarity.
4. **Select neighbors:** Choose the most similar users, excluding the target user.
5. **Score unseen movies:** Compute similarity-weighted average ratings, using only neighbors who actually rated each movie.
6. **Rank recommendations:** Require at least three neighbor ratings, sort by predicted score, and display movie titles and genres.

> **Note:** Zero-filled missing entries represent *unobserved ratings*, not zero-star opinions. This is a simple baseline approach, with limitations discussed below.

## Dataset

The project uses the **MovieLens Latest Small** dataset, provided by GroupLens Research.

| Statistic | Value |
| --- | ---: |
| Movies in `movies.csv` | 9,742 |
| Ratings in `ratings.csv` | 100,836 |
| Users | 610 |
| Rating scale | 0.5–5.0 stars |
| Mean observed rating | 3.50 stars |
| User–movie matrix sparsity | 98.30% |

Dataset source: [GroupLens MovieLens Latest Datasets](https://grouplens.org/datasets/movielens/latest/).

## Model evaluation

Ratings are split with `random_state=42`:

| Split | Share | Ratings | Purpose |
| --- | ---: | ---: | --- |
| Development training | 64% | 64,534 | Build the model during tuning |
| Validation | 16% | 16,134 | Compare neighbor counts |
| Test | 20% | 20,168 | Explore performance of the selected configuration |

A movie is considered **relevant** when the user rated it **4.0 stars or higher** in the held-out data.

### Validation: selecting a neighbor count

Average metrics over **100 sampled eligible validation users**:

| Neighbors | Precision@10 | Recall@10 | F1@10 |
| ---: | ---: | ---: | ---: |
| 5 | **9.30%** | 10.95% | 7.72% |
| **10** | 8.80% | **13.01%** | **7.90%** |
| 20 | 6.60% | 11.06% | 6.36% |
| 30 | 4.10% | 5.66% | 4.05% |

**10 neighbors** was selected based on the highest average validation F1@10. Its advantage over five neighbors was small.

### Validation Performance Visualization

![Validation Performance](images/validation_performance.png)

### Exploratory test comparison

The model was rebuilt using the full **80% training split**. The same **99 users** were compared under both neighbor settings:

| Neighbors | Precision@10 | Recall@10 | F1@10 |
| ---: | ---: | ---: | ---: |
| 5 (baseline) | **16.16%** | **12.54%** | **11.12%** |
| **10 (validation-selected)** | 12.73% | 12.03% | 9.75% |

The five-neighbor baseline performed better in this exploratory test comparison, even though ten neighbors had slightly higher validation F1. The project retains **10 neighbors as the validation-selected setting**, rather than re-tuning against test results.

### Exploratory Test Performance Visualization

![Test Performance Comparison](images/test_performance_comparison.png)

## Project structure

```text
Movie-Recommendation-System/
├── data/
│   ├── movies.csv
│   └── ratings.csv
├── notebooks/
│   └── recommender.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

## Getting started

1. Clone the repository:

   ```powershell
   git clone https://github.com/karolgonzalezmartin/Movie-Recommendation-System.git
   cd Movie-Recommendation-System
   ```

2. Create and activate a Python virtual environment (Windows PowerShell):

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. Install the dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

4. Open `notebooks/recommender.ipynb` in **VS Code**, select the `.venv` Jupyter kernel, and choose **Restart & Run All**.

   The notebook loads `../data/movies.csv` and `../data/ratings.csv` relative to the `notebooks/` directory. If those paths fail, check the notebook's working directory.

The notebook contains the complete exploration, recommendation functions, validation experiments, and evaluation.

## Limitations and next steps

- **Sparse observations:** Unknown movie preferences are not the same as negative feedback. In this offline evaluation, recommendations without matching relevant held-out ratings count as non-hits.
- **Simplified similarity:** Zero-filled cosine similarity is a baseline and is sensitive to rating overlap and rating habits.
- **Exploratory test results:** Test-set performance was inspected during development, so these figures are **not an independent untouched benchmark**.
- **Sampled users:** Reported multi-user metrics are from sampled evaluation users, not all 610 users.
- **Future experiments:** Compare with popularity and item-based baselines, try alternative similarity/ranking methods, and strengthen evaluation with more rigorous holdout procedures.

## Dataset acknowledgement and use

Data are provided by **GroupLens Research at the University of Minnesota**. This project is not endorsed by GroupLens or the University of Minnesota. The included MovieLens data are redistributed subject to the [original MovieLens Latest Small usage conditions](https://files.grouplens.org/datasets/movielens/ml-latest-small-README.html), including attribution and restrictions on commercial use.

**Dataset citation:** Harper, F. M., & Konstan, J. A. (2015). *The MovieLens Datasets: History and Context.* ACM Transactions on Interactive Intelligent Systems, 5(4). https://doi.org/10.1145/2827872
