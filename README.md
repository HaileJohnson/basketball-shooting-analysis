# Basketball Shooting Mechanics: Applying Predictive Analytics to Shooting Performance

## Project Overview

This project explores how basketball shooting mechanics relate to shooting performance using synthetic data and predictive analytics. The goal is to identify patterns in shooting mechanics, evaluate intentionally flawed shooting form, and determine which individual mechanics have the strongest statistical relationship with missed shots.

The project uses four shooting mechanics:

- Elbow alignment
- Body lean
- Knee bend
- Release height

The project has two main analytical components. First, machine-learning models classify shooting form as normal or intentionally flawed. Second, a separate statistical analysis compares made and missed shots to identify which individual mechanic has the strongest relationship with missed attempts.

The purpose is not simply to predict whether a basketball shot will go in. Instead, the project explores how data analysis can help identify mechanical characteristics that may be worth examining when evaluating shooting performance.

## Project Objectives

- Create and analyze synthetic basketball shooting data.
- Identify intentionally flawed shooting mechanics using classification models.
- Compare logistic regression and decision tree performance.
- Evaluate and refine the models using cross-validation and hyperparameter tuning.
- Compare the average measurements of shooting mechanics between made and missed shots.
- Use standardized statistical differences to rank mechanics by their relationship with missed shots.
- Generate an automated written interpretation identifying the mechanic with the strongest observed relationship.

## Dataset

The project uses two synthetic datasets created for testing and analysis.

### Original Dataset

The original dataset contains 200 basketball shot attempts. Shooting mechanics were generated with intentionally different patterns between normal and flawed shooting form. Shot outcomes were also programmed to demonstrate a relationship between shooting form and whether a shot was made or missed.

File: `data/raw/synthetic_shots.csv`

### Alternate Elbow Alignment Dataset

A second dataset was created to test whether the statistical analysis could identify a different mechanic when the underlying data patterns changed. In this dataset, elbow alignment was intentionally designed to have the strongest relationship with shot outcomes.

File: `data/raw/synthetic_shots_elbow_test.csv`

### Dataset Features

| Column | Description |
|---|---|
| `elbow_alignment` | Measurement representing elbow alignment during a shot |
| `body_lean` | Measurement representing body lean |
| `knee_bend` | Measurement representing knee bend |
| `release_height` | Measurement representing release height |
| `flawed_form` | Classification label: 0 = normal form, 1 = intentionally flawed form |
| `shot_made` | Shot outcome: 0 = missed, 1 = made |

The datasets are synthetic and are intended to test the project's analytical methods. They do not represent actual player tracking data.

## Methodology

### 1. Data Exploration and Preparation

The datasets are loaded and examined for missing values, duplicate records, data types, and distributions. The four shooting mechanics are used as model features.

### 2. Shooting Form Classification

Logistic regression and decision tree models are trained to classify whether a shot has normal or intentionally flawed mechanics.

The target variable for these models is `flawed_form`, not `shot_made`.

The models are evaluated using accuracy, precision, recall, F1 score, confusion matrices, and five-fold cross-validation.

### 3. Model Refinement

Logistic regression is refined using GridSearchCV to test different regularization values. The refined model is compared with the baseline model to evaluate whether tuning improves performance.

### 4. Shooting Mechanics and Shot Outcome Analysis

A separate analysis examines the relationship between individual shooting mechanics and shot outcomes.

The average measurements for made and missed shots are compared for all four mechanics. Cohen's d is then calculated to measure the standardized difference between the two groups.

Using standardized differences allows the mechanics to be compared more fairly, even though their measurements use different scales.

The mechanics are ranked by the absolute value of Cohen's d. The mechanic with the largest standardized difference is identified as having the strongest observed statistical relationship with missed shots.

The analysis also generates a written interpretation explaining the top-ranked mechanic and whether missed shots had higher or lower average measurements.

This analysis uses `shot_made` to compare outcomes, but it is separate from the classification models.

## Results

### Original Dataset

The original dataset's classification results showed that logistic regression performed extremely well at identifying intentionally flawed shooting form.

- Logistic regression baseline test accuracy: 100%
- Decision tree baseline test accuracy: 97.5%
- Refined logistic regression test accuracy: 100%

Hyperparameter tuning did not improve the already perfect logistic regression test performance.

The statistical mechanics analysis identified **knee bend** as having the strongest relationship with missed shots.

