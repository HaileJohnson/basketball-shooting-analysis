# Basketball Shooting Mechanics: Applying Predictive Analytics to Shooting Performance

## Project overview

This project explores how basketball shooting mechanics relate to shooting form and shot outcomes using predictive analytics and statistical analysis. The goal is to identify which mechanical characteristics are most associated with flawed shooting form and examine how those characteristics differ between made and missed shots.

The project uses two synthetic datasets to test the analysis under different conditions. The main classification model predicts whether a shot attempt has normal or intentionally flawed mechanics. A separate statistical analysis compares mechanical measurements between made and missed shots to identify which variables show the strongest differences.

**The model does not predict whether a basketball shot will go in.** Instead, it identifies patterns associated with shooting mechanics, while shot outcomes are analyzed separately.

## Data description

This project uses two synthetic datasets, each containing 200 basketball shot attempts.

Both datasets include the following six variables:

| Variable | Description |
|---|---|
| `elbow_alignment` | Measurement representing the alignment of the shooting elbow. |
| `body_lean` | Measurement representing forward or backward body lean. |
| `knee_bend` | Measurement representing the amount of knee bend. |
| `release_height` | Measurement representing the height of the ball at release. |
| `flawed_form` | Classification label: 0 represents normal form and 1 represents intentionally flawed form. |
| `shot_made` | Shot outcome: 1 represents a made shot and 0 represents a missed shot. |

### Original dataset

The original dataset is saved as `synthetic_shots.csv`. It contains 200 attempts, including 59 labeled as flawed form and 141 labeled as normal form.

This dataset was created to explore relationships between shooting mechanics, form classification, and shot outcomes.

### Alternate dataset

The alternate dataset is saved as `FinalTest_elbowalignment.csv`. It contains 200 attempts and was designed to make elbow alignment the strongest mechanical factor in the analysis.

This second dataset provides a way to test whether the statistical analysis responds to a change in the underlying data patterns rather than consistently identifying the same mechanic.

**Data note:** Both datasets are synthetic and were generated for this project. They do not represent actual basketball player tracking data or observations from real games.

## Methodology

The project follows a series of steps, beginning with data exploration and continuing through model development, evaluation, and refinement.

### 1. Data exploration and preparation

The original dataset was generated and explored to understand its structure, variable distributions, and data quality. The analysis includes checks for missing values, duplicate records, and unusual values.

### 2. Feature selection and classification

Four shooting mechanics are used as model features:

- Elbow alignment
- Body lean
- Knee bend
- Release height

The target variable is `flawed_form`, not `shot_made`.

Two classification approaches are compared:

- **Logistic Regression:** Used as the primary classification model.
- **Decision Tree:** Used as a comparison model to evaluate a different approach to classifying shooting form.

### 3. Model evaluation and refinement

The models are evaluated using training and testing data, cross-validation, and classification metrics such as accuracy, precision, recall, and F1 score.

Logistic Regression is also refined through hyperparameter tuning to evaluate whether model performance can be improved.

### 4. Statistical analysis of shot outcomes

A separate analysis uses `shot_made` to compare the average mechanical measurements of made and missed shots.

Cohen's d is calculated for each shooting mechanic to measure the size of the difference between the two outcome groups. The mechanics are then ranked by the absolute effect size to identify which variables show the largest differences.

This analysis helps identify associations between shooting mechanics and shot outcomes. It does not establish that a particular mechanic causes a shot to be missed.

### 5. Alternate dataset testing

The same analysis is applied to the alternate dataset, where elbow alignment was intentionally designed to have the strongest relationship with the generated shot outcomes.

Comparing the two datasets helps demonstrate whether the analysis can identify different patterns when the underlying data changes.

## Results

### Original dataset results

The original dataset produced very strong classification results.

| Model | Test accuracy |
|---|---:|
| Logistic Regression | 100% |
| Decision Tree | 97.5% |
| Refined Logistic Regression | 100% |

Cross-validation also showed strong performance for Logistic Regression, with an average accuracy of approximately 98.8%.

The statistical analysis identified **knee bend** as the mechanic with the largest difference between made and missed shots.

| Shooting mechanic | Absolute Cohen's d |
|---|---:|
| Knee bend | 0.680 |
| Body lean | 0.652 |
| Release height | 0.626 |
| Elbow alignment | 0.464 |

Missed shots had a lower average knee-bend measurement than made shots in this dataset.

### Alternate dataset results

The alternate dataset produced lower classification performance.

