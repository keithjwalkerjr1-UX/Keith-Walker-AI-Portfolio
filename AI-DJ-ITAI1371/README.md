# AI DJ — Vibe-Based Music Recommendation System

**Course:** ITAI 1371 — Introduction to Machine Learning  
**Institution:** Houston City College  
**Project Type:** Final Project

## Project Overview

AI DJ is a machine learning-based music recommendation prototype designed to help users discover songs based on audio characteristics such as energy, danceability, valence, and tempo.

The project explores how supervised machine learning algorithms can analyze musical attributes, identify patterns in simulated listener preferences, and generate recommendations based on a desired musical vibe.

Using a dataset containing 50,683 songs, I compared four classification algorithms to evaluate their performance and determine which model could best support the recommendation workflow.

## Problem Statement

Music streaming platforms contain extensive catalogs, making it challenging for listeners to discover songs that match their preferences or current mood.

The goal of AI DJ was to explore whether machine learning could use measurable audio characteristics to classify songs and generate meaningful recommendations.

The project focuses on three objectives:

1. Analyze song attributes to identify patterns related to musical preferences.
2. Compare multiple machine learning classification algorithms.
3. Develop a prototype that recommends songs using model predictions and a custom vibe-ranking approach.

## Technical Approach

The project uses supervised machine learning to classify songs based on their audio features.

Four classification algorithms were evaluated:

- **Random Forest:** An ensemble learning algorithm that combines multiple decision trees.
- **Decision Tree:** A classification algorithm that learns decision rules from input features.
- **Logistic Regression:** A statistical classification model used to predict class membership.
- **K-Nearest Neighbors (KNN):** A classification algorithm that considers similarities between data points.

The workflow includes:

1. Loading and exploring the music dataset.
2. Selecting relevant audio features.
3. Generating simulated preference labels.
4. Preparing the data for machine learning.
5. Training and comparing classification models.
6. Evaluating model performance.
7. Generating song recommendations using Random Forest predictions and a custom vibe score.

## Dataset

**Dataset Name:** Million Song Dataset + Spotify + Last.fm  
**Source:** Kaggle  
**Dataset URL:** https://www.kaggle.com/datasets/undefinenull/million-song-dataset-spotify-lastfm

The project uses the `Music Info.csv` file, which contains **50,683 songs and 21 columns**.

The dataset includes music metadata and audio characteristics such as:

- Song title and artist
- Danceability
- Energy
- Valence
- Tempo
- Acousticness
- Instrumentalness
- Genre and descriptive tags

These attributes were used to explore musical patterns, train classification models, and generate recommendations.

### How to Obtain the Dataset

The original public dataset is available through Kaggle.

1. Visit the [Million Song Dataset + Spotify + Last.fm](https://www.kaggle.com/datasets/undefinenull/million-song-dataset-spotify-lastfm) page.
2. Download the dataset.
3. Extract the downloaded files.
4. Locate `Music Info.csv`.
5. Place the CSV in the notebook's working directory before running the project.

**Note:** The dataset is not included in this GitHub repository. Users should obtain it from the original Kaggle source.

## Model Evaluation Results

Four machine learning classification algorithms were evaluated using the project's simulated preference labels.

| Model | Test Accuracy |
|---|---:|
| Random Forest | 100% |
| Decision Tree | 100% |
| Logistic Regression | 87.58% |
| K-Nearest Neighbors | 70.67% |

Random Forest and Decision Tree achieved the highest test accuracy.

Random Forest was selected for the recommendation workflow, and a custom vibe score was used to help rank suggested songs.

### Important Model Limitation

The project's `liked` labels were simulated using predefined thresholds based on audio characteristics rather than actual listener feedback.

As a result, the 100% accuracy achieved by Random Forest and Decision Tree should not be interpreted as perfect performance at predicting real musical preferences.

These results primarily demonstrate how effectively the models learned the simulated preference rules.

A real-world evaluation would require authentic listening data, user feedback, and testing on previously unseen listener preferences.

## Key Findings

**1. Audio features can support music classification.**

Attributes such as energy, danceability, valence, and tempo provide measurable information for building music classification and recommendation prototypes.

**2. Model selection affects classification performance.**

Comparing multiple algorithms demonstrated differences in how effectively each model learned the dataset's simulated preference labels.

**3. High accuracy requires careful interpretation.**

Perfect classification accuracy does not necessarily indicate that a system will perform equally well in real-world conditions, particularly when target labels are created from predefined rules.

**4. Machine learning predictions can support recommendation workflows.**

Combining classification predictions with a custom vibe-ranking approach demonstrated a practical application of supervised learning.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| pandas | Data loading and manipulation |
| NumPy | Numerical operations |
| scikit-learn | Model training and evaluation |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive development and analysis |

## Project Notebook

**File:** [KeithWalker_ITAI1371_FinalProject.ipynb](KeithWalker_ITAI1371_FinalProject.ipynb)

The notebook documents the machine learning workflow, including:

- Dataset exploration
- Feature preparation
- Model training
- Model evaluation and comparison
- Music recommendation generation
- Visualizations and analysis

## How to Run the Project

### Prerequisites

- Python 3
- Jupyter Notebook or Google Colab
- Access to the Kaggle dataset
- Required Python libraries

### Setup Instructions

1. Download or clone this GitHub repository.
2. Open `KeithWalker_ITAI1371_FinalProject.ipynb` in Jupyter Notebook or Google Colab.
3. Download `Music Info.csv` from the Kaggle source linked above.
4. Make the CSV available in the notebook's current working directory.
5. Install the required libraries if they are not already available.

For example:

```bash
pip install pandas numpy scikit-learn matplotlib
```

6. Run the notebook cells in order.
7. Review the model evaluation outputs, visualizations, and generated recommendations.

**Google Colab note:** If using Colab, upload `Music Info.csv` to the session or adjust the dataset path to its location in Google Drive. Colab session files may need to be uploaded again after the runtime disconnects.

## Future Improvements

Several improvements could make AI DJ more useful as a real-world recommendation application.

**Real Listener Feedback**

Replace simulated preference labels with actual user ratings, listening history, skips, and replay behavior.

**Personalized Recommendations**

Develop individual listener profiles to create recommendations tailored to different musical tastes.

**Expanded Recommendation Algorithms**

Experiment with content-based similarity, collaborative filtering, and hybrid recommendation approaches.

**Interactive User Interface**

Create a web-based interface that allows users to select a mood or musical vibe and receive recommendations.

**Real-World Evaluation**

Evaluate recommendation quality through user testing and metrics that reflect actual listener satisfaction.

## Conclusion

AI DJ demonstrates the application of supervised machine learning to music classification and recommendation.

Through dataset analysis, model comparison, and recommendation generation, the project provided practical experience with machine learning workflows and evaluation techniques.

The project also reinforced an important lesson: strong model accuracy must be interpreted in the context of how the training labels were created and what the model is actually predicting.

AI DJ serves as a foundation for future work involving more personalized, interactive, and data-driven music recommendation systems.

---

[Return to Applied AI Portfolio](../README.md) | [View All Course Projects](../CourseProjects.md)