| Mechanic | Cohen's d | Ranking |
|---|---:|---:|
| Knee bend | 0.680 | 1 |
| Body lean | 0.652 | 2 |
| Release height | 0.626 | 3 |
| Elbow alignment | 0.464 | 4 |

Missed shots had a lower average knee bend measurement (-1.316) than made shots (-0.436).

### Alternate Elbow Alignment Dataset

The alternate dataset was designed to give elbow alignment a stronger relationship with shot outcomes.

The classification models performed less accurately on this dataset:

- Logistic regression test accuracy: 77.5%
- Decision tree test accuracy: 70%
- Refined logistic regression test accuracy: 77.5%

The statistical mechanics analysis identified **elbow alignment** as having the strongest relationship with missed shots.

| Mechanic | Cohen's d | Ranking |
|---|---:|---:|
| Elbow alignment | 0.408 | 1 |
| Knee bend | 0.096 | 2 |
| Release height | 0.044 | 3 |
| Body lean | 0.019 | 4 |

Missed shots had a higher average elbow alignment measurement (0.570) than made shots (0.118).

### Comparison Between Datasets

The two datasets produced different top-ranked mechanics:

- Original dataset: Knee bend
- Alternate dataset: Elbow alignment

This demonstrates that the statistical analysis can identify different mechanical characteristics depending on the patterns present in the data. The alternate dataset test also showed that the analysis could identify the mechanic intentionally designed to have the strongest relationship with shot outcomes.

## Visualizations

The project includes visualizations to help examine model performance, shooting form distributions, and differences in mechanics between made and missed shots.

Images are stored in the `images/` folder.

- `model_performance_comparison.png`
- `mechanics_by_shot_outcome.png`
- `shooting_form_distribution.png`
- `elbow_test_model_comparison.png`
- `elbow_test_mechanics_by_outcome.png`
- `elbow_test_form_distribution.png`

## Repository Structure

```text
basketball-shooting-analysis/
│
├── data/
│   ├── raw/
│   │   ├── synthetic_shots.csv
│   │   └── synthetic_shots_elbow_test.csv
│   └── processed/
│
├── images/
│   ├── model_performance_comparison.png
│   ├── mechanics_by_shot_outcome.png
│   ├── shooting_form_distribution.png
│   ├── elbow_test_model_comparison.png
│   ├── elbow_test_mechanics_by_outcome.png
│   └── elbow_test_form_distribution.png
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_mvp_model.ipynb
│   ├── 03_model_evaluation.ipynb
│   ├── 04_model_refinement.ipynb
│   └── 05_elbow_alignment_test.ipynb
│
├── src/
├── reports/
├── .gitignore
├── README.md
└── requirements.txt
```

## How to Run the Project

1. Clone the GitHub repository.
2. Install the required packages:

```bash
pip install -r requirements.txt
```

3. Open the notebooks folder.
4. Run the notebooks in order, starting with `01_data_exploration.ipynb`.
5. Run `04_model_refinement.ipynb` to evaluate the original dataset and its shooting mechanics analysis.
6. Run `05_elbow_alignment_test.ipynb` to test the alternate dataset.

## Limitations

This project uses synthetic data rather than actual basketball shooting observations. The mechanical patterns and shot outcomes were intentionally generated to test the analysis, so the results should not be treated as verified conclusions about real basketball players.

The classification models identify intentionally flawed shooting form, not whether a shot will be made or missed.

The statistical analysis identifies which mechanic has the strongest observed relationship with missed shots based on standardized differences. However, a stronger statistical relationship does not establish that a mechanic causes missed shots. Additional testing with real player data would be needed to determine whether these patterns occur in actual shooting performance.

## Future Improvements

Future development could include:

- Testing the analysis with real basketball shooting data.
- Adding statistical significance testing to the standardized comparisons.
- Improving the automated written interpretation of results.
- Exploring how multiple shooting mechanics may work together.
- Testing the analysis with additional datasets containing different mechanical patterns.

## Conclusion

This project demonstrates how predictive analytics and statistical analysis can be applied to basketball shooting mechanics. The classification models identify intentionally flawed shooting form, while the separate statistical analysis ranks individual mechanics based on their relationship with missed shots.

Testing two datasets with different programmed patterns showed that the analysis could identify different top-ranked mechanics. This provides a foundation for future work using real basketball shooting data.