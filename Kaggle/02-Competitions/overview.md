# Kaggle Competitions - Overview

## What are Kaggle Competitions?

Kaggle competitions are machine learning challenges where participants build predictive models to solve real-world problems. Companies, research institutions, and organizations host competitions offering prizes ranging from recognition to $1M+.

## Competition Structure

### Basic Flow

```
1. Problem Statement Released
         ↓
2. Train/Test Data Provided
         ↓
3. Participants Build Models
         ↓
4. Submit Predictions
         ↓
5. Ranked on Leaderboard
         ↓
6. Competition Ends
         ↓
7. Winners Announced
```

### Standard Components

**1. Data Files**
- `train.csv` - Training data with labels
- `test.csv` - Test data (predict these)
- `sample_submission.csv` - Submission format
- `data_description.txt` - Feature explanations

**2. Leaderboards**
- **Public LB** - Scored on 30-40% of test data (visible during competition)
- **Private LB** - Scored on remaining 60-70% (final rankings)

**3. Evaluation Metric**
Examples: Accuracy, F1, RMSE, AUC, Log Loss

**4. Timeline**
- Start date
- Entry deadline
- Final submission deadline

## Competition Types

### 1. Featured Competitions 🏆

**Characteristics:**
- Hosted by companies/organizations
- Large prize pools ($25K - $1M+)
- 2-6 month duration
- Real business problems
- Strict rules and verification

**Example:**
```
Google - Identify Contrails to Reduce Global Warming
├── Prize: $100,000
├── Duration: 3 months
├── Task: Image segmentation
└── Participants: 5,000+
```

**Prizes affect rankings:**
- Gold medals: Top 10
- Silver medals: Top 10-50
- Bronze medals: Top 50-100

### 2. Research Competitions 🔬

**Characteristics:**
- Academic/research focused
- Smaller prizes ($15K - $100K)
- Novel problems
- Published papers potential

**Focus:**
- Advancing ML research
- Exploring new techniques
- Academic collaboration

### 3. Getting Started Competitions 🎓

