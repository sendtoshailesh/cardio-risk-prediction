# CardioRisk Prediction: Exploratory Data Analysis - Key Findings

**Project:** Model Selection Assignment - Cardio Risk Prediction  
**Date:** January 9, 2026  
**Dataset:** health_data.csv (68,754 rows × 13 columns after cleaning)

---

## 1. DATA OVERVIEW & CLEANING SUMMARY

### Initial Dataset
- **Original size:** 70,000 rows × 14 columns
- **After removing 'Unnamed: 0':** 70,000 rows × 13 columns

### Data Cleaning Results
- **Invalid blood pressure values:** 1,219 rows removed (ap_hi or ap_lo outside 30-300 mmHg range)
- **Invalid height values:** 26 rows removed (height < 100 cm)
- **Invalid weight values:** 1 row removed (weight < 20 kg)
- **Total rows removed:** 1,246 (1.78% data loss)
- **Final cleaned dataset:** 68,754 rows × 13 columns

### Unit Conversions Applied
- **Age:** Converted from days to years (range: 29.56 - 64.92 years)
- **Height:** Converted from cm to meters (range: 1.00 - 2.50 m)

### Data Types
- **Numerical (float64):** id, age, height, weight, ap_hi, ap_lo (6 columns)
- **Categorical (int64):** gender, cholesterol, gluc, smoke, alco, active, cardio (7 columns)
- **No missing values** in entire dataset

---

## 2. TARGET VARIABLE ANALYSIS

### Class Distribution
- **Class 0 (No Disease):** 34,726 samples (50.51%)
- **Class 1 (Disease):** 34,028 samples (49.49%)
- **Status:** ✅ **BALANCED dataset** - excellent for classification modeling

### Implication
The balanced target variable eliminates the need for class weighting or resampling techniques. Both classes are equally represented, which is ideal for model training.

---

## 3. NUMERICAL FEATURES ANALYSIS (Section 3.1.1)

### Feature Distributions

#### **Age (years)**
- **Mean:** 53.29 years
- **Std Dev:** 6.76 years
- **Range:** 29.56 - 64.92 years
- **Distribution:** Approximately normal/slightly right-skewed
- **Relationship with cardio:** Positive correlation (0.24) - older individuals at higher risk

#### **Height (meters)**
- **Mean:** 1.64 m
- **Std Dev:** 0.08 m
- **Range:** 1.00 - 2.50 m
- **Distribution:** Normal distribution (after cleaning outliers)
- **Relationship with cardio:** Very weak negative correlation (-0.01) - NOT a strong predictor

#### **Weight (kg)**
- **Mean:** 74.12 kg
- **Std Dev:** 14.31 kg
- **Range:** 21 - 200 kg
- **Distribution:** Right-skewed (few overweight individuals)
- **Relationship with cardio:** Weak positive correlation (0.18) - modest predictor

#### **Systolic BP (ap_hi, mmHg)**
- **Mean:** 126.62 mmHg
- **Std Dev:** 16.76 mmHg
- **Range:** 60 - 240 mmHg
- **Distribution:** Heavily right-skewed with peak at ~120 mmHg
- **Relationship with cardio:** **STRONG positive correlation (0.43)** - excellent predictor ⭐

#### **Diastolic BP (ap_lo, mmHg)**
- **Mean:** 81.38 mmHg
- **Std Dev:** 9.69 mmHg
- **Range:** 30 - 190 mmHg
- **Distribution:** Right-skewed with peak at ~80 mmHg
- **Relationship with cardio:** Moderate positive correlation (0.33) - good predictor

### Key Finding
**Blood pressure is the strongest numerical predictor of cardiovascular disease risk.** Both systolic and diastolic BP show clear separation between disease and no-disease groups.

---

## 4. CATEGORICAL FEATURES ANALYSIS (Section 3.1.2)

### Feature Distributions & Disease Proportions

#### **Gender**
- **Distribution:** Female (0): 44,778 (65.1%), Male (1): 23,976 (34.9%)
- **Imbalanced:** More females in dataset
- **Disease risk by gender:**
  - Female (0): ~52% disease risk
  - Male (1): ~45% disease risk
