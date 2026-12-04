# Evaluation Measures, Decision Trees and Neural Networks

Covers: 4 Evaluation Measures · 4a Decision Trees · 5 Binary Classification Example · 5a Decision Trees Example · 6 Neural Networks Intro · 6a Neural Network Implementation

---

## Week 4 — Evaluation Measures

- Always evaluate on **unseen data**. Testing on training data = **peeking**.
- **Model skill** = score on the chosen measure. "Best" depends on the task:
  - medical: never miss a sick patient
  - ads: slightly better than random can still profit
  - also weigh speed, interpretability and retraining cost

### Cross-validation (detects overfitting)
- **Hold-out:** one split (e.g. 50/50).
- **k-fold:** k parts, each is the test set once, average the scores.
- **Leave-one-out:** train on all but one point, repeat for every point.
- **Stratified:** every fold keeps the class proportions (imbalanced or multi-class data).

### Confusion matrix

| | Pred + | Pred − |
|---|---|---|
| Actual + | TP | FN (miss) |
| Actual − | FP (false alarm) | TN |

### Metrics

| Metric | Formula | Use when |
|---|---|---|
| Accuracy | (TP+TN)/total | Balanced classes |
| Error rate | (FP+FN)/total | Balanced classes |
| Precision | TP/(TP+FP) | False positives costly |
| Recall / TPR / sensitivity | TP/(TP+FN) | Misses costly |
| FPR / false alarm rate | FP/(FP+TN) | Pair with TPR (ROC) |
| Miss rate / FNR | FN/(TP+FN) = 1 − recall | Pair with FPR |
| F1 | 2PR/(P+R) | Need both P and R |

- **Log loss** = −(1/N)ΣΣ yᵢⱼ log pᵢⱼ. Punishes low probability on the true class; works for multi-class.
- **Accuracy trap:** 90/10 data → always predicting the majority = 90% accuracy, 0 recall on the minority.
- **Report in pairs:** all-positive gives 100% recall; all-negative gives 0% false alarms.

### Thresholds, ROC, AUC
- Classifier outputs a score f(x); predict + if f(x) > t. The threshold sets the trade-off.
  - So two "different" systems can be the same model at different t.
- **ROC curve:** TPR (y-axis) vs FPR (x-axis) over all thresholds.
  - Top-left = ideal; diagonal = chance.
- **AUC:** 1 = perfect, 0.5 = random. Threshold-free, easy model comparison.
- **PR curve:** precision (y-axis) vs recall (x-axis). **Average precision** = area under it.
- **Rare positives (fraud, disease):** use PR. ROC looks too good because the many TNs keep FPR small.

---

## Week 4a — Decision Trees

### Terms
- Root (whole dataset), internal/decision node (attribute test), leaf/terminal (decision).
- Splitting, pruning, parent/child.
- Entropy (impurity), information gain (drop in entropy after a split).

### ID3
1. Calculate the dataset entropy.
2. Calculate the information gain for each feature.
3. Split on the **highest gain** (multi-way: one child per value).
4. Recurse with the remaining features.
5. Stop when the node is pure, there's no gain, or max depth / min size is reached → leaf = **majority class**.

- Greedy, **no pruning** → overfits.

### Entropy and gain
$$H(S) = -\sum p_i \log_2 p_i \qquad \text{Gain}(S,A) = H(S) - \sum_v \frac{|S_v|}{|S|}H(S_v)$$
- H = 0 (pure) up to log₂c (binary max = 1).
  - 3/3 → 1 bit; 4/0 → 0.
- Bits = average number of yes/no questions needed to identify the class.

### Jane-runs example (14 days, 9 yes / 5 no)
- H(S) = **0.94**.
- **Wind:** Weak 6/2 (H = 0.81), Strong 3/3 (H = 1.0).
  - Gain = 0.94 − (8/14)(0.81) − (6/14)(1.0) = **0.049**.