| Model | Test accuracy |
|---|---:|
| Logistic Regression | 77.5% |
| Decision Tree | 70% |
| Refined Logistic Regression | 77.5% |

Cross-validation showed average accuracy of approximately 76.9% for Logistic Regression and 69.4% for the Decision Tree.

The statistical analysis identified **elbow alignment** as the mechanic with the largest difference between made and missed shots.

| Shooting mechanic | Absolute Cohen's d |
|---|---:|
| Elbow alignment | 0.408 |
| Knee bend | 0.096 |
| Release height | 0.044 |
| Body lean | 0.019 |

Missed shots had a higher average elbow-alignment measurement than made shots in this dataset.

### Overall interpretation

The two datasets demonstrate that the strongest mechanical relationship can change depending on the patterns in the data. Knee bend was the strongest factor in the original dataset, while elbow alignment was strongest in the alternate dataset.

The original model's very high accuracy also highlights an important limitation of synthetic data: generated patterns can be easier for a model to identify than patterns in real-world basketball performance.

## Visualizations

The project includes visualizations to help interpret the data, compare shooting mechanics, and evaluate model performance.

### Original dataset

- `shooting_form_distribution.png` — Distribution of normal and flawed shooting form.
- `mechanics_by_shot_outcome.png` — Comparison of shooting mechanics between made and missed shots.
- `model_performance_comparison.png` — Comparison of classification model performance.

### Alternate dataset

- `elbow_test_form_distribution.png` — Distribution of normal and flawed shooting form in the alternate dataset.
- `elbow_test_mechanics_by_outcome.png` — Comparison of shooting mechanics between made and missed shots.
- `elbow_test_model_comparison.png` — Comparison of model performance using the alternate dataset.

All visualization files are stored in the `images/` directory.

## Repository structure

```text
basketball-shooting-analysis/
│
├── data/
│   ├── processed/
│   └── raw/
│       ├── FinalTest_elbowalignment.csv
│       └── synthetic_shots.csv
│
├── images/
│   ├── elbow_test_form_distribution.png
│   ├── elbow_test_mechanics_by_outcome.png
│   ├── elbow_test_model_comparison.png
│   ├── mechanics_by_shot_outcome.png
│   ├── model_performance_comparison.png
│   └── shooting_form_distribution.png
│
├── notebook/
│   ├── 01_data_exploration.ipynb
│   ├── 02_mvp_model.ipynb
│   ├── 03_model_evaluation.ipynb
│   ├── 04_model_refinement.ipynb
│   └── 05_FinalTest_elbowalignment.ipynb
│
├── reports/
│
├── src/
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Setup and how to run

### Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- The Python packages listed in `requirements.txt`

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/HaileJohnson/basketball-shooting-analysis.git
   ```

2. Navigate into the project folder:

   ```bash
   cd basketball-shooting-analysis
   ```

3. Create and activate a virtual environment.

   On Windows PowerShell:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

4. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

5. Open the notebooks from the `notebook/` directory. Run them in the following order:

   1. `01_data_exploration.ipynb`
   2. `02_mvp_model.ipynb`
   3. `03_model_evaluation.ipynb`
   4. `04_model_refinement.ipynb`
   5. `05_FinalTest_elbowalignment.ipynb`

   Running the notebooks in order follows the project's workflow, from data exploration through model evaluation and alternate dataset testing.

The CSV files are located in `data/raw/`, and the generated visualizations are saved in `images/`.

## Limitations and future improvements

There are several limitations to consider when interpreting the results.

- **Synthetic data:** The datasets were generated rather than collected from actual players or games. The results cannot be used to make conclusions about real basketball shooting performance.
- **Programmed relationships:** The mechanical patterns were intentionally created during data generation. The models may learn these patterns more easily than they would learn relationships in real-world data.
- **Limited sample size:** Each dataset contains only 200 attempts, which limits how broadly the findings can be applied.
- **Model generalization:** The strong performance on the original dataset does not guarantee that the model would perform as well on new or real-world data.
- **Association versus causation:** Differences between made and missed shots do not prove that a specific shooting mechanic causes a missed shot.
- **Limited mechanical variables:** The project focuses on four shooting mechanics and does not include every factor that can influence a basketball shot, such as defender positioning, fatigue, shot distance, or game conditions.

Future improvements could include collecting real basketball shooting data, increasing the dataset size, incorporating additional mechanical measurements, and testing the models on data from players or games that were not included during training.

The overall goal is to build a stronger understanding of how shooting mechanics can be analyzed using data and how predictive models can help identify patterns in basketball performance.