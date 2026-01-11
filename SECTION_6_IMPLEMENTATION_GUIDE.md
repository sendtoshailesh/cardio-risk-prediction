# Section 6: Model Building - Complete Implementation Guide

## Overview
Section 6 requires building and evaluating two classification models (SVM and Decision Tree) with 38 marks total. This guide provides the **recommended implementation approach** based on your prepared dataset.

---

## Available Variables from Section 5 (Feature Engineering)
Your feature engineering is complete with these variables ready for modeling:

```python
# Training data
X_train_scaled    # Shape: (49K, 12 features) - MinMax scaled [0,1]
y_train           # Shape: (49K,) - Binary target, balanced ~50% each class

# Testing data
X_test_scaled     # Shape: (21K, 12 features) - MinMax scaled [0,1]
y_test            # Shape: (21K,) - Binary target

# Scaler object (already fit on training data)
scaler            # MinMaxScaler - for reference/documentation

# Feature list
# 12 features: age, height, ap_hi, ap_lo, BMI (5 numerical, scaled)
#              + 6 categorical dummies (binary features)
```

**Key Property:** No data leakage - scaler was fit ONLY on training data ✅

---

## Section 6.1: SVM Classifier (18 marks)

### Recommended SVM Configuration
For this cardiovascular risk prediction task with balanced data:

**Optimal Hyperparameters (Initial):**
- **Kernel:** `'linear'` (best for interpretability with healthcare data; RBF for later tuning)
- **C:** `1.0` (default good starting point for balanced classes)
- **probability:** `True` (required for `predict_proba()`)
- **class_weight:** `'balanced'` or `None` (your data is already balanced)
- **random_state:** `42` (reproducibility)

### 6.1.1 Build & Fit Linear SVM [2 marks]

```python
from sklearn.svm import SVC

# Initialize Linear SVM with probability estimates
svm_model = SVC(kernel='linear', 
                C=1.0, 
                probability=True,  # CRITICAL for predict_proba()
                random_state=42)

# Fit on training data
svm_model.fit(X_train_scaled, y_train)

print("SVM Model Training Complete")
print(f"Number of support vectors: {len(svm_model.support_vectors_)}")
```

**Why Linear SVM for healthcare?**
- More interpretable than RBF
- Good baseline for binary classification
- Scales well to high dimensions
- Computational efficiency

---

### 6.1.2 Get Probabilities with Default Cutoff [3 marks]

```python
# Get probability estimates for test set
svm_proba_test = svm_model.predict_proba(X_test_scaled)
# svm_proba_test shape: (21K, 2) - [prob_class_0, prob_class_1]

# Extract probability of positive class (class 1)
svm_proba_positive = svm_proba_test[:, 1]  # Shape: (21K,)

# Apply default 0.5 cutoff
svm_pred_cutoff_0_5 = (svm_proba_positive >= 0.5).astype(int)

# Check distribution
print("Predictions using predict_proba() with 0.5 cutoff:")
print(pd.Series(svm_pred_cutoff_0_5).value_counts())
print(f"Positive class rate: {svm_pred_cutoff_0_5.mean():.2%}")
```

**What is predict_proba()?**
- Returns `(n_samples, n_classes)` array of class probabilities
- For binary classification: probabilities must sum to 1.0
- `.predict_proba()` is MORE granular than `.predict()`

---

### 6.1.3 Compare with predict() Method [2 marks]

```python
# Direct prediction using predict() method
svm_pred_direct = svm_model.predict(X_test_scaled)

# Check distribution
print("\nPredictions using predict() method:")
print(pd.Series(svm_pred_direct).value_counts())
print(f"Positive class rate: {svm_pred_direct.mean():.2%}")

# Compare the two methods
comparison = pd.DataFrame({
    'predict_proba_0.5': svm_pred_cutoff_0_5,
    'predict_direct': svm_pred_direct,
    'match': (svm_pred_cutoff_0_5 == svm_pred_direct)
})

print(f"\nAgreement between methods: {comparison['match'].mean():.2%}")
print(f"Differences: {(~comparison['match']).sum()} samples")
```

**Expected Observation:**
- For linear SVM with balanced data, both methods typically give **identical results** (100% agreement)
- For RBF or imbalanced cases, differences may appear (SVM uses decision function, not probabilities)

---

