# AI DJ — Vibe-Based Music Recommendation System

**Course:** ITAI 1371 — Introduction to Machine Learning  
**Institution:** Houston City College

## Project Overview

AI DJ is a machine learning project that recommends songs based on audio characteristics such as energy, danceability, valence, and tempo.

The project analyzes 50,683 songs and compares four classification algorithms: Random Forest, Logistic Regression, Decision Tree, and K-Nearest Neighbors.

## Results

| Model | Test Accuracy |
|---|---:|
| Random Forest | 100% |
| Decision Tree | 100% |
| Logistic Regression | 87.58% |
| K-Nearest Neighbors | 70.67% |

Random Forest was selected to generate recommendations, which were also ranked using a custom vibe score.

**Important limitation:** The preference labels were simulated using predefined audio-feature thresholds rather than collected from actual listeners. These results demonstrate rule-based classification, not validated real-world recommendation accuracy.

## Technologies

Python, pandas, NumPy, Matplotlib, scikit-learn, and Jupyter Notebook.

## Notebook

`KeithWalker_ITAI1371_FinalProject.ipynb`

The notebook includes data exploration, preprocessing, model training, evaluation, recommendation generation, and visualizations.

## Running the Project

The notebook requires the dataset file `Music Info.csv` in its working directory. The dataset is not included here and must be obtained separately before rerunning the notebook.

## Future Improvements

Use actual listener feedback, playlist behavior, skips, and replay history to develop a personalized recommendation system.
