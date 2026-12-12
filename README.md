# Machine-Learning-Prepare-the-Data

Machine Learning Internship | Week 02

Titanic Dataset — Data Preparation & Preprocessing

📌 Project Overview

As part of Week 02 of my Machine Learning Internship, I worked on preparing the Titanic dataset for machine learning.

The focus of this task was to understand how raw data can be transformed into a clean, structured, and model-ready format. I worked with missing values, categorical encoding, feature scaling, and training-testing data separation.

Rather than directly using the raw dataset, I applied a structured preprocessing workflow to make the data suitable for further machine learning tasks.

📊 Dataset Information

- Dataset: Titanic
- Source: Seaborn built-in dataset
- Original dimensions: 891 rows × 15 columns
- Target variable: "survived"

🎯 Selected Features

I selected five features based on their potential relationship with passenger survival.

Feature| Reason for Selection
"pclass"| Represents passenger class and social-economic differences.
"sex"| Helps examine gender-related survival patterns.
"age"| Allows analysis of age-related survival differences.
"fare"| Provides information about the fare paid by passengers.
"sibsp"| Represents family connections through siblings and spouses aboard.

⚙️ Data Preparation Workflow

I implemented the following preprocessing steps:

1. Handling Missing Values

- Used median imputation for numerical features.
- Used most-frequent imputation for categorical features.

2. Categorical Encoding

Applied One-Hot Encoding to convert the text-based "sex" feature into numerical columns.

3. Feature Scaling

Used StandardScaler to standardize numerical features and bring them onto a comparable scale.

4. Train-Test Split

Divided the dataset into:

- 80% Training Data
- 20% Testing Data

Used stratified splitting to maintain the target class distribution.

5. Data Validation

Checked the processed datasets for missing values and verified their final dimensions.

📈 Final Results

Parameter| Result
Training samples| 712
Testing samples| 179
Selected original features| 5
Processed features| 6
Missing values after preprocessing| 0

🛠️ Tools & Technologies

- Python — Data preparation and processing
- Google Colab — Development environment
- Pandas & NumPy — Data handling and numerical operations
- Scikit-learn — Imputation, encoding, scaling and splitting
- Seaborn — Dataset source

💻 Google Colab Notebook

"Open My Week 2 – Titanic Data Preparation Notebook" (https://colab.research.google.com/drive/1JSlt0YgCn5c1_Rzbq7C6AXBeExDZZTWD?usp=sharing)

📁 Project Deliverables

- Week 2 Report: Detailed documentation of the preprocessing workflow, code, explanations, and results.
- README.md: Project overview, methodology, tools, and outcomes.

📚 Key Learning Outcomes

This task helped me strengthen my understanding of the data preparation stage in a machine learning workflow. I gained practical experience in handling missing data, encoding categorical variables, scaling numerical features, and separating training and testing datasets.

One important takeaway was learning to fit preprocessing transformations on training data only and then apply them to testing data to avoid data leakage.

---

Internship: Machine Learning
Task: Week 02 — Prepare the Data