- **Outlook:** gain ≈ **0.247**; Humidity ≈ 0.152 → Outlook is the root.
- Tree:
  - Overcast → yes (4/0)
  - Sunny → split on Humidity: High → no, Normal → yes
  - Rain → split on Wind: Weak → yes, Strong → no
- D15 (Rain, High, Weak) → **runs**.
- As a rule: (Overcast) OR (Sunny AND Normal) OR (Rain AND Weak).

### Continuous features
- Sort the values, try the **midpoints** as thresholds (n values → n − 1 candidates), pick the best gain.

### Overfitting and pruning
- Splitting until every leaf has 1 example fits training data perfectly but doesn't generalise.
- **Pre-pruning:** stop early (significance test, gain threshold, max depth).
- **Post-pruning:** grow the full tree, prune with a validation set.
- **Subtree replacement:** remove the node whose removal most improves validation performance; repeat.

### Algorithms

| | Criterion | Split | Data | Pruning |
|---|---|---|---|---|
| ID3 | Information gain | Multi-way | Categorical | No |
| C4.5 | Gain ratio | Multi-way | Categorical + numerical | Yes |
| CART | Gini impurity | Binary | Classification + regression | Yes |

- **Gini impurity:**
  - Formula: G = 1 − Σpᵢ².
  - Meaning: the chance that two random picks from the node have different classes.
  - Range: 0 = pure; 0.5 = worst for 2 classes.
  - Example: 9 yes / 5 no → 1 − (0.64² + 0.36²) = **0.46**.
  - Same job as entropy (lower = purer), with no log, so it's cheaper to compute.
- **Gain ratio** (C4.5) = gain ÷ split info.
  - It penalises features with many values: an ID-like feature gives perfect but useless splits.

### Pros and cons
- **Pros:** interpretable rules (not a black box); fast and compact.
- **Cons:** unstable (small data change → different root).
- **Fix:** ensembles.
  - **Bagging** (random forest): many trees vote.
  - **Boosting** (XGBoost): sequential trees fix earlier errors; weighted sum.

---

## Week 5 — Binary Classification Example (Diabetes, logistic regression)

- Pima `diabetes.csv`; label 1 = diabetes.
- Features: pregnant, insulin, bmi, age, glucose, bp, pedigree (skin not used).
- Split: `train_test_split(test_size=0.25, random_state=16)` → 192 test rows.
- Model: `LogisticRegression(random_state=16, max_iter=1000)`. max_iter is raised because the default fails to converge.
- Evaluation: `confusion_matrix`, `classification_report`, ROC via `predict_proba(X)[:,1]` + `roc_curve` + `roc_auc_score`.

### Results

| | Pred no | Pred yes |
|---|---|---|
| Actual no | 115 | 10 |
| Actual yes | 25 | 42 |

- Accuracy **0.82**, **AUC 0.878**.
- Diabetes class: precision 0.81, recall **0.63**, F1 0.71.
- Misses 25 of 67 diabetics. For screening, **recall** matters more than accuracy.

---

## Week 5a — Decision Trees Example (Python)

### Part 1: from scratch (cats vs dogs)
- 10 animals, 5 cats; one-hot features: ear (pointy = 1), face (round = 1), whiskers (present = 1).
- Functions you write:
  - `entropy(p)` (0 if p is 0 or 1)
  - `split_indices`
  - `weighted_entropy`
  - `information_gain`
- Root H = 1.
- Gains: **ear 0.28**, face 0.03, whiskers 0.12 → root = **ear shape**.
- `build_tree_recursive(max_depth=2)`:
  - pointy → split on face
  - floppy → split on whiskers

### Part 2: scikit-learn on Iris (150 flowers, 4 features, 3 species)
- `DecisionTreeClassifier(criterion='entropy', max_depth=3, random_state=16)`. `entropy` = information gain.
- Test accuracy **0.89** (38 flowers).
  - Setosa 1.00 / 1.00 (precision / recall).
  - Virginica recall 0.70.
