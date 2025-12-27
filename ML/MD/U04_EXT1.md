# Exam Answers: Machine Learning & Data Science

---

## Q1. Macro-average Precision, Recall, and F-score

### Step 1: Identify TP, FP, and FN

Confusion Matrix:
- **Rows:** Actual classes (A, B, C, D)
- **Columns:** Predicted classes (A, B, C, D)

#### Class A
- TP = 100  
- FP = 0  
- FN = 100  
- Precision = 100 / 100 = 1.00  
- Recall = 100 / 200 = 0.50  

#### Class B
- TP = 9  
- FP = 82  
- FN = 1  
- Precision = 9 / 91 ≈ 0.0989  
- Recall = 9 / 10 = 0.90  

#### Class C
- TP = 8  
- FP = 10  
- FN = 2  
- Precision = 8 / 18 ≈ 0.4444  
- Recall = 8 / 10 = 0.80  

#### Class D
- TP = 9  
- FP = 12  
- FN = 1  
- Precision = 9 / 21 ≈ 0.4286  
- Recall = 9 / 10 = 0.90  

---

### Step 2: Individual F1-scores

Formula:

$$
F1 = 2 \times \frac{P \times R}{P + R}
$$

- F1(A) ≈ 0.6667  
- F1(B) ≈ 0.1782  
- F1(C) ≈ 0.5714  
- F1(D) ≈ 0.5806  

---

### Step 3: Macro-Averages

**Macro Precision**

$$
\frac{1.00 + 0.0989 + 0.4444 + 0.4286}{4} \approx 0.4930
$$

**Macro Recall**

$$
\frac{0.50 + 0.90 + 0.80 + 0.90}{4} = 0.7750
$$

**Macro F-score**

$$
\frac{0.6667 + 0.1782 + 0.5714 + 0.5806}{4} \approx 0.4992
$$

---

## Q2. Techniques for Outlier Handling

Outliers are data points that differ significantly from other observations.

1. **Trimming / Removing**
   - Delete records containing outliers.
   - Suitable for large datasets.

2. **Capping and Flooring (Winsorization)**
   - Replace extreme values using percentile limits.

3. **Imputation**
   - Replace outliers using mean or median.

4. **Transformation**
   - Apply log or square root transformation.

5. **Binning**
   - Convert values into discrete ranges.

---

## Q3. Random Forest Algorithm

### Concept
Random Forest is a supervised ensemble algorithm that builds multiple decision trees using **Bagging** and combines their outputs.

### Working
1. Create random samples using bootstrapping.
2. Train a decision tree on each sample.
3. Use random feature selection at each split.
4. Aggregate results using voting or averaging.

### Example
- Tree 1 → Apple  
- Tree 2 → Apple  
- Tree 3 → Orange  

**Final Prediction:** Apple (majority vote)

---

## Q4. Relation between Precision and Recall

Precision and Recall have an inverse relationship.

- Increasing Precision reduces False Positives.
- Increasing Recall reduces False Negatives.

### Example: Spam Detection

- **High Precision:** Few genuine emails marked as spam, but spam may be missed.
- **High Recall:** Most spam detected, but genuine emails may be flagged.

---

## Q5. K-Fold Cross-Validation

### Definition
The dataset is divided into **K folds**.  
Model is trained on **K−1 folds** and tested on the remaining fold.

### i) Large K (LOOCV)
- Very high computation
- Low bias
- High variance

### ii) Small K
- Low computation
- High bias
- Low variance

### Choosing K
- Common values: **5 or 10**
- Provides good bias–variance trade-off

---

## Q6. K-Nearest Neighbor (KNN)

### Given Data
| Physics | Chemistry | Result |
|-------|----------|--------|
| 4 | 3 | Fail |
| 6 | 7 | Pass |
| 7 | 8 | Pass |
| 5 | 5 | Fail |
| 8 | 8 | Pass |

Test point: **(6, 8)**  
K = 3

### Distance Formula

$$
d(p, q) = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}
$$

### Nearest Neighbors
- P2 → Pass
- P3 → Pass
- P5 → Pass

### Final Prediction
**Student Passes**

---

## Q7. Ensemble Learning Methods

### Simple Ensembles
- Max Voting
- Averaging
- Weighted Averaging

### Advanced Ensembles
- **Bagging:** Reduces variance
- **Boosting:** Reduces bias
- **Stacking:** Meta-model learning

---

## Q8. Importance of Confusion Matrix

1. Shows detailed classification errors
2. Helps identify FP and FN
3. Basis for Precision, Recall, F1-score
4. Crucial for imbalanced datasets

---

## Q9. SVM Terminology

### Separating Hyperplane
- Decision boundary
- Equation:

$$
w^T x + b = 0
$$

### Margin
- Distance between hyperplane and support vectors
- Larger margin improves generalization

---

## Q10. Support Vector Regression (SVR)

### Concept
SVR predicts continuous values using an **epsilon-insensitive tube**.

- Errors inside the tube are ignored
- Only large deviations are penalized

### Example
House price prediction with tolerance of ±5000:
- Predictions within range → no penalty
- Outside range → penalized
