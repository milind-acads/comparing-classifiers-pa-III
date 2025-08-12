# Practical Application III: Comparing Classifiers

**Overview**: This notebook demonstrates a practical application of comparing the performance of different classification algorithms: K Nearest Neighbor, Logistic Regression, Decision Trees, and Support Vector Machines. The analysis is performed on a bank marketing dataset to predict whether a client will subscribe to a term deposit.

## Dataset

The dataset used in this notebook is sourced from the UCI Machine Learning repository [link](https://archive.ics.uci.edu/ml/datasets/bank+marketing). It contains data from a Portugese banking institution related to marketing campaigns for bank products.

## Notebook Contents

The notebook covers the following steps:

1.  **Understanding the Data**: Initial exploration of the dataset and its features.
2.  **Reading in the Data**: Loading the dataset into a pandas DataFrame.
3.  **Understanding the Features**: Examining the data types and identifying missing values (none found in this dataset).
4.  **Data Wrangling and EDA**: Performing exploratory data analysis, including visualizing the distribution of the target variable and relationships with other features.
5.  **Understanding the Task**: Defining the business objective of the classification task.
6.  **Engineering Features**: Preprocessing the data by dropping irrelevant columns, handling 'unknown' values, and applying one-hot encoding to categorical features and scaling to numerical features using a `ColumnTransformer`.
7.  **Train/Test Split**: Splitting the preprocessed data into training and testing sets.
8.  **Baseline Model**: Establishing a baseline accuracy using a Dummy Classifier.
9.  **Simple Model**: Building and scoring a basic Logistic Regression model.
10. **Model Comparisons (Default)**: Training and evaluating KNN, Decision Tree, and SVM models with default hyperparameters and comparing their performance and training times with Logistic Regression.
11. **Improving the Model (Hyperparameter Tuning)**: Performing hyperparameter tuning using `GridSearchCV` with cross-validation for Logistic Regression, KNN, Decision Tree, and SVM models to find the best parameters.
12. **Evaluating Tuned Models**: Training and evaluating each model with its best hyperparameters and comparing their performance.
13. **Confusion Matrices**: Generating and visualizing confusion matrices for each model to understand their performance in more detail.
14. **Interpreting Model Coefficients**: Examining the coefficients of the tuned Logistic Regression model to understand feature importance.
15. **Evaluation Metric Interpretation**: Discussing the chosen evaluation metric (Accuracy) and its relevance to the problem.
16. **Summary**: Summarizing the key findings of the analysis and outlining potential next steps.

## How to Run the Notebook

1.  **Open in Google Colab**: Open the notebook in Google Colab.
2.  **Mount Google Drive**: If your data is stored in Google Drive, mount your Drive to access the data file.
3.  **Run Cells**: Execute the code cells sequentially. Ensure you have the `bank-additional-full.csv` file in the specified data path (`data/bank-additional-full.csv`).
4.  **Install Libraries**: The notebook uses standard libraries like pandas, scikit-learn, matplotlib, and seaborn, which are typically pre-installed in Google Colab. If any are missing, you can install them using `!pip install <library_name>`.

## Results

The notebook presents the performance of different classification models before and after hyperparameter tuning, including accuracy scores and confusion matrices. The summary section provides a concise overview of the key findings and the best-performing model.

## Final Model Performance

Based on the hyperparameter tuning and evaluation, the following are the test accuracies of the tuned models:

-   **Logistic Regression:** 0.8933
-   **KNN:** 0.8887
-   **Decision Tree:** 0.8928
-   **SVM:** 0.8954

Comparing these results, the **SVM** model achieved the highest test accuracy of **0.8954**. This model performed better than the baseline accuracy of 0.8711.

## Next Steps

Potential next steps for this project could include:

*   Exploring other evaluation metrics (Precision, Recall, F1-score) to better assess performance, especially for the minority class.
*   Investigating more advanced feature engineering techniques.
*   Experimenting with other classification algorithms.
*   Performing more extensive hyperparameter tuning.