- Root **petal width ≤ 0.8 cm** isolates all setosa. Continuous splits use the midpoint method.
- Visualise with `plot_tree(clf, filled=True)`.

---

## Week 6 — Neural Networks Introduction

- **Deep learning** = neural networks with multiple layers separated by non-linearities.
  - Logistic regression = a single-layer network.
  - Hidden layers learn **intermediate representations**.
  - Trained by gradient descent with gradients from **backpropagation**.
- Types: feedforward, CNN, RNN, residual nets, transformers.

### Perceptron
- Linear classifier: z = w·x + b, then a step function: y = 1 if z ≥ 0.
- **Convergence theorem:** it converges only if the data is **linearly separable**; otherwise it oscillates forever.
- **XOR** ((0,0), (1,1) → 0; (0,1), (1,0) → 1) can't be split by one line.
  - It needs a hidden layer. Backpropagation lets the network learn that layer itself.

### Multi-layer networks
- Neuron: y = σ(b + Σwᵢxᵢ).
- MLP = input → hidden layer(s) with non-linear activations → output.
- XOR solved by a hidden layer (e.g. OR + NAND) combined at the output.
- Layer types:
  - **dense** (fully connected)
  - **convolutional** (filters → feature maps)
  - **recurrent** (loops, sequences)
  - **dropout** (regularisation)
  - **pooling** (downsample)
  - **batch normalisation** (stable, faster training)

### Network families

| Network | Learning | Idea | Uses |
|---|---|---|---|
| Feedforward | Supervised | One-way flow | NLP, recommenders |
| CNN | Supervised | Filters on grid data | Images, detection |
| RNN | Supervised | Internal state / memory | Time series, translation |
| GAN | Unsupervised | Generator vs discriminator | Augmentation, style transfer |
| Autoencoder | Unsupervised | Compress → reconstruct | Compression, anomalies |
| Transformer | Self-supervised | Parallel self-attention | Translation, generation |

### Activation functions

| Function | Formula | Range | Use |
|---|---|---|---|
| Sigmoid | 1/(1+e⁻ᶻ) | 0 to 1 | Binary output probability |
| Tanh | (eᶻ−e⁻ᶻ)/(eᶻ+e⁻ᶻ) | −1 to 1 | Zero-centred, RNNs |
| ReLU | max(0, z) | 0 to ∞ | Hidden layers (default) |
| Leaky ReLU | max(εz, z) | −∞ to ∞ | Fixes "dying ReLU" |
| Softmax | e^zᵢ / Σe^zⱼ | Sums to 1 | Multi-class output |

- Sigmoid/tanh flatten at the extremes → **vanishing gradients** in deep networks.
- **Why a non-linearity at all:**
  - Without one, stacked layers collapse into a single linear function. 10 linear layers = 1 linear layer.
  - Then the network can't learn XOR or curved boundaries.
- **Softmax example:**
  - Raw scores z = [2, 1, 0.1] → eᶻ = [7.39, 2.72, 1.11] → divide by the total 11.21 → **[0.66, 0.24, 0.10]**.
  - Biggest score → biggest probability, and they all sum to 1.
  - Paired with **categorical cross-entropy** loss = −log(probability given to the true class).
    - Example: true class gets 0.66 → loss 0.42; gets 0.10 → loss 2.3.

### Training
1. Forward pass.
2. Loss: MSE for regression, cross-entropy for classification.
3. Backpropagation: chain rule gives ∂E/∂w for every weight.
4. Update: Δw = −η·∂E/∂w.

**Backpropagation in plain English**
- **Goal:** for each weight, find how much the loss changes if that weight is nudged (∂E/∂w).
- **Output layer:** the error signal δ = (how wrong the output is) × (slope of the activation there).
- **Hidden layers:** a hidden neuron's δ = (sum of the δ's in the next layer, weighted by its connections to them) × (its own activation slope).
  - So blame is passed **backwards**, layer by layer. That's the "back" in backpropagation.