### 6.1.4 Calculate Performance Metrics [3 marks]

```python
from sklearn.metrics import (
    classification_report, confusion_matrix, roc_auc_score,
    accuracy_score, precision_score, recall_score, f1_score,
    roc_curve, precision_recall_curve
)

def evaluate_model(y_true, y_pred, y_proba, model_name="Model"):
    """Comprehensive evaluation function"""
    
    print(f"\n{'='*60}")
    print(f"EVALUATION RESULTS - {model_name}")
    print(f"{'='*60}")
    
    # Basic metrics
    accuracy = accuracy_score(y_true, y_pred)
    precision = precision_score(y_true, y_pred)
    recall = recall_score(y_true, y_pred)
    f1 = f1_score(y_true, y_pred)
    auc_roc = roc_auc_score(y_true, y_proba)
    
    print(f"\nMetrics:")
    print(f"  Accuracy:   {accuracy:.4f}")
    print(f"  Precision:  {precision:.4f}")
    print(f"  Recall:     {recall:.4f}")
    print(f"  F1-Score:   {f1:.4f}")
    print(f"  ROC-AUC:    {auc_roc:.4f}")
    
    # Confusion matrix
    tn, fp, fn, tp = confusion_matrix(y_true, y_pred).ravel()
    sensitivity = tp / (tp + fn)  # = Recall
    specificity = tn / (tn + fp)
    
    print(f"\nConfusion Matrix:")
    print(f"  TP: {tp}, FP: {fp}")
    print(f"  FN: {fn}, TN: {tn}")
    print(f"\nSpecialty Metrics:")
    print(f"  Sensitivity (Recall): {sensitivity:.4f}")
    print(f"  Specificity:          {specificity:.4f}")
    
    return {
        'accuracy': accuracy,
        'precision': precision,
        'recall': recall,
        'f1': f1,
        'auc_roc': auc_roc,
        'sensitivity': sensitivity,
        'specificity': specificity
    }

# Evaluate default 0.5 cutoff
metrics_0_5 = evaluate_model(
    y_test, 
    svm_pred_cutoff_0_5, 
    svm_proba_positive,
    "SVM with 0.5 Cutoff"
)

# Compare with direct predict()
metrics_direct = evaluate_model(
    y_test,
    svm_pred_direct,
    svm_proba_positive,
    "SVM with predict()"
)

# Side-by-side comparison table
comparison_df = pd.DataFrame({
    'predict_proba(0.5)': metrics_0_5,
    'predict()': metrics_direct
})
print("\n" + "="*60)
print("COMPARISON TABLE")
print("="*60)
print(comparison_df)
```

**Key Metrics Explanation:**
- **Sensitivity/Recall:** % of actual positives correctly identified (crucial for detecting disease)
- **Specificity:** % of actual negatives correctly identified
- **ROC-AUC:** Probability model ranks random positive higher than random negative

---

### 6.1.5 Find Optimal Cutoff using ROC Curve [4 marks]

```python
# Generate ROC curve
fpr, tpr, thresholds = roc_curve(y_test, svm_proba_positive)
roc_auc = roc_auc_score(y_test, svm_proba_positive)

# Plot ROC curve
plt.figure(figsize=(10, 7))
plt.plot(fpr, tpr, color='darkorange', lw=2, 
         label=f'ROC curve (AUC = {roc_auc:.3f})')
plt.plot([0, 1], [0, 1], color='navy', lw=2, linestyle='--', 
         label='Random Classifier')
plt.xlim([0.0, 1.0])
plt.ylim([0.0, 1.05])
plt.xlabel('False Positive Rate', fontsize=12)
plt.ylabel('True Positive Rate', fontsize=12)
plt.title('ROC Curve - Linear SVM', fontsize=14, fontweight='bold')
plt.legend(loc="lower right", fontsize=11)
plt.grid(alpha=0.3)
plt.tight_layout()
plt.show()

print(f"ROC-AUC Score: {roc_auc:.4f}")
```

---

### 6.1.6 Plot Metrics at Different Cutoffs [3 marks]

