# Student Placement Prediction Using Machine Learning

## Project Overview

This project uses Machine Learning to predict whether a student is likely to get placed based on two academic and aptitude-related features: CGPA and IQ.

The project implements a Logistic Regression classification model to analyse the relationship between student CGPA, IQ scores, and placement outcomes.

The objective is to build a simple classification model that can predict student placement status using these two input features.

## Technologies Used

- Python
- NumPy – Numerical computing
- Pandas – Data manipulation and analysis
- Matplotlib – Data visualization
- Scikit-learn – Machine Learning and model evaluation
- Jupyter Notebook – Development environment

## Dataset

The project uses a dataset named `placement.csv`, containing 100 student records and three columns:

| Feature | Description |
|---|---|
| CGPA | Student's cumulative grade point average |
| IQ | Student's IQ score |
| Placement | Placement outcome (1 = Placed, 0 = Not Placed) |

The dataset contains 100 records, with 50 placed and 50 not placed students.

## Project Workflow

### 1. Data Loading and Exploration
- Import the dataset using Pandas.
- Explore the dataset using `head()`, `info()`, and `describe()`.
- Remove the unnecessary index column.
- Check the dataset structure and feature distributions.

### 2. Data Visualization
- Use Matplotlib to create a scatter plot.
- Visualize the relationship between CGPA, IQ, and placement outcomes.

### 3. Feature Selection
- Independent variables (X): CGPA and IQ.
- Dependent variable (y): Placement.

### 4. Train-Test Split
- Divide the dataset into training and testing sets.
- Use 90% of the data for training and 10% for testing.

### 5. Feature Scaling
- Apply StandardScaler to standardize the input features.
- Fit the scaler on the training data.
- Transform both training and testing data using the fitted scaler.

### 6. Model Training
- Implement Logistic Regression using Scikit-learn.
- Train the classifier using the scaled training dataset.

### 7. Model Evaluation
- Generate predictions on the test dataset.
- Evaluate model performance using Accuracy Score.

## Model Performance

The Logistic Regression model achieved an accuracy score of:

**80% Test Accuracy**

This indicates that the model correctly classified 80% of the observations in the test dataset for the recorded execution.

## Repository Structure

```text
Student-Placement-Prediction/
│
├── PLACEMENTML.ipynb
├── placement.csv
└── README.md
```

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/your-username/Student-Placement-Prediction.git
```

2. Navigate to the project directory:

```bash
cd Student-Placement-Prediction
```

3. Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

4. Ensure `placement.csv` is present in the project directory.

5. Launch Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `PLACEMENTML.ipynb` and run the notebook cells.

## Future Improvements

- Experiment with additional classification algorithms.
- Evaluate the model using a confusion matrix, precision, recall, and F1-score.
- Perform hyperparameter tuning.
- Use a larger and more diverse student dataset.
- Develop an interactive interface for predicting placement outcomes.

## Conclusion

This project demonstrates how Machine Learning can be applied to student placement prediction using Logistic Regression.

By using CGPA and IQ as input features, the model learns patterns associated with student placement outcomes and achieves an 80% accuracy score on the test dataset.
