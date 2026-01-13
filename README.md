Weather Prediction Project: Rain Tomorrow in Australia
Overview
This project aims to predict whether it will rain tomorrow in various locations across Australia using a dataset of daily weather observations. We leverage machine learning techniques, specifically Decision Trees and Random Forests, to build robust predictive models. The project includes comprehensive data preprocessing, model training, evaluation, and hyperparameter tuning.

Features
Data Loading & Exploration: Reads weather data, performs initial information gathering (.info()) and handles missing target values.
Data Splitting: Divides the dataset into training, validation, and test sets based on the 'Date' column to ensure time-based separation.
Feature Engineering: Identifies numerical and categorical features.
Missing Value Imputation: Uses SimpleImputer to fill missing numerical values with the mean.
Feature Scaling: Applies MinMaxScaler to numerical features to normalize their range.
Categorical Feature Encoding: Handles missing categorical values and uses OneHotEncoder to convert categorical features into a numerical format suitable for machine learning algorithms.
Decision Tree Classifier: Implements a Decision Tree model, including visualization of the tree structure and analysis of feature importances.
Hyperparameter Tuning for Decision Tree: Explores the impact of max_depth on training and validation error to find an optimal model complexity.
Random Forest Classifier: Utilizes a Random Forest ensemble model for improved prediction accuracy and robustness.
Model Evaluation: Calculates training and validation accuracies for all models.
Prediction Function: A utility function predict_input to make predictions on new, unseen data points.
Dataset
The dataset used is weatherAUS.csv, containing daily weather observations from various Australian weather stations. It includes features like temperature, rainfall, wind speed, humidity, pressure, and cloud cover, with RainTomorrow as the target variable.

Technologies Used
Python 3.x
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn
Getting Started
To run this project, follow these steps:

Clone the repository:
git clone <your-repo-link>
cd <your-repo-name>
Install dependencies:
pip install pandas numpy scikit-learn matplotlib seaborn
Download the dataset: Ensure weatherAUS.csv is in the project directory.
Run the Jupyter Notebook: Open weather_prediction.ipynb (or your notebook file) in a Jupyter environment (e.g., Jupyter Lab, VS Code with Python extension, Google Colab) and execute the cells sequentially.
Usage
The notebook demonstrates the full workflow from data loading to prediction. You can modify model parameters, experiment with different algorithms, or use the predict_input function to test predictions with your own weather data.

Model Performance
(Example performance metrics - you can update these based on your final model)

Decision Tree (Optimal max_depth = 7):
Training Accuracy: 84.67%
Validation Accuracy: 84.54%
Random Forest (Base Model):
Training Accuracy: 99.99%
Validation Accuracy: 85.60%
Future Enhancements
Experiment with other ensemble methods (e.g., Gradient Boosting, XGBoost).
Perform more extensive hyperparameter tuning using GridSearchCV or RandomizedSearchCV.
Explore advanced feature engineering techniques (e.g., time-series features).
Implement a more sophisticated cross-validation strategy.
License
This project is open-sourced under the MIT License. See the LICENSE file for more details.
