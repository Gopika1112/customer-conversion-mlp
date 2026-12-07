# Customer Conversion Prediction Using Neural Networks

## Project Overview

This project was completed as part of the TCS iON Applied Industry Projects (AIP) program, involving 135 hours of industry-oriented learning.

The project explores customer conversion prediction using a Multilayer Perceptron (MLP) neural network implemented with Apache Spark and PySpark.

## Project Objectives

- Analyse customer and marketing campaign metrics.
- Perform data cleaning and preprocessing.
- Explore customer conversion prediction using neural networks.
- Implement feature engineering and machine learning pipelines.
- Evaluate model performance and explore hyperparameter tuning.

## Technologies Used

- Python
- Apache Spark
- PySpark
- Spark MLlib
- Spark SQL
- Pandas
- Matplotlib
- Seaborn
- Graphviz
- Jupyter Notebook

## Dataset

The project uses two datasets:

- Marketing campaign dataset (campaigns.csv)
- Loan application dataset (train_u6lujuX_CVtuZ9i (1).csv)

The datasets contain marketing campaign metrics, customer demographic attributes and financial information.

## Project Workflow

### 1. Data Collection and Integration

- Loaded CSV datasets using PySpark.
- Inspected dataset schemas and column structures.
- Standardized column names.
- Generated identifiers and merged datasets experimentally.

### 2. Data Preprocessing

- Identified missing values.
- Applied missing-value handling.
- Encoded categorical variables using StringIndexer and OneHotEncoder.
- Combined numerical and categorical features using VectorAssembler.
- Implemented a Spark ML preprocessing pipeline.

### 3. Model Development

- Implemented a Multilayer Perceptron Classifier.
- Used 42 input features in the initial model.
- Configured hidden and output layers.
- Applied an 80:20 train-test split.

### 4. Hyperparameter Tuning

Performed five-fold cross-validation using:

- Four neural network layer configurations.
- Maximum iterations: 20, 50 and 100.
- Step sizes: 0.01, 0.05 and 0.1.
- F1-score as the optimization metric.

### 5. Model Evaluation

Explored the following evaluation techniques:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- ROC curve
- Area Under the ROC Curve

### 6. Model Persistence and Visualization

- Saved and reloaded the trained neural network model.
- Visualized classification results.
- Generated a neural network architecture diagram using Graphviz.

## Results and Limitations

The initial and tuned models recorded perfect classification metrics on the available test set.

However, the test set contained only positive-class instances. Therefore, these results do not establish reliable predictive performance.

Additional limitations include:

- Generated identifiers do not establish genuine customer relationships between the two datasets.
- Conversion rate and ROI require investigation for potential target leakage.
- The preprocessing pipeline was fitted before the train-test split.
- ROC-based evaluation is not reliable with a single-class test set.

## Future Improvements

- Validate dataset relationships and data quality.
- Remove potentially target-leaking features.
- Fit preprocessing transformations on training data only.
- Ensure both target classes are represented.
- Implement stratified sampling.
- Re-evaluate model performance on representative unseen data.
- Compare neural network performance with baseline classifiers.

## Repository Structure

    customer-conversion-mlp/
    ├── TCSProject.ipynb
    └── README.md

## Running the Project

1. Clone the repository.
2. Configure Python, Java and Apache Spark.
3. Install the required Python libraries.
4. Obtain the original datasets.
5. Update the dataset paths in the notebook.
6. Execute the notebook cells sequentially.

The original datasets are not currently included in this repository.

## Skills Demonstrated

- Data Analysis
- Data Preprocessing
- Feature Engineering
- Machine Learning
- Neural Networks
- Predictive Analytics
- Apache Spark
- Model Evaluation
- Data Visualization

## Project Information

- Program: TCS iON Applied Industry Projects (AIP)
- Duration: 135 hours
- Period: November 2025 - February 2026
- Author: Gopika T O

## Acknowledgement

Completed as part of the TCS iON Applied Industry Projects program to gain practical exposure to artificial intelligence, machine learning and customer analytics.
