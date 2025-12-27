# Machine Learning Fundamentals - Quick Reference Guide

## 1. Overfitting vs Underfitting

### What is Overfitting?

Your model **memorizes** the training data instead of learning general patterns.

**Simple analogy**: A student who memorizes answers to old exam papers perfectly, but fails the real exam because questions are slightly different.

**What happens:**
- Works perfectly on training data
- Fails on new, unseen data
- Model learns noise and specific details
- High accuracy on training, low on testing

**When it happens:**
- Model is too complex
- Too many parameters
- Not enough training data
- Training for too many iterations

**Example:** A neural network with 1000 neurons trained on 50 data points will memorize those 50 points but fail on real-world data.

---

### What is Underfitting?

Your model is **too simple** to capture the patterns in data.

**Simple analogy**: A student who doesn't study enough and understands nothing, so they fail both old exams and the real exam.

**What happens:**
- Poor performance on training data
- Poor performance on new data
- Model ignores important patterns
- Too simple to capture reality

**When it happens:**
- Model is too simple
- Too few parameters/layers
- Training for too short time
- Not enough features

**Example:** Using a straight line (linear model) to predict house prices when actual relationship is curved. The line cannot capture the true pattern.

---

### Comparison Table

| Aspect | Overfitting | Underfitting |
|--------|------------|--------------|
| Training accuracy | Very high | Low |
| Testing accuracy | Low | Low |
| Problem | Too complex | Too simple |
| Solution | Simplify/more data | Make more complex |
| Data fit | Perfect on training | Misses patterns |
| Real-world | Fails on new data | Fails on everything |

---

### Visual Understanding

```
Underfitting          Perfect Fit          Overfitting
(Too Simple)          (Just Right)         (Too Complex)

Line doesn't fit      Line fits well       Wiggly line fits
the curve             the curve            every point exactly
```

---

## 2. Techniques to Reduce Underfitting and Overfitting

### Reduce UNDERFITTING

**Underfitting means: model is too simple**

**Solution: Make it more complex**

#### Technique 1: Add More Features
- Include more input variables
- Create new features (combinations of existing ones)
- Example: If predicting house price with only size, also add location, age, bedrooms

#### Technique 2: Increase Model Complexity
- Add more hidden layers to neural network
- Increase number of neurons
- Use more complex algorithms (tree instead of line)

#### Technique 3: Train Longer
- Run training for more iterations/epochs
- Increase learning rate (learn faster)
- Let model spend more time learning patterns

#### Technique 4: Better Feature Engineering
- Transform features (square root, logarithm)
- Use polynomial features
- Normalize/scale data properly

#### Technique 5: Reduce Regularization
- Decrease L1/L2 penalties (if using them)
- Reduce dropout rate (if using dropout)
- These prevent the model from learning, making underfitting worse

---

### Reduce OVERFITTING

**Overfitting means: model is too complex**

**Solution: Make it simpler**

#### Technique 1: Use More Training Data
- Collect more examples
- More data dilutes the noise
- Model cannot memorize everything
- **Example:** 1000 students' exam data > 10 students' data

#### Technique 2: Use Simpler Models
- Fewer layers in neural network
- Fewer neurons in hidden layers
- Simpler algorithms (linear instead of polynomial)

#### Technique 3: Regularization (Add Penalty for Complexity)
- **L1 Regularization (Lasso)**: Shrinks weights to zero
- **L2 Regularization (Ridge)**: Shrinks weights gradually
- Penalizes model for being too complex

#### Technique 4: Early Stopping
- Monitor performance on validation data
- Stop training when validation accuracy decreases
- Don't train forever
- **Example:** Stop at epoch 50 instead of epoch 200

#### Technique 5: Dropout
- Randomly remove neurons during training
- Forces remaining neurons to learn independently
- Prevents co-adaptation of neurons
- Acts like training multiple smaller models

#### Technique 6: Cross-Validation
- Split data into multiple folds
- Train on some, test on others
- Detect overfitting early
- Get better estimate of real performance

#### Technique 7: Data Augmentation
- Create new training examples from existing ones
- For images: rotate, flip, zoom
- For text: paraphrase, synonym replacement
- Increases apparent training data size

---

### Quick Summary Table

| Problem | Cause | Solution |
|---------|-------|----------|
| Underfitting | Model too simple | Add features, increase complexity |
| Overfitting | Model too complex | More data, simplify, regularize |
| Both bad | - | Find sweet spot with validation data |

---

## 3. Training Error vs Generalization Error

### What is Training Error?

**Training Error** = How wrong the model is on the **training data** it learned from.

$$\text{Training Error} = \frac{1}{n} \sum_{i=1}^{n} L(y_i, \hat{y}_i)$$

Where $L$ is loss function, $y_i$ is actual, $\hat{y}_i$ is predicted.

**Simple example:** Model trained on 100 house prices. Training error = average mistake on those same 100 houses.

