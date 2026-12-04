# Intro to ML, Linear Regression and Classification

Covers: 1 Intro to ML · 1a Python & Jupyter · 2 Linear Regression & Gradient Descent · 2a Linear Regression Example · 3 Data Representation & Features · 3a Classification & Regularisation

---

## Week 1 — Introduction to Machine Learning

### Definitions
- **Arthur Samuel:** ML = getting computers to learn without being explicitly programmed.
- **Tom Mitchell:** a program learns from experience **E** on task **T**, measured by performance **P**, if P on T improves with E.
  - Spam filter: T = classify spam/not spam, E = watching you label emails, P = fraction classified correctly.
- **Supervised ML:** learns the relationship between **descriptive features** and a **target feature** from historical examples, by searching through possible models for the best one.
- **Traditional programming:** input + rules → output. **ML:** input + output → the machine learns the rules.
- **Why ML:** too much data to analyse by hand (YouTube ≈ 500 hrs uploaded/min; CERN LHC ≈ 1 PB/s).

### Three types of ML

| Type | Data | Goal | Examples |
|---|---|---|---|
| Supervised | Labelled | Predict labels for new data | Spam filter, image recognition |
| Unsupervised | Unlabelled | Find structure (descriptive) | Customer segmentation, recommenders |
| Reinforcement | Rewards from environment | Maximise reward by trial and error | Game AI, robotics, self-driving |

- **Regression** = continuous output (house price). **Classification** = discrete output (malignant 0/1).
- Unsupervised: clustering, dimensionality reduction.
- RL loop: agent acts → environment returns new state + reward → agent adjusts.

### ML vs related fields
- **ML vs statistics:** ML = prediction; statistics = inference (relationships between variables). Overlap = *statistical learning*.
- **Data science:** data mining = descriptive, ML = predictive, optimisation = prescriptive.
- **AI ⊃ ML ⊃ Deep learning.**

### ML pipeline
1. Data collection (labelled / unlabelled / rewards)
2. Data exploration (size, missing values, duplicates, outliers)
3. Data preparation (fix quality, feature engineering)
4. Modelling (pick approach, know its assumptions)
5. Evaluation (unseen data for supervised; sense-check for unsupervised) — loop 4↔5
6. Actionable insight / deployment (**MLOps** = deploy, maintain, monitor)

- Steps 1–3 ≈ **80% of the time**.

### In-class answers
- Item sales vs hacked accounts → **regression, classification**.
- Unsupervised examples: grouping news stories, market segmentation (the labelled ones are supervised).

---

## Week 1a — Python & Jupyter

### Why Python
- Python: easy syntax, huge ML ecosystem, general-purpose, big community. Cons: slower than C++, memory-heavy.
- R: built for statistics and plots (ggplot2), but not general-purpose and slower.
- Julia: near-C speed, solves the "two-language problem", but a smaller ecosystem and slow first run (JIT).

### Jupyter
- **Notebook:** code + output + markdown text + plots in one document. Jupyter = **Ju**lia, **Py**thon, **R** (supports 40+ languages).
- **Kernel:** the process that runs the code and holds variables/state.
- **Cell:** code cell (runs, output below) or markdown cell (text).
- Setup: install Anaconda → create a dedicated conda environment (isolates package versions) → activate → launch Jupyter.

### Libraries
- **Import:** `import pandas as pd` = load pandas, call it `pd`.
- **NumPy:** fast `ndarray`, element-wise maths, linear algebra, random numbers.
- **pandas:** `DataFrame` (table with row/column labels), `Series` (1-D labelled array); missing data, merges, time series.
- **scikit-learn:** classification, regression, clustering, dimensionality reduction, model selection (grid search, cross-validation), preprocessing.
- **matplotlib:** 2-D plots.
- **TensorFlow** (Google) and **PyTorch:** neural networks.

---

## Week 2 — Linear Regression & Gradient Descent

### Building blocks
Data (inputs → targets) + model (line) + cost function (least squares) + optimiser (gradient descent).

| | Regression | Classification |
|---|---|---|
| Output | Continuous | Class |
| Examples | Linear / multiple linear regression | Logistic regression, SVM, Naïve Bayes |

- **Discriminative** models learn P(y|x) directly (a decision boundary): logistic regression, SVM.
- **Generative** models learn P(x|y) and deduce P(y|x): Naïve Bayes, GANs.