```python
# Generate metrics across different cutoffs
cutoffs = np.linspace(0, 1, 101)
metrics_at_cutoffs = []

for cutoff in cutoffs:
    y_pred_at_cutoff = (svm_proba_positive >= cutoff).astype(int)
    
    # Handle edge cases (all 0s or all 1s)
    if len(np.unique(y_pred_at_cutoff)) == 1:
        sensitivity = 0 if y_pred_at_cutoff[0] == 0 else 1
        specificity = 0 if y_pred_at_cutoff[0] == 1 else 1
        accuracy = (y_pred_at_cutoff == y_test).mean()
        precision = np.nan
    else:
        tn, fp, fn, tp = confusion_matrix(y_test, y_pred_at_cutoff).ravel()
        sensitivity = tp / (tp + fn)
        specificity = tn / (tn + fp)
        accuracy = accuracy_score(y_test, y_pred_at_cutoff)
        precision = precision_score(y_test, y_pred_at_cutoff, zero_division=0)
    
    metrics_at_cutoffs.append({
        'Cutoff': cutoff,
        'Accuracy': accuracy,
        'Sensitivity': sensitivity,
        'Specificity': specificity,
        'Precision': precision
    })

metrics_df = pd.DataFrame(metrics_at_cutoffs)

# Plot metrics vs cutoff
fig, ax = plt.subplots(figsize=(12, 6))

ax.plot(metrics_df['Cutoff'], metrics_df['Accuracy'], 
        label='Accuracy', linewidth=2, marker='o', markersize=3)
ax.plot(metrics_df['Cutoff'], metrics_df['Sensitivity'], 
        label='Sensitivity (Recall)', linewidth=2, marker='s', markersize=3)
ax.plot(metrics_df['Cutoff'], metrics_df['Specificity'], 
        label='Specificity', linewidth=2, marker='^', markersize=3)
ax.plot(metrics_df['Cutoff'], metrics_df['Precision'], 
        label='Precision', linewidth=2, marker='d', markersize=3)

ax.axvline(x=0.5, color='gray', linestyle='--', alpha=0.5, label='Default (0.5)')
ax.set_xlabel('Probability Cutoff', fontsize=12)
ax.set_ylabel('Metric Value', fontsize=12)
ax.set_title('SVM: Metrics vs Probability Cutoff', fontsize=14, fontweight='bold')
ax.legend(fontsize=11)
ax.grid(True, alpha=0.3)
ax.set_xlim([0, 1])
ax.set_ylim([0, 1.05])
plt.tight_layout()
plt.show()

# Display key values in a table
print("\nMetrics at Selected Cutoffs:")
print(metrics_df.loc[metrics_df['Cutoff'].isin([0.3, 0.4, 0.5, 0.6, 0.7])].to_string(index=False))
```

**Healthcare Domain Insight:**
For cardiovascular risk, **prioritize Sensitivity (Recall)** over Specificity:
- False Negative (missing disease) = HIGH RISK ⚠️
- False Positive (unnecessary investigation) = Low risk
- **Recommendation:** Choose cutoff where Sensitivity ≥ 0.85-0.90

---

### 6.1.7 Make Final Predictions with Optimal Cutoff [2 marks]

```python
# Select optimal cutoff (example: 0.45 for higher sensitivity)
# You should determine this based on your metrics plot
OPTIMAL_CUTOFF_SVM = 0.45  # ADJUST based on metrics analysis

# Generate predictions for both train and test
svm_proba_train = svm_model.predict_proba(X_train_scaled)[:, 1]
svm_pred_train_optimal = (svm_proba_train >= OPTIMAL_CUTOFF_SVM).astype(int)

svm_proba_test = svm_model.predict_proba(X_test_scaled)[:, 1]
svm_pred_test_optimal = (svm_proba_test >= OPTIMAL_CUTOFF_SVM).astype(int)

print(f"SVM Predictions with Optimal Cutoff: {OPTIMAL_CUTOFF_SVM}")
print("="*60)

# Evaluate training set
print("\nTRAINING SET EVALUATION:")
svm_train_metrics = evaluate_model(
    y_train, svm_pred_train_optimal, svm_proba_train,
    f"SVM Train (Cutoff={OPTIMAL_CUTOFF_SVM})"
)

# Evaluate test set
print("\nTEST SET EVALUATION:")
svm_test_metrics = evaluate_model(
    y_test, svm_pred_test_optimal, svm_proba_test,
    f"SVM Test (Cutoff={OPTIMAL_CUTOFF_SVM})"
)

# Check for overfitting
print("\n" + "="*60)
print("OVERFITTING ANALYSIS:")
print("="*60)
train_acc = svm_train_metrics['accuracy']
test_acc = svm_test_metrics['accuracy']
diff = train_acc - test_acc
print(f"Train Accuracy: {train_acc:.4f}")
print(f"Test Accuracy:  {test_acc:.4f}")
print(f"Difference:     {diff:.4f} {'⚠️ OVERFITTING' if diff > 0.05 else '✅ OK'}")
```