- **Finding:** Females show higher disease prevalence in this dataset

#### **Cholesterol**
- **Distribution:** Normal (0): 51,556 (74.9%), Above normal (1): 9,314 (13.5%), Well above normal (2): 7,884 (11.5%)
- **Disease risk by level:**
  - Normal (0): ~42% disease risk
  - Above normal (1): ~60% disease risk
  - Well above normal (2): ~63% disease risk
- **Finding:** ✅ **Strong predictor** - higher cholesterol = higher disease risk

#### **Glucose (gluc)**
- **Distribution:** Normal (0): 58,446 (84.9%), Above normal (1): 5,074 (7.4%), Well above normal (2): 5,234 (7.6%)
- **Disease risk by level:**
  - Normal (0): ~47% disease risk
  - Above normal (1): ~56% disease risk
  - Well above normal (2): ~59% disease risk
- **Finding:** ✅ **Moderate predictor** - glucose elevation correlates with higher disease risk

#### **Smoking Status**
- **Distribution:** Non-smoker (0): 62,704 (91.1%), Smoker (1): 6,050 (8.8%)
- **Disease risk by status:**
  - Non-smoker (0): ~49% disease risk
  - Smoker (1): ~51% disease risk
- **Finding:** ⚠️ **Weak predictor** - surprisingly small difference

#### **Alcohol Consumption**
- **Distribution:** No (0): 65,066 (94.6%), Yes (1): 3,688 (5.4%)
- **Disease risk by status:**
  - No alcohol (0): ~49% disease risk
  - Alcohol consumption (1): ~51% disease risk
- **Finding:** ⚠️ **Very weak predictor** - minimal impact on disease risk

#### **Physical Activity**
- **Distribution:** Active (1): 55,237 (80.3%), Inactive (0): 13,517 (19.7%)
- **Disease risk by status:**
  - Inactive (0): ~53% disease risk
  - Active (1): ~47% disease risk
- **Finding:** ⚠️ **Weak predictor** - slight protective effect of activity (opposite of expected)

---

## 5. CORRELATION ANALYSIS (Section 3.2.1)

### Correlation Matrix Findings

#### **Correlations with Target (cardio)**
| Feature | Correlation | Strength |
|---------|-------------|----------|
| ap_hi (Systolic BP) | 0.425 | **Strong** ⭐ |
| ap_lo (Diastolic BP) | 0.335 | Moderate |
| age | 0.239 | Weak-to-Moderate |
| weight | 0.180 | Weak |
| height | -0.012 | None |

#### **High Correlations Between Features** (> 0.5)
| Feature 1 | Feature 2 | Correlation | Implication |
|-----------|-----------|------------|-------------|
| ap_hi | ap_lo | 0.697 | **MULTICOLLINEARITY** ⚠️ High BP correlation expected but watch in modeling |

### Implications for Feature Engineering
1. **ap_hi & ap_lo multicollinearity:** Consider removing one or creating a composite (e.g., mean BP)
2. **Weight & height correlation:** Will be addressed when creating BMI feature
3. **Low height correlation with target:** May be less important in final model

---

## 6. BIVARIATE ANALYSIS: TARGET VARIABLE RELATIONSHIPS

### Disease Separation by Numerical Features

#### **Key Observations (from overlapping histograms)**

1. **Age:**
   - Disease group slightly skewed toward **older ages**
   - Mean age with disease: 53.6 years
   - Mean age without disease: 53.0 years
   - Difference: +0.6 years (modest effect)

2. **Blood Pressure (ap_hi & ap_lo):**
   - **CLEAREST SEPARATION** between disease/no-disease groups
   - Disease group: Peak BP ~130-140 mmHg
   - No-disease group: Peak BP ~110-120 mmHg
   - Patients with disease have **systematically higher BP** ✅

3. **Height:**
   - **Minimal separation** between groups
   - Nearly identical distributions
   - Confirms weak negative correlation

4. **Weight:**
   - Slight right shift in disease group
   - Disease group: Peak ~75-80 kg
   - No-disease group: Peak ~70-75 kg
   - Modest difference (~5 kg average)

---

## 7. VISUAL QUALITY ASSESSMENT

