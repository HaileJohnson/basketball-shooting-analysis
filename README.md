# Basketball Shooting Mechanics: Applying Predictive Analytics to Shooting Performance

This project uses synthetic basketball shooting data and machine learning to examine how shooting mechanics relate to shooting performance. The goal is to identify mechanical characteristics associated with made and missed shots and demonstrate how predictive analytics can identify intentionally flawed shooting form.

## Problem Statement

Shooting mechanics can influence the consistency and effectiveness of a basketball player's shot. Differences in body positioning, balance, and release technique may be associated with changes in shooting performance.

This project examines four shooting mechanics: elbow alignment, body lean, knee bend, and release height. It also uses a classification model to distinguish between normal and intentionally flawed shooting mechanics. The broader analysis compares these mechanical measurements between made and missed attempts rather than attempting to predict whether an individual shot will go in.

The findings could be useful to basketball coaches, players, and sports analysts interested in understanding shooting mechanics and identifying areas that may need improvement.

## Data

The dataset contains 200 synthetic basketball shot attempts and six columns:

- `elbow_alignment`: Measurement representing elbow alignment.
- `body_lean`: Measurement representing body lean.
- `knee_bend`: Measurement representing knee bend.
- `release_height`: Measurement representing release height.
- `flawed_form`: Classification label identifying normal (0) and intentionally flawed (1) mechanics.
- `shot_made`: Outcome identifying a missed (0) or made (1) shot.

The dataset was generated using Python, NumPy, and pandas because real shooting data was unavailable. The four mechanical measurements were initially generated using random distributions. For attempts labeled as flawed, the measurements were intentionally adjusted to represent changes in shooting form. These adjustments included increased elbow alignment and body lean measurements, decreased knee bend, and lower release height.

Shot outcomes were also generated using programmed probabilities. Normal-form attempts had approximately a 70% probability of being made, while flawed-form attempts had approximately a 35% probability. These relationships were intentionally created rather than discovered through real-world observations.

The dataset contained no missing values or duplicate rows, so no rows needed to be removed or imputed.

## Methodology

The project uses Python, pandas, NumPy, scikit-learn, Matplotlib, and Seaborn.

Exploratory data analysis was used to examine the dataset, compare mechanical measurements, and identify differences between made and missed attempts.

Two classification algorithms, logistic regression and decision tree, were initially compared using five-fold stratified cross-validation and an 80/20 train-test split.

During cross-validation, logistic regression achieved 98.8% average accuracy and a 97.8% average F1 score. The decision tree achieved 93.8% average accuracy and an 88.7% average F1 score. Logistic regression also had lower variation in its cross-validation accuracy, making it the stronger initial model.

Logistic regression was selected for further refinement. GridSearchCV tested six regularization strengths using five-fold stratified cross-validation. The best configuration used a C value of 100, selected based on its cross-validation F1 score.

The classification target remained `flawed_form`. The `shot_made` column was used separately to compare shooting mechanics between made and missed attempts.

## Results

The baseline logistic regression model and refined logistic regression model both achieved the following results on the held-out testing data:

| Metric | Baseline | Refined |
|---|---:|---:|
| Accuracy | 100% | 100% |
| Precision | 100% | 100% |
| Recall | 100% | 100% |
| F1 Score | 100% | 100% |

Accuracy measures the percentage of all classifications the model got correct. Precision measures how often attempts predicted as flawed were actually flawed. Recall measures how many of the intentionally flawed attempts the model successfully identified. F1 combines precision and recall into one score.

The refined model achieved a cross-validation F1 score of 1.00. Although tuning did not improve the held-out test results, it confirmed that the baseline model was already performing very well on this dataset.

The comparison between made and missed attempts showed that missed shots had higher average body lean and elbow alignment measurements, along with lower average knee bend and release height. Body lean showed the largest difference in average measurements between the two groups, followed by knee bend, elbow alignment, and release height.

### Visualizations

**Model Performance Comparison**

![Baseline vs. Refined Model](images/model_performance_comparison.png)

**Shooting Mechanics by Shot Outcome**

![Shooting Mechanics by Shot Outcome](images/mechanics_by_shot_outcome.png)

**Shooting Form Distribution**

![Distribution of Shooting Form Categories](images/shooting_form_distribution.png)

## Limitations

The main limitation of this project is that the dataset is entirely synthetic. The mechanical patterns and shot outcomes were intentionally programmed, so the results demonstrate how the analysis and classification model work with known patterns. They do not establish that these mechanics cause missed shots in actual basketball games.

The perfect classification scores should also be interpreted cautiously because the dataset was designed to distinguish normal from flawed mechanics. The model's performance does not demonstrate how accurately it would classify shooting mechanics in real basketball footage or actual player data.

Before the final Unit 10 submission, I plan to review the model evaluation and visualizations, improve the organization and presentation of the GitHub repository, and verify that the notebooks can be run from beginning to end. I also plan to refine the interpretation of the mechanical differences and make sure the final project clearly explains what the synthetic data can and cannot demonstrate.