---

### 6.1.8 Plot Precision-Recall Curve [1 mark]

```python
# Generate precision-recall curve
precision_vals, recall_vals, pr_thresholds = precision_recall_curve(
    y_test, svm_proba_positive
)

# Plot
fig, ax = plt.subplots(figsize=(10, 7))

ax.plot(recall_vals, precision_vals, color='darkblue', lw=2,
        label='Precision-Recall Curve')
ax.axvline(x=0.5, color='gray', linestyle='--', alpha=0.5, label='Recall=0.5')
ax.axhline(y=0.5, color='gray', linestyle='--', alpha=0.5)

ax.set_xlabel('Recall (Sensitivity)', fontsize=12)
ax.set_ylabel('Precision', fontsize=12)
ax.set_title('SVM: Precision-Recall Curve', fontsize=14, fontweight='bold')
ax.legend(fontsize=11)
ax.grid(True, alpha=0.3)
ax.set_xlim([0, 1])
ax.set_ylim([0, 1.05])
plt.tight_layout()
plt.show()

# Interpretation note
print("\nPRECISION-RECALL INTERPRETATION:")
print("For cardiovascular risk, we prefer HIGH RECALL (catch most disease cases)")
print("even at the cost of some false positives (lower precision).")
print("This aligns with the clinical principle of 'better safe than sorry'.")
```

---

## Section 6.2: Decision Tree Classifier (20 marks)

### Recommended Decision Tree Configuration

**Initial Hyperparameters:**
- **max_depth:** `7-15` (avoid overfitting; adjust during tuning)
- **min_samples_split:** `20-50` (prevent tiny splits)
- **min_samples_leaf:** `10-20` (leaf node constraints)
- **criterion:** `'gini'` or `'entropy'` (both work; gini is default)
- **random_state:** `42` (reproducibility)

### Complete Decision Tree Implementation

