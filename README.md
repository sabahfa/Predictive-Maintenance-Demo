# Predictive Maintenance Using Random Forest

## Overview
This project demonstrates **predictive maintenance** using machine learning.  
It uses a **Random Forest Classifier** to predict machine failures based on real sensor data (temperature, torque, rotational speed, and tool wear).

The goal is to help manufacturing industries **prevent machine breakdowns** by predicting failures before they happen.

## Dataset
- Source: [Kaggle Predictive Maintenance Dataset](https://www.kaggle.com/datasets/your-dataset-link)  
- Rows: 10,000 machine operation records  
- Columns: 10 features including temperature, torque, tool wear, rotational speed, and failure type  

**Target**:  
- 0 = No Failure  
- 1 = Failure  

**Failure Types**:  
- Heat Dissipation Failure  
- Power Failure  
- Overstrain Failure  
- Tool Wear Failure  
- Random Failures  

## Steps Performed
1. **Data Exploration**
   - Checked the first 5 rows, columns, and data types.
   - Analyzed missing values (none found).
   - Counted failures vs. no failures.
   - Visualized failure types using bar charts.

2. **Feature Preparation**
   - Selected numeric features for modeling.
   - Separated labels (Target column).

3. **Model Training**
   - Split data into training (80%) and testing (20%).
   - Used **Random Forest Classifier** with `class_weight='balanced'` to handle class imbalance.
   - Trained the model on numeric features.

4. **Model Evaluation**
   - Evaluated using **classification report** (precision, recall, F1-score) and **confusion matrix**.
   - Observed high accuracy (~98%) for No Failure class.
   - Noted moderate recall for Failure class (missed some failures).

5. **Feature Importance**
   - Analyzed which sensor features contributed most to predicting failures.
   - Visualized using a bar chart.

6. **Sample Prediction**
   - Tested model on individual machine readings.
   - Showed whether the machine is predicted as “Failure” or “No Failure”.
   - Included prediction probabilities.

## Key Learnings
- Predictive maintenance can **reduce downtime** and improve efficiency.
- Random Forest works well with numeric sensor data and handles imbalanced datasets.
- Feature importance helps engineers focus on critical machine metrics.
- Handling class imbalance is crucial to detect rare failures.


## Tools & Libraries
- Python 3
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## How to Run
1. Open the notebook `Predictive_Maintenance_Demo.ipynb`.
2. Make sure the dataset CSV is in the same folder.
3. Run cells sequentially to see data exploration, model training, evaluation, and sample predictions.

## Demo & LinkedIn Post
- The project demonstrates **hands-on predictive maintenance** using real sensor data.  
- Can be used to showcase ML skills on LinkedIn or as a beginner-friendly portfolio project.