**Characteristics:**
- Usually DECREASES as model trains (learns more)
- Tells you if model can memorize training data
- Low training error ≠ good model

---

### What is Generalization Error?

**Generalization Error** = How wrong the model is on **new, unseen data**.

$$\text{Generalization Error} = E[(y - \hat{y})^2] \text{ on new data}$$

**Simple example:** After training on 100 houses, test on 50 new houses. Generalization error = average mistake on these new houses.

**Characteristics:**
- What actually matters in real-world
- Cannot calculate during training
- Estimated using test/validation data
- High generalization error = poor real-world performance

---

### Relationship Between Them

**Perfect Learning:**
- Training Error: Low ✓
- Generalization Error: Low ✓

**Underfitting:**
- Training Error: High ✗
- Generalization Error: High ✗
- Model too simple to learn anything

**Overfitting:**
- Training Error: Low ✓
- Generalization Error: High ✗
- Model memorized training data but cannot generalize

---

### Visual Graph

```
Error
  |
  |     Underfitting    Overfitting
  |     (Both High)     (Training Low)
  |          /\               /
  |         /  \             /
  |        /    \          /
  |       /      \________/
  |      /
  |_____________________ Model Complexity
        ^
    Sweet Spot
    (Validation Error
     is minimum)
```

**Key Point:** As model complexity increases:
- Training error always decreases
- Generalization error first decreases, then increases

---

## 4. Importance of Evaluation Metrics

### Why Do We Need Evaluation Metrics?

**Simple answer:** To measure if our model is actually good!

We need metrics because:
- **Cannot trust training accuracy** (model may overfit)
- **Numbers tell story better than words** (objective measurement)
- **Different problems need different metrics** (accuracy not always best)
- **Compare different models** (which one is better?)
- **Detect overfitting/underfitting** (see discrepancy between train and test)

---

### When Each Metric Matters

#### For Classification (Yes/No Problems)

**Accuracy**
- What: Percentage of correct predictions
- When: Balanced dataset (equal number of each class)
- Formula: $\text{Accuracy} = \frac{\text{Correct}}{\text{Total}}$
- Example: 95 out of 100 correct = 95% accuracy

**Precision**
- What: Of predicted positives, how many were actually positive?
- When: False positives are costly (spam detection)
- Formula: $\text{Precision} = \frac{\text{True Positive}}{\text{True Positive + False Positive}}$
- Example: Of 50 emails marked spam, 45 were actually spam = 90% precision

**Recall**
- What: Of actual positives, how many did we find?
- When: False negatives are costly (disease detection)
- Formula: $\text{Recall} = \frac{\text{True Positive}}{\text{True Positive + False Negative}}$
- Example: Of 100 disease patients, we detected 95 = 95% recall

**F1-Score**
- What: Balance between precision and recall
- When: Need both precision and recall to be good
- Formula: $\text{F1} = 2 × \frac{\text{Precision} × \text{Recall}}{\text{Precision + Recall}}$

---

#### For Regression (Number Prediction)

**MAE (Mean Absolute Error)**
- What: Average absolute difference from actual
- Formula: $\text{MAE} = \frac{1}{n} \sum |y_i - \hat{y}_i|$
- Example: Predicting house prices off by ±5 lakhs on average

**RMSE (Root Mean Squared Error)**
- What: Square root of average squared errors
- Formula: $\text{RMSE} = \sqrt{\frac{1}{n} \sum (y_i - \hat{y}_i)^2}$
- Penalizes big errors more than small errors
- Better if you care about large mistakes

**R² Score**
- What: How much variance is explained (0 to 1)
- Formula: $\text{R}^2 = 1 - \frac{\text{SS}_{residual}}{\text{SS}_{total}}$
- Example: R² = 0.85 means 85% of variation explained

---

### Confusion Matrix (Classification)

```
                 Predicted
              Positive  Negative
Actual    Positive   TP        FN
Positive  Negative   FP        TN
```

- **TP (True Positive):** Correctly predicted positive ✓
- **TN (True Negative):** Correctly predicted negative ✓
- **FP (False Positive):** Wrongly predicted positive ✗
- **FN (False Negative):** Wrongly predicted negative ✗

**Importance:**
- Reveals what types of mistakes model makes
- Precision = $\frac{TP}{TP+FP}$ (of positive predictions, how many right?)
- Recall = $\frac{TP}{TP+FN}$ (of actual positives, how many found?)

---

### Key Takeaway

**Do NOT use single metric!** Use combination:
- Accuracy + Precision + Recall (classification)
- MAE + RMSE + R² (regression)
- Train accuracy + Test accuracy (detect overfitting)

---

## 5. Regression - Complete Understanding

### What is Regression?

**Regression** = Predicting a **continuous number** based on input features.

**Versus Classification:**
- Regression: Predict 23.5 (continuous number)
- Classification: Predict "Hot" or "Cold" (category)

---

### Simple Examples of Regression