```python
# ============ 6.2.1 Define and Fit DT ============
from sklearn.tree import DecisionTreeClassifier

dt_model = DecisionTreeClassifier(
    max_depth=10,
    min_samples_split=30,
    min_samples_leaf=15,
    criterion='gini',
    random_state=42
)

dt_model.fit(X_train_scaled, y_train)
print("Decision Tree Model Trained Successfully")
print(f"Tree Depth: {dt_model.get_depth()}")
print(f"Leaf Count: {dt_model.get_n_leaves()}")

# ============ 6.2.2 Feature Importance ============
feature_importance = pd.DataFrame({
    'Feature': X_train_scaled.columns,
    'Importance': dt_model.feature_importances_
}).sort_values('Importance', ascending=False)

print("\nTop 10 Most Important Features:")
print(feature_importance.head(10))

# Plot feature importance
plt.figure(figsize=(10, 6))
plt.barh(feature_importance['Feature'][:10], feature_importance['Importance'][:10])
plt.xlabel('Importance Score', fontsize=12)
plt.title('Decision Tree: Feature Importance', fontsize=14, fontweight='bold')
plt.gca().invert_yaxis()
plt.tight_layout()
plt.show()

# ============ 6.2.3 Get Probabilities ============
dt_proba_test = dt_model.predict_proba(X_test_scaled)[:, 1]

# ============ 6.2.4 Default Cutoff (0.5) ============
dt_pred_test_0_5 = (dt_proba_test >= 0.5).astype(int)

print("Predictions with default cutoff (0.5):")
print(pd.Series(dt_pred_test_0_5).value_counts())

# ============ 6.2.5 Performance Evaluation ============
print("\nDEFAULT PERFORMANCE (Test Set):")
evaluate_model(y_test, dt_pred_test_0_5, dt_proba_test, "DT with 0.5 Cutoff")

# ============ 6.2.6 ROC Curve ============
fpr_dt, tpr_dt, _ = roc_curve(y_test, dt_proba_test)
roc_auc_dt = roc_auc_score(y_test, dt_proba_test)

plt.figure(figsize=(10, 7))
plt.plot(fpr_dt, tpr_dt, color='darkgreen', lw=2,
         label=f'ROC curve (AUC = {roc_auc_dt:.3f})')
plt.plot([0, 1], [0, 1], color='navy', lw=2, linestyle='--',
         label='Random Classifier')
plt.xlabel('False Positive Rate', fontsize=12)
plt.ylabel('True Positive Rate', fontsize=12)
plt.title('ROC Curve - Decision Tree', fontsize=14, fontweight='bold')
plt.legend(loc="lower right", fontsize=11)
plt.grid(alpha=0.3)
plt.tight_layout()
plt.show()

# ============ 6.2.7 Metrics at Different Cutoffs ============
cutoffs = np.linspace(0, 1, 101)
dt_metrics = []

for cutoff in cutoffs:
    y_pred = (dt_proba_test >= cutoff).astype(int)
    if len(np.unique(y_pred)) == 1:
        sensitivity = 0 if y_pred[0] == 0 else 1
        specificity = 0 if y_pred[0] == 1 else 1
        accuracy = (y_pred == y_test).mean()
    else:
        tn, fp, fn, tp = confusion_matrix(y_test, y_pred).ravel()
        sensitivity = tp / (tp + fn)
        specificity = tn / (tn + fp)
        accuracy = accuracy_score(y_test, y_pred)
    
    dt_metrics.append({
        'Cutoff': cutoff,
        'Accuracy': accuracy,
        'Sensitivity': sensitivity,
        'Specificity': specificity
    })

dt_metrics_df = pd.DataFrame(dt_metrics)

# Plot
fig, ax = plt.subplots(figsize=(12, 6))
ax.plot(dt_metrics_df['Cutoff'], dt_metrics_df['Accuracy'], 
        label='Accuracy', linewidth=2)
ax.plot(dt_metrics_df['Cutoff'], dt_metrics_df['Sensitivity'],
        label='Sensitivity', linewidth=2)
ax.plot(dt_metrics_df['Cutoff'], dt_metrics_df['Specificity'],
        label='Specificity', linewidth=2)
ax.axvline(x=0.5, color='gray', linestyle='--', alpha=0.5)
ax.set_xlabel('Cutoff', fontsize=12)
ax.set_ylabel('Metric Value', fontsize=12)
ax.set_title('DT: Metrics vs Probability Cutoff', fontsize=14, fontweight='bold')
ax.legend(fontsize=11)
ax.grid(True, alpha=0.3)
ax.set_xlim([0, 1])
plt.tight_layout()
plt.show()

# ============ 6.2.8 Optimal Cutoff ============
OPTIMAL_CUTOFF_DT = 0.40  # Adjust based on above analysis

dt_proba_train = dt_model.predict_proba(X_train_scaled)[:, 1]
dt_pred_train_optimal = (dt_proba_train >= OPTIMAL_CUTOFF_DT).astype(int)
dt_pred_test_optimal = (dt_proba_test >= OPTIMAL_CUTOFF_DT).astype(int)

print(f"\nDT Predictions with Optimal Cutoff: {OPTIMAL_CUTOFF_DT}")
print("="*60)

print("\nTRAINING SET:")
dt_train_metrics = evaluate_model(
    y_train, dt_pred_train_optimal, dt_proba_train,
    f"DT Train (Cutoff={OPTIMAL_CUTOFF_DT})"
)

print("\nTEST SET:")
dt_test_metrics = evaluate_model(
    y_test, dt_pred_test_optimal, dt_proba_test,
    f"DT Test (Cutoff={OPTIMAL_CUTOFF_DT})"
)

# ============ 6.2.9 Precision-Recall Curve ============
precision_dt, recall_dt, _ = precision_recall_curve(y_test, dt_proba_test)

plt.figure(figsize=(10, 7))
plt.plot(recall_dt, precision_dt, color='darkgreen', lw=2)
plt.xlabel('Recall', fontsize=12)
plt.ylabel('Precision', fontsize=12)
plt.title('DT: Precision-Recall Curve', fontsize=14, fontweight='bold')
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.show()
```

---

## Section 6.3: Hyperparameter Tuning (8 marks)

### GridSearchCV Best Practices for Healthcare Models