- **Weight gradient** = δ of the neuron the weight feeds into × the activation coming into the weight.
  - This is the Δ = α·δ·a used in the worked example below.
- **Chain rule:** ∂E/∂w = ∂E/∂ŷ · ∂ŷ/∂z · ∂z/∂w. Each layer back adds more factors to the product.

**Why gradients vanish**
- The sigmoid's slope is at most **0.25** (at z = 0), and close to 0 when saturated.
- Every layer going back multiplies the gradient by one of these slopes. For example, 0.25 multiplied 5 times ≈ 0.001.
- So early layers barely learn. This is the 0.192 → 0.010 drop in the worked example.
- **Fixes:**
  - ReLU: slope = 1 for z > 0.
  - Good weight initialisation.
  - Batch normalisation.
  - Skip connections (ResNet).
  - LSTM, for sequences.
- **Exploding gradients** are the opposite (slopes > 1 multiply up). Fix with gradient clipping.


---

## Week 6a — Neural Network Implementation

### Design rules of thumb

| Choice | Guideline |
|---|---|
| Input neurons | One per feature (or per pixel) |
| Output neurons | Regression 1; binary 1 sigmoid; multi-class 1 per class + softmax |
| Hidden layers | 1–5 layers, 1–100 neurons; grow until overfitting; more layers usually beat more neurons |
| Loss | MSE (Huber/MAE if outliers); cross-entropy for classification |
| Batch size | Large = GPU-efficient; 2–32 may generalise better |
| Epochs | Start high + **early stopping** |
| Learning rate | Start ~10⁻⁶, multiply up to ~10, pick the best; retune when other settings change |

- **Vanishing gradients:** use ReLU/ELU/GELU, good weight initialisation, early stopping (`save_best_only=True`).
- **Dropout:**
  - What it does:
    - Each training step, a random fraction p (e.g. 0.2–0.5) of the neurons are switched off (output set to 0).
    - The network can't rely on any one neuron, so features become more robust. This is the same as saying neurons can't "co-adapt".
    - In effect it trains many smaller sub-networks and averages them, like an ensemble.
  - **Only during training.** At test time every neuron is used: Keras scales the outputs so the totals match.
  - In Keras it's a separate layer: `Dropout(0.2)`.
- **Batch normalisation:**
  - Normalises each layer's inputs over the mini-batch to mean 0 and std 1, then learns a scale (γ) and shift (β).
  - Keeps the values flowing between layers in a stable range, so:
    - higher learning rates are possible
    - training is faster
    - vanishing gradients are reduced
    - there's a slight regularising effect
- **Early stopping:**
  - Watch the **validation loss** each epoch, and stop when it hasn't improved for a few epochs (the *patience*).
  - Keep the best weights (`restore_best_weights=True` / `save_best_only=True`).
  - Stops training at the point just before overfitting starts.
- **Epoch vs batch vs iteration:**
  - Epoch = one full pass over the training data.
  - Batch = the examples used for one weight update.
  - Iterations per epoch = training size ÷ batch size (e.g. 33,600 ÷ 32 = 1,050).

### Worked backpropagation (3-4-1 network, bias = 0)
- **Forward:** x = [1, 3, 5], w = [0.5, 1.2, −0.3].
  - Net = 0.5 + 3.6 − 1.5 = **2.6**.
  - Sigmoid(2.6) = **0.931**.
- **Output δ:** ŷ = 0.6, y = 1, loss Σ(y − ŷ)².
  - δ = 2(y − ŷ)·ŷ(1 − ŷ) = 2(0.4)(0.24) = **0.192**.
- **Hidden → output weight** (w = 0.8, α = 0.01):
  - Δ = α·δ·a = 0.01 × 0.192 × 0.93 = 0.00178 → **0.802**.
