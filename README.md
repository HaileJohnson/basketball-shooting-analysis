# Basketball Shooting Mechanics Analysis

## Project Overview
This project explores whether machine learning can identify patterns between basketball shooting mechanics and shot outcomes. The main question is whether a model can recognize intentionally introduced mechanical flaws, such as increased body lean, changes in elbow alignment, reduced knee bend, and lower release height, and determine whether those patterns are associated with made or missed shots.

## Data Source
This project uses a synthetic dataset created specifically for this analysis. The data represents simulated basketball shot attempts and includes intentionally adjusted mechanical measurements to test whether the analysis and machine learning models can identify those patterns. No real athlete data or external dataset is being used.

## Project Goals
- Create a dataset representing basketball shot attempts.
- Analyze mechanical characteristics such as body lean, elbow alignment, knee bend, and release height.
- Build machine learning models to identify patterns associated with shot outcomes.
- Evaluate whether models can identify the intentionally introduced flaws.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure
- `data/`: Stores raw and processed datasets.
- `notebooks/`: Jupyter notebooks for exploration and analysis.
- `src/`: Python scripts and project code.
- `reports/`: Project reports and visualizations.
- `requirements.txt`: Required Python libraries.

## Setup Instructions
1. Clone this repository to your computer.
2. Open the project folder in VS Code.
3. Install the required packages by running:

   `pip install -r requirements.txt`

## Running the Notebooks
1. Open the `notebooks` folder.
2. Open `01_data_exploration.ipynb`.
3. Select a Python kernel with the required packages installed.
4. Run the notebook cells from top to bottom to generate and explore the synthetic dataset.

## Limitations
The dataset is artificially constructed for testing purposes. The results will show whether the models can identify patterns intentionally built into the data. They should not be interpreted as evidence about real basketball players or actual shooting performance.