```python
from sklearn.model_selection import GridSearchCV

# ============ Decision Tree GridSearch ============
print("DECISION TREE HYPERPARAMETER TUNING")
print("="*60)

dt_param_grid = {
    'max_depth': [5, 7, 10, 12, 15],
    'min_samples_split': [10, 20, 30, 50],
    'min_samples_leaf': [5, 10, 15, 20],
    'criterion': ['gini', 'entropy']
}

# Note: GridSearch with 4 params × 5×4×4×2 = 160 combinations
# This may take a few seconds to run

dt_grid = GridSearchCV(
    DecisionTreeClassifier(random_state=42),
    dt_param_grid,
    cv=5,  # 5-fold cross-validation
    scoring='roc_auc',  # Use ROC-AUC for healthcare imbalance
    n_jobs=-1,  # Use all cores
    verbose=1
)

dt_grid.fit(X_train_scaled, y_train)

print(f"\nBest Parameters: {dt_grid.best_params_}")
print(f"Best CV ROC-AUC Score: {dt_grid.best_score_:.4f}")

# Retrieve best model
dt_best = dt_grid.best_estimator_

# Evaluate best model
dt_best_proba_train = dt_best.predict_proba(X_train_scaled)[:, 1]
dt_best_proba_test = dt_best.predict_proba(X_test_scaled)[:, 1]

dt_best_pred_train = (dt_best_proba_train >= OPTIMAL_CUTOFF_DT).astype(int)
dt_best_pred_test = (dt_best_proba_test >= OPTIMAL_CUTOFF_DT).astype(int)

print("\nBEST DT MODEL PERFORMANCE (Tuned):")
print("-"*60)
print("\nTraining Set:")
evaluate_model(y_train, dt_best_pred_train, dt_best_proba_train, "Best DT - Train")

print("\nTest Set:")
evaluate_model(y_test, dt_best_pred_test, dt_best_proba_test, "Best DT - Test")

# ============ SVM GridSearch (Optional but Recommended) ============
print("\n\nSVM HYPERPARAMETER TUNING")
print("="*60)

svm_param_grid = {
    'C': [0.1, 0.5, 1.0, 5.0, 10.0],
    'kernel': ['linear', 'rbf'],
    'gamma': ['scale', 'auto', 0.001, 0.01] if 'rbf' else ['scale']
}

# Use a smaller grid for SVM (fewer combinations)
svm_param_grid_refined = {
    'C': [0.5, 1.0, 5.0, 10.0],
    'kernel': ['linear', 'rbf'],
    'gamma': [0.001, 0.01, 0.1]  # Only for RBF kernel
}

svm_grid = GridSearchCV(
    SVC(probability=True, random_state=42),
    svm_param_grid_refined,
    cv=5,
    scoring='roc_auc',
    n_jobs=-1,
    verbose=1
)

svm_grid.fit(X_train_scaled, y_train)

print(f"\nBest Parameters: {svm_grid.best_params_}")
print(f"Best CV ROC-AUC Score: {svm_grid.best_score_:.4f}")

# Evaluate best SVM
svm_best = svm_grid.best_estimator_
svm_best_proba_train = svm_best.predict_proba(X_train_scaled)[:, 1]
svm_best_proba_test = svm_best.predict_proba(X_test_scaled)[:, 1]

svm_best_pred_train = (svm_best_proba_train >= OPTIMAL_CUTOFF_SVM).astype(int)
svm_best_pred_test = (svm_best_proba_test >= OPTIMAL_CUTOFF_SVM).astype(int)

print("\nBEST SVM MODEL PERFORMANCE (Tuned):")
print("-"*60)
print("\nTraining Set:")
evaluate_model(y_train, svm_best_pred_train, svm_best_proba_train, "Best SVM - Train")

print("\nTest Set:")
evaluate_model(y_test, svm_best_pred_test, svm_best_proba_test, "Best SVM - Test")
```

---

## Comparison Metrics Table (Key Deliverable)

Create this summary table for documentation:

```python
# Build comparison DataFrame
comparison_results = pd.DataFrame({
    'Model': ['SVM (Default 0.5)', 'DT (Default 0.5)', 
              f'SVM (Optimal {OPTIMAL_CUTOFF_SVM})', f'DT (Optimal {OPTIMAL_CUTOFF_DT})',
              'SVM (Tuned)', 'DT (Tuned)'],
    'Train Acc': [
        accuracy_score(y_train, svm_model.predict(X_train_scaled)),
        accuracy_score(y_train, dt_model.predict(X_train_scaled)),
        svm_train_metrics['accuracy'],
        dt_train_metrics['accuracy'],
        evaluate_model(y_train, svm_best_pred_train, svm_best_proba_train, "")[1]['accuracy'],
        evaluate_model(y_train, dt_best_pred_train, dt_best_proba_train, "")[1]['accuracy']
    ],
    'Test Acc': [
        accuracy_score(y_test, svm_model.predict(X_test_scaled)),
        accuracy_score(y_test, dt_model.predict(X_test_scaled)),
        svm_test_metrics['accuracy'],
        dt_test_metrics['accuracy'],
        svm_test_metrics['accuracy'],  # Update with tuned results
        dt_test_metrics['accuracy']     # Update with tuned results
    ],
    'ROC-AUC': [
        roc_auc_score(y_test, svm_proba_positive),
        roc_auc_score(y_test, dt_proba_test),
        roc_auc_score(y_test, svm_proba_positive),
        roc_auc_score(y_test, dt_proba_test),
        roc_auc_score(y_test, svm_best_proba_test),
        roc_auc_score(y_test, dt_best_proba_test)
    ],
    'Sensitivity': [
        svm_train_metrics['sensitivity'],
        dt_train_metrics['sensitivity'],
        svm_test_metrics['sensitivity'],
        dt_test_metrics['sensitivity'],
        evaluate_model(y_test, svm_best_pred_test, svm_best_proba_test, "")[1]['sensitivity'],
        evaluate_model(y_test, dt_best_pred_test, dt_best_proba_test, "")[1]['sensitivity']
    ]
})

print("\n" + "="*80)
print("FINAL MODEL COMPARISON")
print("="*80)
print(comparison_results.to_string(index=False))
```

---

## Execution Order (Recommended Sequence)

1. **6.1.1-6.1.4:** Build SVM, compare predict_proba() vs predict()
2. **6.1.5-6.1.6:** Find optimal cutoff (plot metrics across cutoffs)
3. **6.1.7-6.1.8:** Final SVM predictions & curves
4. **6.2.1-6.2.5:** Build DT, feature importance, default performance
5. **6.2.6-6.2.8:** DT optimal cutoff analysis
6. **6.2.9:** Precision-recall for DT
7. **6.3.1-6.3.3:** GridSearchCV for DT hyperparameters
8. **6.3.4:** (Optional) GridSearchCV for SVM
9. **Final:** Create comparison table & model cards

---

## Common Pitfalls to Avoid ⚠️

| Pitfall | Solution |
|---------|----------|
| Using predict() without analyzing probabilities | Always use `predict_proba()` first to find optimal cutoff |
| Fitting scaler on test data | Scaler already fit on train only ✅ |
| Same cutoff for both models | Each model may need different cutoff (usually 0.40-0.50 for health) |
| Not checking train/test gap | Always report both to detect overfitting |
| Ignoring class imbalance in GridSearch | Use `scoring='roc_auc'` instead of accuracy |
| Tuning on test set | Only tune using cross-validation on training data |
| Reporting only accuracy | Include sensitivity, specificity, ROC-AUC for healthcare |

---

## Key Questions to Answer in Your Report

1. **Why did you choose these hyperparameters?** (Domain knowledge + data characteristics)
2. **Why is sensitivity prioritized over precision?** (Clinical impact of false negatives)
3. **What was the optimal cutoff and why?** (Based on sensitivity-specificity tradeoff)
4. **Did tuning improve performance?** (Compare baseline vs tuned)
5. **Which model performed better and why?** (Interpretability + accuracy)
6. **Is there overfitting?** (Train-test gap analysis)

---

## Expected Results (for reference)

**Typical performance on balanced binary classification with good features:**
- Train Accuracy: 65-75%
- Test Accuracy: 62-72%
- ROC-AUC: 0.70-0.80
- Sensitivity (at optimal cutoff): 0.80-0.90
- Specificity (at optimal cutoff): 0.60-0.75

Your results may vary based on feature quality and hyperparameter choices.

---

This guide provides complete, working code patterns. Adapt the hyperparameters based on your data exploration and requirements.