- **Hidden δ:**
  - δ_h = (w·δ)·a(1 − a) = 0.154 × 0.065 = **0.010**.
  - The gradient shrank from 0.192 to 0.010 = vanishing gradient.
- **Input weights:** Δ = α·δ_h·x = [0.0001, 0.0003, 0.0005] → [0.5001, 1.2003, −0.2995].

### MNIST in Keras
- Train.csv: 42,000 rows, label + 784 pixels.
- Steps:
  - normalise (÷255) → reshape (28, 28, 1) → `to_categorical(10)` → 80/20 split
  - model: `Flatten → Dense(128, relu) → Dense(64, relu) → Dense(10, softmax)`
  - `categorical_crossentropy`, 20 epochs, batch size 32

| | SGD | Adam |
|---|---|---|
| Validation accuracy | ~96% | ~97% |
| Training accuracy | ~97% | ~99.7% |

- Adam's validation loss rises from about epoch 4 (0.10 → 0.15) = **overfitting**.

### Adam (optimiser)
**Where it comes up:** first here in Week 6a (SGD vs Adam on MNIST). It is then the default optimiser in Week 7a (CNN, lr 0.001) and in the CA2 CNN.

**What an optimiser is:** the rule for turning gradients into weight updates. Plain gradient descent uses θ := θ − α·g.
- The same α for every weight.
- Each step only looks at the current gradient g.

**Problems with plain SGD:**
- Zig-zags across steep, narrow valleys in the loss surface, so progress is slow.
- Crawls on flat areas where gradients are tiny.
- One α for every weight, even though some weights need big steps and others small ones.
- Mini-batch gradients are noisy, so steps jump around.
- α needs a lot of tuning.

**Adam = Momentum + RMSprop + bias correction.** Two running averages are kept for each weight.

1. **Momentum (m), the "direction" memory**
   - m = β₁·m + (1 − β₁)·g, with β₁ = 0.9.
   - Averages recent gradients, like a ball rolling downhill that builds up speed.
   - Noise cancels out, and steps speed up when the gradient keeps pointing the same way. This stops the zig-zag.
2. **RMSprop (v), the "size" memory**
   - v = β₂·v + (1 − β₂)·g², with β₂ = 0.999.
   - Averages the *squared* gradients, which measures how big or jumpy each weight's gradient usually is.
   - The step is divided by √v:
     - big, jumpy gradients → smaller steps
     - small gradients → bigger steps
   - So every weight effectively gets its **own learning rate**.
3. **Bias correction**
   - m and v start at 0, so early averages are too small.
   - Fix: m̂ = m / (1 − β₁ᵗ) and v̂ = v / (1 − β₂ᵗ), where t = step number. This matters only for the first few steps.

**Update rule:**
$$\theta := \theta - \alpha \frac{\hat m}{\sqrt{\hat v} + \epsilon}$$
- ε = 10⁻⁸ just stops division by zero.
- Defaults (the Keras defaults): α = 0.001, β₁ = 0.9, β₂ = 0.999. These usually work without tuning.

| Optimiser | Uses past gradients? | Per-weight step size? | Tuning needed |
|---|---|---|---|
| SGD | No | No (one α) | High |
| SGD + momentum | Yes (direction) | No | Medium |
| RMSprop | No | Yes | Low |
| **Adam** | **Yes** | **Yes** | **Low** |

**Pros:**
- Fast convergence.
- Works well with defaults.
- Handles noisy or sparse gradients (e.g. NLP embeddings).

**Cons:**
- Fits the training data so fast that it can **overfit sooner**, as the MNIST table above shows: 99.7% train accuracy, and validation loss rising from epoch 4.
- Fixes: early stopping, dropout, a lower α.
- Well-tuned SGD + momentum sometimes generalises slightly better.

**One-line answer:** Adam is gradient descent that remembers the average direction of recent gradients (momentum) and scales each weight's step by how large its gradients usually are (RMSprop), so it converges faster and needs less learning-rate tuning than SGD.
