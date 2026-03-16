🛡️ System Threat Forecaster

A machine learning pipeline that predicts whether a computer system is infected with malware or clean, based on system configuration and security features.



📌 Project Overview

Modern systems generate large amounts of configuration and security data. This project builds a machine learning model that analyzes these features and predicts the probability of malware infection.

The pipeline includes:
	•	Data exploration and visualization
	•	Data preprocessing and cleaning
	•	Feature engineering
	•	Categorical encoding
	•	Model training using LightGBM
	•	Cross-validation for reliable evaluation
	•	Feature importance analysis
	•	Prediction generation for unseen systems



📂 Dataset

The project uses three datasets:

File	Description
train.csv	Training dataset containing system features and malware labels
test.csv	Dataset used to generate predictions
sample_submission.csv	Format required for the final prediction file

The target column represents:

0 → Clean system  
1 → Malware infected system



⚙️ Machine Learning Pipeline

The pipeline follows these steps:

1️⃣ Data Loading

Data is loaded from Google Drive into Pandas DataFrames.

2️⃣ Exploratory Data Analysis (EDA)
	•	Dataset structure inspection
	•	Target distribution analysis
	•	Missing value analysis
	•	Feature exploration

3️⃣ Data Preprocessing
	•	Removing non-useful identifiers
	•	Handling missing values
	•	Converting date columns into:
	•	year
	•	month
	•	day

4️⃣ Feature Encoding

Categorical features are converted into numerical form using:

LabelEncoder

This allows machine learning algorithms to process them.

5️⃣ Model Training

The model used is:

LightGBM (Gradient Boosting Decision Trees)

Key parameters include:
	•	learning_rate = 0.05
	•	n_estimators = 1000
	•	num_leaves = 64

6️⃣ Cross Validation

The model is evaluated using:

5-Fold Stratified Cross Validation

This improves reliability and reduces overfitting.

7️⃣ Feature Importance

After training, the most important system features are identified to understand what influences malware risk.


📊 Model Performance

Evaluation metric used:

ROC AUC (Area Under Curve)

Final score:

AUC ≈ 0.679



📤 Output

The model generates a prediction file:

submission_lgbm_proba.csv

Format:

id	target
0	0.75
1	0.46
2	0.64

Where target represents the probability of malware infection.


🧰 Technologies Used
	•	Python
	•	Pandas
	•	NumPy
	•	Matplotlib
	•	Seaborn
	•	Scikit-learn
	•	LightGBM
	•	Google Colab


📈 Key Features

✔ Full end-to-end ML pipeline
✔ Automated preprocessing
✔ Cross-validation model training
✔ Feature importance analysis
✔ Kaggle-style prediction generation


👩‍💻 Author

Sarayu V
AI & Data Analytics Intern
Computer Science Engineering Student


⭐ If you found this project interesting, feel free to explore and improve the model!


🚀 Possible Improvements

Future improvements could include:
	•	Hyperparameter tuning
	•	Feature selection
	•	Deep learning models
	•	Automated feature engineering
	•	Model stacking / ensemble learning