**Characteristics:**
- Beginner-friendly
- No prizes (medals don't count for ranking)
- Always open
- Tutorials available
- Large community support

**Classic Examples:**

**Titanic - ML from Disaster**
```python
# Predict passenger survival
# Binary classification
# Perfect first competition!
```

**House Prices - Advanced Regression**
```python
# Predict house prices
# Regression problem
# Learn feature engineering
```

**Digit Recognizer**
```python
# Classify handwritten digits (MNIST)
# Computer vision intro
# CNN practice
```

**NLP with Disaster Tweets**
```python
# Classify disaster-related tweets
# NLP fundamentals
# Text classification
```

### 4. Playground Competitions 🎮

**Characteristics:**
- Practice-focused
- Synthetic or classic datasets
- No prizes
- Experimental techniques encouraged

**Use for:**
- Testing new methods
- Learning specific techniques
- Quick experiments

## How to Participate

### Step 1: Join Competition

```
1. Click "Join Competition"
2. Accept rules
3. Gain access to data/notebooks
```

### Step 2: Understand the Problem

**Read carefully:**
- Problem description
- Evaluation metric
- Data description
- Rules (especially regarding external data, teams, submissions)

### Step 3: Download Data

**Via Website:**
```
Data tab → Download All
```

**Via API:**
```bash
kaggle competitions download -c competition-name
```

**In Notebook:**
```python
# Data automatically available at:
/kaggle/input/competition-name/
```

### Step 4: Explore Data

```python
import pandas as pd
import matplotlib.pyplot as plt

# Load data
train = pd.read_csv('/kaggle/input/competition-name/train.csv')
test = pd.read_csv('/kaggle/input/competition-name/test.csv')

# Explore
print(train.head())
print(train.info())
print(train.describe())

# Visualize
train['target'].hist()
plt.show()
```

### Step 5: Build Model

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import cross_val_score

# Prepare features
X = train.drop('target', axis=1)
y = train['target']

# Train model
model = RandomForestClassifier(n_estimators=100)
model.fit(X, y)

# Validate
scores = cross_val_score(model, X, y, cv=5)
print(f"CV Score: {scores.mean():.4f}")
```

### Step 6: Make Predictions

```python
# Predict on test set
predictions = model.predict(test)

# Create submission
submission = pd.DataFrame({
    'id': test['id'],
    'target': predictions
})

# Save
submission.to_csv('submission.csv', index=False)
```

### Step 7: Submit

**Via Website:**
```
1. Go to competition page
2. Click "Submit Predictions"
3. Upload submission.csv
4. Add description
5. Check leaderboard!
```

**Via API:**
```bash
kaggle competitions submit -c competition-name -f submission.csv -m "My first submission"
```

**Submission Limits:**
- Typically 5-10 submissions per day
- Choose wisely which to submit

### Step 8: Iterate

```python
# Review leaderboard score
# If lower than expected:
#   - Check for data leakage
#   - Validate metric calculation
#   - Improve model (features, hyperparameters)
#   - Try ensemble methods
```

## Competition Categories

### By Task Type

**Classification**
- Binary (2 classes)
- Multi-class (3+ classes)
- Multi-label (multiple tags per sample)

**Regression**
- Predict continuous values
- Time series forecasting

**Ranking**
- Order items by relevance
- Recommendation systems

**Segmentation**
- Image segmentation
- Object detection

**NLP**
- Text classification
- Question answering
- Translation

**Reinforcement Learning**
- Game playing
- Strategy optimization

## Evaluation Metrics

### Classification

**Accuracy**
```python
# Percentage correct
# Good for balanced datasets
```

**AUC-ROC**
```python
# Area under ROC curve
# Handles imbalanced data
# Common for binary classification
```

**F1 Score**
```python
# Harmonic mean of precision/recall
# Balances both metrics
```

**Log Loss**
```python
# Penalizes confident wrong predictions
# Encourages probability calibration
```

### Regression

**RMSE (Root Mean Squared Error)**
```python
# Penalizes large errors more
# Most common regression metric
```

**MAE (Mean Absolute Error)**
```python
# Average absolute difference
# Less sensitive to outliers
```

**R² Score**
```python
# Proportion of variance explained
# 1.0 is perfect, 0.0 is baseline
```

## Winning Strategies

### 1. Exploratory Data Analysis (EDA)

```python
# Understand data distribution
# Find patterns
# Identify outliers
# Discover feature relationships
```

**Key analyses:**
- Missing values
- Target distribution
- Feature correlations
- Categorical cardinality

### 2. Feature Engineering

```python
# Create new features from existing
# Examples:
# - Date → day, month, year, day_of_week
# - Text → length, word_count, sentiment
# - Numeric → bins, ratios, interactions
```

### 3. Cross-Validation

```python
from sklearn.model_selection import KFold

# NEVER trust single train/test split
# Use CV to validate model stability
kfold = KFold(n_splits=5, shuffle=True, random_state=42)
```

**Match competition setup:**
- Time series → Time-based split
- Groups → GroupKFold
- Stratified → Target distribution preserved

### 4. Model Selection

**Start simple:**
- Logistic Regression / Linear Regression
- Decision Trees
- Random Forest

**Then progress to:**
- Gradient Boosting (XGBoost, LightGBM, CatBoost)
- Neural Networks
- Specialized models (Transformers for NLP, CNNs for vision)

### 5. Hyperparameter Tuning

```python
from sklearn.model_selection import GridSearchCV

param_grid = {
    'n_estimators': [100, 200, 500],
    'max_depth': [5, 10, 15],
    'learning_rate': [0.01, 0.1, 0.3]
}

grid_search = GridSearchCV(model, param_grid, cv=5)
grid_search.fit(X, y)
```

### 6. Ensemble Methods

**Averaging:**
```python
# Combine multiple models
pred_final = (pred_model1 + pred_model2 + pred_model3) / 3
```

**Stacking:**
```python
# Train meta-model on predictions of base models
from sklearn.ensemble import StackingClassifier
```

**Blending:**
```python
# Weighted average of predictions
pred_final = 0.5*pred_model1 + 0.3*pred_model2 + 0.2*pred_model3
```

### 7. Avoid Overfitting

- Use cross-validation
- Regularization
- Early stopping
- Don't overfit to public leaderboard

### 8. Learn from Others

- Read discussion forums
- Study public notebooks
- Understand winning solutions after competition

## Team Competitions

### Benefits
- Combine different skills
- Share ideas and code
- More computational resources
- Higher chances of winning

### How to Team Up

**Methods:**
- Team formation forums
- Private messaging
- Link existing teams (merge)

**Limits:**
- Max team size: Usually 5
- Merge deadline: Typically 1-2 weeks before end

### Best Practices
- Clear role division
- Regular communication
- Version control (Git)
- Shared notebooks
- Document approaches

## Common Mistakes

### ❌ Data Leakage

```python
# BAD: Using test data information
all_data = pd.concat([train, test])
all_data['feature'] = all_data.groupby('category')['value'].transform('mean')

# GOOD: Only use train data
train['feature'] = train.groupby('category')['value'].transform('mean')
```

### ❌ Overfitting to Public LB

- Public LB is only 30-40% of test data
- Focus on solid CV strategy
- Don't chase every 0.001 improvement

### ❌ Not Reading Rules

- External data allowed?
- Team size limits
- Submission format requirements
- Code sharing restrictions

### ❌ Last Minute Submissions

- Deadlines are strict
- Allow buffer for upload issues
- Select final submissions in advance

### ❌ Ignoring CV

```python
# Public LB score != true performance
# Trust your CV over single submissions
```

## Post-Competition Learning

### After Competition Ends

**1. Read Winning Solutions**
- Posted in discussion forums
- Learn new techniques
- Understand what worked

**2. Compare Approaches**
- What did you miss?
- Which features were important?
- Better models/ensembles?

**3. Implement Learnings**
- Try winner's approach on your code
- Apply to next competition

## Example: Titanic Competition

### Complete Workflow

```python
# 1. Load data
train = pd.read_csv('/kaggle/input/titanic/train.csv')
test = pd.read_csv('/kaggle/input/titanic/test.csv')

# 2. Feature engineering
for df in [train, test]:
    df['FamilySize'] = df['SibSp'] + df['Parch'] + 1
    df['IsAlone'] = (df['FamilySize'] == 1).astype(int)
    df['Title'] = df['Name'].str.extract(' ([A-Za-z]+)\\.', expand=False)
    df['Age'].fillna(df['Age'].median(), inplace=True)
    df['Fare'].fillna(df['Fare'].median(), inplace=True)
    df['Embarked'].fillna(df['Embarked'].mode()[0], inplace=True)

# 3. Prepare features
features = ['Pclass', 'Sex', 'Age', 'Fare', 'FamilySize', 'IsAlone']
X = pd.get_dummies(train[features])
y = train['Survived']
X_test = pd.get_dummies(test[features])

# 4. Train model
from sklearn.ensemble import RandomForestClassifier
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X, y)

# 5. Predict and submit
predictions = model.predict(X_test)
submission = pd.DataFrame({
    'PassengerId': test['PassengerId'],
    'Survived': predictions
})
submission.to_csv('submission.csv', index=False)
```

## Resources

### Learning
- Competition tutorials (on each competition page)
- Winning solutions discussions
- Kaggle Learn courses
- Public notebooks with high votes

### Tools
- Kaggle Notebooks (free GPU/TPU)
- Local development
- Google Colab (backup)

### Community
- Discussion forums
- Slack/Discord channels
- Twitter #Kaggle

## Next Steps

1. [Explore competition types](./types.md) in detail
2. [Master participation workflow](./participation-guide.md)
3. [Study winning strategies](./winning-strategies.md)
4. [Access datasets](../03-Datasets/exploring-datasets.md)

---

**Start with "Titanic" and build from there. Good luck!** 🚢