### Notation
- Training set → learning algorithm → hypothesis **h**; prediction written ŷ, h(x), y′ or z.
- m = number of examples; x⁽ⁱ⁾, y⁽ⁱ⁾ = i-th example.

### Model
$$h_\theta(x) = \theta_0 + \theta_1 x$$
- θ₀ = intercept/bias. θ₁…θₙ = weights.
- **Magnitude** of θᵢ = change in h(x) per unit of xᵢ (others held constant). **Sign** = direction.
- Multiple features: ŷ = θ₀ + θ₁x₁ + … + θₙxₙ.
  - Example: ŷ = 80 + 0.1·size + 4·bedrooms + 10·floors − 2·age (€1000s).

### Cost function (least squares)
$$J(\theta) = \frac{1}{2}\sum_{i=1}^{m}\left(h_\theta(x^{(i)}) - y^{(i)}\right)^2$$

### Gradient descent
$$\theta_j := \theta_j - \alpha \frac{\partial J}{\partial \theta_j}$$
- Single-example derivative → **LMS / Widrow-Hoff rule:** θⱼ := θⱼ + α(y⁽ⁱ⁾ − h(x⁽ⁱ⁾))xⱼ⁽ⁱ⁾.
  - Update size ∝ error.
- **α (learning rate):** too large → overshoots or diverges; too small → slow.
- Linear regression's J is convex (one minimum), so there are no local-minimum problems.

| Variant | Gradient from | Notes |
|---|---|---|
| Batch | Whole dataset | Accurate, slow on big data |
| Stochastic (SGD) | One example | Fast, noisy; good for large datasets |
| Mini-batch | Small subset | Middle ground |

- Smarter update rules (momentum, RMSprop, **Adam**) build on these. See *Evaluation Measures, Decision Trees and Neural Networks → Adam*.

### Normal equation
$$\theta = (X^TX)^{-1}X^Ty$$
- X = m × n design matrix.
- No α, no iterations, no scaling needed, but inverting XᵀX is O(n³), so it gets slow above ~10,000 features.
- Use **gradient descent for large n**, the **normal equation for small n**.

### Regression metrics
- **Residual** = y − h(x). Positive = underestimate, negative = overestimate.
- **MAE** = (1/m)Σ|y − h(x)|: average error size, same units as y.
- **MSE** = (1/m)Σ(y − h(x))²: punishes big errors, squared units.
- **RMSE** = √MSE: same units as y.
- **R²** = 1 − SS_res/SS_tot = share of variance explained.
  - 1 = perfect, 0 = no better than predicting the mean, negative = worse than the mean.
- RMSE ≫ MAE → a few large errors.

### Why squared error
If errors are Gaussian noise, **maximum likelihood** estimation = minimising squared error.

---

## Week 2a — Linear Regression Example (Python)

- Data: `ex1data1` (city population → profit).
- Add a column of 1s to X so θ₀ is included in X·θ.
- Settings: θ = [0, 0], 1500 iterations, α = 0.01.
- Cost: J = (1/2m)Σ(h − y)².
  - θ = [0, 0] → **32.07**.
  - θ = [−1, 2] → **54.24**.
- Batch update (all θⱼ at once): `theta = theta - alpha*(1/m)*(X.dot(theta)-y).T.dot(X).T`.
- Result: **θ ≈ [−3.6303, 1.1664]**.
  - Population 35,000 → profit ≈ 4,520.
  - Population 70,000 → profit ≈ 45,342.
- Then compare with scikit-learn `LinearRegression`.
- **Vectorisation:** `np.dot(theta, x)` instead of loops. Faster and runs in parallel on GPUs.

---

## Week 3 — Data Representation & Features

- Every dataset must become **attribute-value pairs** (a "bag of features").

### Attribute types

| Type | Example | Order? | Valid operations | Encoding |
|---|---|---|---|---|
| Categorical | Genre | No | = ≠ | One-hot |
| Ordinal | Likert scale, education | Yes | < = > (no maths) | Ordered integers |
| Numerical | 1.414, −100 | Yes | + × mean, variance | Usually normalised |

- **Synonymy** problem in categories (is rock the same as metal?).

### One-hot encoding
- One binary column per category (Apple = [1,0,0]).
- Integer-coding a categorical variable implies a fake order, which biases the model.
- Integer coding is fine for **ordinal** data.
- `pd.get_dummies(drop_first=True)` drops a redundant column (avoids multicollinearity). Also `OneHotEncoder`.
- Watch high cardinality: group categories, then do feature selection.