**Example 1: House Price Prediction**
- Input: House size, bedrooms, location
- Output: Price (25 lakhs, 30.5 lakhs, 45.2 lakhs)
- Type: Regression

**Example 2: Stock Price**
- Input: Company history, market data
- Output: Tomorrow's price (500.25 rupees)
- Type: Regression

**Example 3: Student Score Prediction**
- Input: Study hours, attendance, previous scores
- Output: Expected exam score (78.5/100)
- Type: Regression

**Example 4: Temperature Tomorrow**
- Input: Current weather, season, humidity
- Output: Temperature (31.2°C)
- Type: Regression

---

### How Regression Works

**Simple Linear Regression (Straight Line)**

Find a straight line that best fits the data:

$$y = mx + b$$

Where:
- $m$ = slope (how steep)
- $b$ = intercept (where line crosses y-axis)
- $y$ = predicted output
- $x$ = input feature

**Example:** Predicting salary based on experience

```
Salary (Lakhs)
    |        * (5 years, 8 lakhs)
  8 |      *
    |    *
  6 |  *
    |*
  4 |_____________________ Experience (Years)
    0  1  2  3  4  5
```

Best-fit line: Salary = 1.2 × Experience + 2.5

For 3 years: Salary = 1.2×3 + 2.5 = 6.1 lakhs

---

### Multiple Linear Regression

When using **multiple input features:**

$$y = w_1 x_1 + w_2 x_2 + w_3 x_3 + ... + b$$

**House Price Example:**
- $y$ = House price
- $x_1$ = Size (sqft)
- $x_2$ = Bedrooms
- $x_3$ = Age (years)
- $w_1, w_2, w_3$ = Weights (importance of each feature)
- $b$ = Base price

Formula: Price = 50000×Size + 500000×Bedrooms - 10000×Age + 1000000

---

### How to Find Best Fit Line? (Least Squares Method)

**Goal:** Minimize total error between predicted and actual values

**Error for each point:** $(y_{actual} - y_{predicted})^2$

**Total Error (Loss):**
$$L = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$

**Solution:** Find weights that minimize this loss

**Method:**
1. Start with random weights
2. Calculate predictions
3. Calculate error
4. Adjust weights to reduce error
5. Repeat until error is minimum

**Result:** Straight line (or plane) that minimizes average squared error

---

### Practical Example with Numbers

**Problem:** Predict salary based on years of experience

**Data:**
| Experience (years) | Salary (lakhs) |
|-------------------|----------------|
| 1 | 3 |
| 2 | 4.5 |
| 3 | 6 |
| 4 | 7.5 |
| 5 | 9 |

**Best Fit Line:** Salary = 1.5 × Experience + 1.5

**Predictions:**
- 1 year: 1.5×1 + 1.5 = 3 ✓ (actual 3)
- 2 years: 1.5×2 + 1.5 = 4.5 ✓ (actual 4.5)
- 3 years: 1.5×3 + 1.5 = 6 ✓ (actual 6)

**For new person with 6 years:**
Predicted salary = 1.5×6 + 1.5 = 10.5 lakhs

---

### When to Use Regression vs Classification

| Scenario | Use |
|----------|-----|
| Predict yes/no | Classification |
| Predict number | Regression |
| Customer will buy? | Classification |
| How much will customer spend? | Regression |
| Is email spam? | Classification |
| Spam score (0-100)? | Regression |
| Pass/Fail exam? | Classification |
| Exam score? | Regression |

---

### Types of Regression

**Linear Regression**
- Straight line fit
- Fast, simple, interpretable
- Example: y = 2x + 3

**Polynomial Regression**
- Curved line fit
- More flexible
- Example: y = 2x² + 3x + 5

**Ridge/Lasso Regression**
- Linear with penalty
- Prevents overfitting
- Used when features are many

**Support Vector Regression**
- Can learn complex curves
- Margin-based approach

---

## Quick Exam Answer Guide

### Q: Differentiate overfitting and underfitting
**Answer:**
- **Overfitting:** Model learns training data too well, fails on new data (high train accuracy, low test accuracy)
- **Underfitting:** Model is too simple, fails on both training and new data (low train accuracy, low test accuracy)

### Q: Reduce underfitting and overfitting
**Answer:**
- **Underfitting:** Add features, increase model complexity, train longer
- **Overfitting:** Use more data, simplify model, add regularization, early stopping, dropout

### Q: Training error vs Generalization error
**Answer:**
- **Training Error:** Mistake on data model learned from (always decreases during training)
- **Generalization Error:** Mistake on new data (what matters in real world)
- In overfitting: training error low but generalization error high

### Q: Why evaluation metrics important
**Answer:**
- Measure actual model performance objectively
- Detect overfitting (train vs test metrics)
- Choose best model between options
- Different problems need different metrics
- Single metric insufficient (use multiple)

### Q: What is regression
**Answer:**
- Predicting continuous numbers (not categories)
- Examples: house prices, salary, temperature
- Uses straight/curved line to fit data
- Least squares method minimizes prediction error