### Color Representation Analysis
✅ **All visualizations are color-appropriate:**
- **Histograms (numerical features):** Single color (skyblue) - represents raw distribution correctly
- **Categorical bar plots:** Single color (coral) with clear labels
- **Target distribution:** Dual colors (green for 0, red for 1) - distinct and meaningful
- **Overlapping histograms (bivariate):** Green (no disease) and red (disease) - visually distinct with proper alpha transparency
- **Correlation heatmap:** Coolwarm color scheme - standard and appropriate for correlations

### Color-Legend Accuracy
⚠️ **Note on categorical distribution plots:**
- Some bars show multiple frequency values but appear as single color blocks
- This is **CORRECT** - the color represents a single category, and the black edge outlines show individual bar boundaries
- The labels on top of bars clarify exact counts
- **No correction needed**

---

## 8. KEY INSIGHTS FOR MODELING

### Strongest Predictors
1. **Systolic Blood Pressure (ap_hi)** - Correlation: 0.425
2. **Diastolic Blood Pressure (ap_lo)** - Correlation: 0.335
3. **Cholesterol level** - Clear disease risk escalation
4. **Age** - Weak-to-moderate positive effect

### Weak Predictors
- Height (almost no correlation)
- Smoking status (minimal difference)
- Alcohol consumption (minimal difference)
- Physical activity (weak and counterintuitive)

### Potential Issues to Address
1. **Multicollinearity:** ap_hi and ap_lo highly correlated (0.697)
   - Solution: Use one or create composite measure
2. **Feature Engineering Opportunities:**
   - BMI = weight / height² (good health metric)
   - Mean BP = (ap_hi + ap_lo) / 2 (reduce multicollinearity)
   - Age groups (categorical bins)

---

## 9. DATA QUALITY ASSESSMENT

### Strengths
✅ **Balanced target variable** (50.51% / 49.49%)  
✅ **No missing values** in cleaned dataset  
✅ **Clear separation** in key features (especially BP)  
✅ **Adequate sample size** (68,754 samples)  
✅ **Good feature variety** (numerical and categorical)

### Potential Weaknesses
⚠️ **Gender imbalance** (65% female vs 35% male) - may affect model generalization  
⚠️ **Categorical sparsity:** Some categories underrepresented
- Smokers: 8.8% (vs 91.2% non-smokers)
- Alcohol users: 5.4% (vs 94.6% non-users)

### Recommendations
1. Monitor performance across gender groups
2. Consider class weighting for underrepresented smoking/alcohol categories if needed
3. Apply stratified train-test split (preserve class balance)

---

## 10. NEXT STEPS

### Feature Engineering (Section 5)
- [ ] Create BMI feature
- [ ] Handle multicollinearity (ap_hi/ap_lo)
- [ ] Combine low-frequency categories
- [ ] Create dummy variables for categorical features
- [ ] Apply feature scaling (MinMaxScaler)

### Model Building (Section 6)
- [ ] Train SVM classifier (linear kernel)
- [ ] Train Decision Tree classifier
- [ ] Tune hyperparameters with GridSearchCV
- [ ] Optimize for recall (prioritize finding high-risk patients)

### Evaluation (Section 7)
- [ ] Compare model performance (accuracy, precision, recall, F1, AUC-ROC)
- [ ] Generate confusion matrices and ROC curves
- [ ] Select optimal decision threshold
- [ ] Create model cards for final report

---

## 11. STATISTICAL SUMMARY TABLE

| Metric | Value | Status |
|--------|-------|--------|
| **Total Samples** | 68,754 | - |
| **Disease Prevalence** | 49.49% | ✅ Balanced |
| **Missing Values** | 0 | ✅ None |
| **Strongest Predictor** | Systolic BP (r=0.425) | ✅ Good |
| **Target Separation** | Clear in BP features | ✅ Promising |
| **Multicollinearity Issues** | ap_hi/ap_lo (r=0.697) | ⚠️ To address |
| **Sample Size** | 68,754 | ✅ Adequate |
| **Feature Count** | 13 (after cleaning) | ✅ Sufficient |

---

**Document Last Updated:** January 9, 2026  
**Status:** Ready for Feature Engineering Phase