### Data quality
- **Outliers:** if they're errors, remove or treat as missing; if they're genuine, keep them.
- **Missing data:**
  - **MCAR** (completely at random; test with a t-test)
  - **MAR** (random within a subgroup, e.g. one doctor)
  - **NMAR** (systematic, e.g. a doctor never records BP)
  - Fix with **imputation**.

### Feature scaling
- Different ranges → stretched cost contours → slow gradient descent. Handle outliers **before** normalising.
- **Min-max:** x′ = (x − min)/(max − min) → [0, 1]. Use when the bounds are known.
- **Z-score:** x′ = (x − μ)/σ → mean 0, std 1. Use for roughly Gaussian data.
- Scaling doesn't change predictions; it speeds up convergence. Not needed for decision trees.

### Feature engineering
- Better features → simpler models, less overfitting, avoids the **curse of dimensionality** (data gets sparse as dimensions grow).
- **Selection** = keep a subset (interpretable): wrapper, filter, embedded methods.
- **Extraction** = create new, lower-dimensional features (frontage × depth → area). PCA.
- **Clustering** finds sub-populations and outliers.
  - Monothetic (one feature) vs polythetic (many). Hard vs soft boundaries.

### Car-recognition example
- Raw pixels are poor features (pose, lighting, occlusion).
- Hand-built features: bounding boxes → nested boxes (body ⊃ window ⊃ plate), relative areas, colours, and box structure as a tree.
- CNNs learn features like these automatically.

---

## Week 3a — Classification & Regularisation

### Classification
- Binary y ∈ {0, 1}. **Multi-class:** exactly one class each. **Multi-label:** zero or more labels each.
- Algorithms:
  - linear: logistic regression, LDA
  - trees: DT, random forest, XGBoost
  - instance-based: kNN
  - probabilistic: Naïve Bayes
  - other: SVM, neural networks
- **Why not linear regression?**
  - An extreme point tilts the line and moves the 0.5 threshold.
  - The output isn't bounded to [0, 1].

### Logistic regression
$$h_\theta(x) = \frac{1}{1+e^{-\theta^Tx}}$$
- Output = P(y = 1 | x). Predict 1 if h ≥ 0.5, i.e. when θᵀx ≥ 0.
- Sigmoid values: g(0) = 0.5; large positive → 1; large negative → 0.
- **Decision boundary** = where θᵀx = 0.
  - θ = [−3, 1, 1] → x₁ + x₂ = 3 (a line).
  - Squared features with θ = [−1, 0, 0, 1, 1] → x₁² + x₂² = 1 (a circle).

### Cost: log loss / cross-entropy
- MSE with a sigmoid is **non-convex**, so log loss is used instead.

$$J(\theta) = -\frac{1}{m}\sum\left[y\log h + (1-y)\log(1-h)\right]$$
- From maximum likelihood; convex.
- Confident wrong answers → cost → ∞.
- Gradient descent update looks identical to linear regression (h is now the sigmoid).

### Bias / variance

| | Underfit | Good | Overfit |
|---|---|---|---|
| Cause | High bias (too simple) | — | High variance (learns noise) |
| Train | Poor | Good | Very good |
| Test | Poor | Good | Poor |

- **Fix underfitting:** more complexity, more features, less noise, more epochs.
- **Fix overfitting:** more data, feature selection, **regularisation**.

### Regularisation
$$J(\theta) = \frac{1}{2m}\sum(h-y)^2 + \frac{\lambda}{2m}\sum_{j=1}^{n}\theta_j^2$$
- Penalises large weights; **θ₀ is not penalised**.
- λ too big → all θ → 0 → flat line (underfit). λ too small → still overfits.
- Update for j ≥ 1: θⱼ := θⱼ − α[(1/m)Σ(h − y)xⱼ + (λ/m)θⱼ].
- **Why it works:**
  - Big weights let the model bend sharply to fit noise.
  - The penalty makes every weight "pay" to be large, so only features that really reduce the error keep big weights.
  - The result is a smoother, simpler model.
- In plain English, each update shrinks θⱼ slightly towards 0 (**weight decay**) before the normal gradient step.

| | L2 (Ridge) | L1 (Lasso) |
|---|---|---|
| Penalty | λΣθⱼ² | λΣ\|θⱼ\| |
| Effect | Shrinks all weights, none to exactly 0 | Pushes some weights to exactly 0 |
| Use | General overfitting fix (the formula above) | Also does **feature selection** |

- Choose λ with a validation set or cross-validation.
