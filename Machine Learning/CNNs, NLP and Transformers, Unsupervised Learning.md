# CNNs, NLP and Transformers, Unsupervised Learning

Covers: 7 CNNs (Deep Learning for Vision) · 7a CNN Example (MNIST) · 8 NLP, RNNs, Transformers · 8a Transfer Learning & Fine-Tuning (BERT) · 9 Unsupervised Learning · 9a K-Means Example

---

## Week 7 — Convolutional Neural Networks

### Why CNNs
- Traditional ML used **hand-crafted features** (edge/object detectors).
  - Slow, needs domain expertise, fails with changes in scale, viewpoint, lighting or occlusion.
- Fully connected networks on raw images: 200×200×3 = 120,000 inputs → huge weight count → intractable and overfits.
- **Deep learning** = learns features automatically, in a hierarchy:
  - early layers → edges, lines, colour blobs
  - middle layers → textures, parts (eyes, wheels)
  - late layers → whole objects, faces
- **Why it works now:**
  - learned features beat hand-designed ones
  - big data
  - GPUs
  - end-to-end optimisation
  - better regularisation and transfer learning

### Convolution
- **Kernel/filter:** a small weight matrix (3×3, 5×5).
- Slide it over the image; at each position multiply the overlapping pixels by the weights and sum (weighted sum).
- Output = **feature map / activation map**, highlighting edges, textures or corners (or a blur).
- **Zero padding** keeps the output the same size as the input.

### Two key ideas
- **Local connectivity:** each neuron sees only a small patch, like receptive fields in the visual cortex.
- **Parameter sharing:** the same filter is used across the whole image.
  - A vertical-edge detector works everywhere.
  - Huge cut in parameters.

### Core layers

| Layer | Does | Output |
|---|---|---|
| CONV | Applies filters → feature maps | W × H × number of filters |
| ReLU | max(0, x), adds non-linearity | Same shape |
| POOL (usually max) | Downsamples W and H | Smaller W, H; same depth |
| FC | Flattened vector → class scores | Probabilities |

- Typical stack: `[CONV → ReLU → POOL] × n → Flatten → FC → softmax`.
- **Dropout** (20–50% of neurons zeroed during training). Prevents co-adaptation (acts like an ensemble). Usually after FC layers.

### Shape example (32×32×3 input)
- 12 filters → 32×32×12.
- ReLU → 32×32×12.
- 2×2 max pool, stride 2 → 16×16×12.
- Flatten → FC.

### Output size formula
$$\text{output} = \frac{W - F + 2P}{S} + 1$$
- W = input width, F = filter size, P = padding, S = stride.
- Examples:
  - 28×28 input, 5×5 filter, P = 0, S = 1 → (28 − 5)/1 + 1 = **24**.
  - 32×32, 3×3, P = 1, S = 1 → **32**. "Same" padding keeps the size.
  - 2×2 max pool, S = 2 on 24 → (24 − 2)/2 + 1 = **12**. Pooling halves the size.
- The depth of a conv output = **number of filters**, not the input depth.
- **Stride** = how many pixels the filter jumps each step. A bigger stride gives a smaller output.
- **Max pooling example:**
  - 2×2 block [[1, 3], [2, 8]] → 8.
  - It keeps the strongest response in each block, so the network is less sensitive to small shifts.
  - It cuts computation and has no weights.

### Parameter counts
- **FC layer:** inputs × neurons + neurons (biases).
- **CONV layer:** (filter H × filter W × input channels + 1) × number of filters. **Independent of image size.**
- **Pool and flatten:** 0 parameters.

| 32×32×3 image | FC, 100 neurons | CONV, 10 filters 5×5×3 |
|---|---|---|
| Calculation | 3,072 × 100 + 100 | (75 + 1) × 10 |
| Parameters | **307,300** | **760** |

- ~400× fewer. On 200×200×3: FC needs 12,001,000; CONV still 760.

### Hyperparameters to choose
- CONV: padding, number of filters, filter size, stride, channels.
- POOL: size, max vs average.
- FC: number of neurons.
- Dropout rate.
- Preprocess: normalise; **augment** (flip, rotate) for robustness.

### Benefits vs limitations

| Benefits | Limitations |
|---|---|
| Automatic feature extraction | Computationally expensive |
| Spatial invariance (position, size) | Overfits on small datasets |
| Robust to noise | Black box (hard to interpret) |
| Transfer learning (pre-trained models) | Only grid-like data |
| State of the art in vision | — |

### Vision tasks

| Task | Predicts | Models |
|---|---|---|
| Classification | What object | CNN |
| Classification + localisation | What + where (one object) | Simplified YOLO, R-CNN |
| Detection | Several objects + where | YOLO, R-CNN |

### Architectures
- **LeNet-5:** early CNN for MNIST digits.
- **VGG16:** deep stacks of 3×3 convolutions.
- **ResNet:**
  - Plain deep networks got *worse training error* as depth grew (vanishing gradients).
  - Fix: **skip connection**, output = F(x) + x.
  - The gradient flows through the shortcut; the block only learns the residual F(x) ("do nothing" is easy).
  - Lets 50/101/152-layer networks train.
- **Datasets:**
  - MNIST: 60k train / 10k test digits, 28×28.
  - CIFAR-10: 60k 32×32 colour images, 10 classes, 50k/10k.

---

## Week 7a — CNN Example (MNIST, TensorFlow/Keras)

- Pipeline: load MNIST via Keras → explore → reshape to (28, 28, 1) → normalise (÷255) → build → compile → train → evaluate → save → predict → confusion matrix.
- Architecture (LeNet-style):

| Layer | Output | Parameters |
|---|---|---|
| Conv2D 8 filters, 5×5, ReLU | 24×24×8 | 208 |
| MaxPool 2×2, stride 2 | 12×12×8 | 0 |
| Conv2D 16 filters, 5×5, ReLU | 8×8×16 | 3,216 |
| MaxPool 2×2 | 4×4×16 | 0 |
| Flatten | 256 | 0 |
| Dense 128, ReLU | 128 | 32,896 |
| Dropout 0.2 | 128 | 0 |
| Dense 10, softmax | 10 | 1,290 |
| **Total** | | **37,610** |

- No padding, so each 5×5 conv shrinks the image by 4 (28 → 24, 12 → 8).
- Settings: Adam (lr 0.001), `sparse_categorical_crossentropy` (integer labels, no one-hot), 10 epochs.
- Results: train accuracy **0.996** (loss 0.011); test accuracy **0.990** (loss 0.035). A small gap means little overfitting.
- Kernel initialiser `VarianceScaling`.
- TensorBoard (tracks loss/accuracy, graphs) is outside CS401 scope.

---

## Week 8 — Deep Learning for Language: RNNs, Transformers

### Traditional view
- Grammar rules build words into phrases into sentences (S → NP VP; NP → Det N; PP → Prep NP).
- Structure is driven by the main verb.

### Word representation
- **One-hot:** 50k vocabulary → 50k-long, mostly zero vectors.
  - Every word is equally distant (dot product of any two = 0), so cat is no closer to dog than to car.
- **Embeddings:** dense, real-valued vectors (50–300 dimensions classically; 768 in BERT-base).
  - Similar words → similar vectors (cat ≈ dog ≠ car).
  - Individual dimensions aren't interpretable.
  - Closeness = **cosine similarity** (angle, ignores length).
  - Directions carry meaning: king − man + woman ≈ queen.
- An embedding layer = a lookup table (50k × 300 = 15M values). Keras: `layers.Embedding(vocab_size, embedding_dim)`.
- Train from random (via backprop) or start from pre-trained embeddings (**Word2vec, GloVe**), which is better with little data.

### RNNs
- CNNs = grids (images); **RNNs = sequences** x(1)…x(τ).
- **Simple Recurrent Network (SRN):** the hidden state is copied to **context units** and fed back in at the next step = short-term memory.
  - Hidden at time t depends on the input and hidden at t−1 (which depends on t−2, and so on).
- **Word-prediction task:** predict the next word from a toy grammar (24-word one-hot vocabulary; context reset after each sentence).
  - The network activates *all grammatically valid* next words, e.g. every verb after "John".
- **PCA** of the hidden states (reduced to 2–3 dimensions for plotting) shows:
  - a component tracks **number agreement** (boy/boys → chases/chase)
  - nested "who" clauses appear as similar but displaced patterns
  - precision is limited by the number of hidden units

### Long-distance dependency problem
- "boy who chases boy…" vs "boys who chase boys…": the trajectories start apart but **converge**, so the network forgets the subject's number.
- Information fades over long sequences (vanishing gradients).
- **LSTM:**
  - A separate **cell state** works as a "conveyor belt" with only small, controlled changes per step, so gradients flow further back.
  - **Forget gate:** what to drop from the cell state.
  - **Input gate:** what to add.
  - **Output gate:** what to output this step.
  - Each gate is a sigmoid layer (0 to 1 = how much to let through).
  - Example: carries "boys" across "who chase cats" → predicts "feed", not "feeds".
- **GRU:** a simpler LSTM.
- **Encoder–decoder RNNs** for translation: word-by-word input made them slow and hard to parallelise.

### Transformers
- Process the **whole sequence in parallel**, avoiding the RNN's slowness and long-term memory loss.
- **Positional encoding:** added to embeddings to keep word order.
  - Without it, "Sam beats Alex" = "Alex beats Sam".
- **Self-attention:** each word weighs every other word.
  - "John got a new car but crashed it": *it* attends to *car*.
  - Each word has a **Query, Key and Value** vector.
  - Query · all Keys → scores → softmax → attention weights.
  - Output = weighted sum of the Values.
  - In plain English:
    - Query = "what I'm looking for".
    - Key = "what I contain".
    - Value = "what I pass on if picked".

**Scaled dot-product attention:**
$$\text{Attention}(Q,K,V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$
- **Divide by √d_k** (d_k = key size). Big dot products would push softmax to near 0/1, giving tiny gradients; scaling keeps it smooth.
- Q, K and V are made by multiplying each word's embedding by three learned weight matrices (W_Q, W_K, W_V).
- **Multi-head attention:**
  - Several attention "heads" run in parallel, each with its own W_Q, W_K, W_V.
  - Each head can focus on a different relationship, e.g. one on grammar and one on what a pronoun refers to.
  - The outputs are concatenated.
- **Transformer vs RNN:**
  - Any two words are one step apart, so there's no long-distance forgetting.
  - The whole sentence is processed at once on a GPU.
  - Cost: attention is O(n²) in sentence length.
- Components:
  - **Encoder** (N stacked self-attention layers)
  - **Decoder** (masked self-attention, so it can't see future tokens, plus encoder–decoder attention)
  - Linear + softmax → next-token probabilities
- **GPT** = decoder only (generate the next word).
- **BERT** = encoder only (represent input for other tasks).

### LLM limitations (Apple GSM-Symbolic paper)
- **GSM8K** problems: a fixed set, likely leaked into training data, and a single accuracy metric.
- **GSM-Symbolic** templates swap names and numbers.
  - Names: little effect.
  - **Numbers: −10–15% accuracy.**
- More clauses:
  - 1 clause ≈ 90%
  - 2 clauses ≈ 70%
  - 3+ clauses ≈ 40–50%
- **GSM-NoOp** (add an irrelevant detail): up to **65% drop**.
- **Conclusion:** LLMs pattern-match rather than reason. They're fragile and can't filter noise.
- **2026 re-analysis (Długosz et al.):**
  - only half of 20 models showed a significant effect
  - confound: GSM-Symbolic uses larger numbers
  - lesson: a result can be real *and* overstated; check the method

---

## Week 8a — Transfer Learning & Fine-Tuning (BERT sentiment)

### Transfer learning
- Reuse a model trained on one task as the base for a related task.
- **Why:**
  - little labelled data needed
  - better performance
  - less time and cost
  - lower overfitting risk
- Keep the layers with generic features; retrain or fine-tune with the new data.
- Example: **ResNet-50** (50 layers, ImageNet 1.2M images, 1000 classes) → fine-tuned for cat vs dog.

### Transfer learning vs fine-tuning

| | Transfer learning | Fine-tuning |
|---|---|---|
| Trains | Final layers only (rest frozen) | Some or all layers |
| Data needed | Small | More |
| Compute | Low | High |
| Adaptability | Limited | High |
| Overfitting risk | Lower | Higher |
| Use when | Small data, similar task, quick | Large data, different task, resources available |

### BERT
- **B**idirectional **E**ncoder **R**epresentations from **T**ransformers (Google). Encoder stack only.
- **Bidirectional:** uses context from the left *and* right (unlike RNNs and GPT, which read left to right).
- Pre-trained on unlabelled text: **masked language model** (predict hidden words) + next-sentence prediction → contextual embeddings.

### Hugging Face code
- `bert-base-uncased`.
- `BertTokenizer` converts text to token IDs.
- `BertForSequenceClassification(num_labels=2)` = BERT plus a classification head.
- Tokenise with `padding=True, truncation=True, max_length=128` → `input_ids` + `attention_mask` (1 = real token, 0 = padding).
- `TensorDataset` + `DataLoader(batch_size=2, shuffle)`.
- Training loop, 5 epochs:
  - `optimizer.zero_grad()` → forward pass → `loss.backward()` → `optimizer.step()`
- Save the **weights only** (`state_dict`), which is PyTorch best practice.
- Evaluate:
  - `model.eval()` + `torch.no_grad()`
  - `argmax(logits)` → predicted label → accuracy

---

## Week 9 — Unsupervised Learning

### Types of ML

| Type | Learns from | Goal | Uses |
|---|---|---|---|
| Supervised | Labelled data | Predict / classify | Spam, house prices |
| Unsupervised | Unlabelled data | Find structure (clusters, associations) | Segmentation, recommenders, anomaly detection |
| Reinforcement | Rewards | Optimal policy | Self-driving, AlphaGo |
| Semi-supervised | Few labels + lots unlabelled | Boost accuracy | Web text, speech |

- Use unsupervised learning when labels are impossible or expensive, or the task is exploratory. It builds **descriptive** models.
- **Pros:** finds unknown patterns, no labelling cost, easy data, less labelling bias.
- **Cons:** goal can be vague, hard to evaluate (no right answer), high-dimensional data is hard to interpret.

### Clustering
- Groups similar observations; groups come from the data itself (unlike classification).
- **Centroid-based** (k-means), **hierarchical** (dendrogram), **model-based** (mixture of distributions).
- **Hard** (one cluster each) vs **soft/fuzzy** (can belong to several).

### K-means
- K is set in advance. Each point is in exactly one cluster.
- Goal: minimise within-cluster variation.
- **Algorithm:**
  1. Randomly initialise K centroids μ₁…μ_K (pick K training examples).
  2. **Assign:** each xᵢ → the closest centroid, cᵢ = argmin‖xᵢ − μₖ‖².
  3. **Move:** μₖ = mean of the points assigned to cluster k.
  4. Repeat until the assignments stop changing.
- **Empty cluster:** delete it or reinitialise it randomly.
- Still useful on poorly separated data (e.g. T-shirt sizes).

**Cost function (WCSS / distortion):**
$$J = \sum_{j=1}^{K}\sum_{x_i \in C_j}\|x_i - \mu_j\|^2$$
- J should **never increase**; if it does, there's a bug. Stop when it stops changing.
- **Local minima:** run several random initialisations, keep the one with the lowest J.
- **Choosing K:**
  - **Elbow method:** plot WCSS vs K, pick where the improvement slows.
  - Don't pick the K that minimises J, since J always falls as K grows.
  - Or choose by downstream purpose (S/M/L vs XS–XL sizing cost).

### Dimensionality reduction: PCA
- Fights the curse of dimensionality. Mainly a preprocessing step.
- Finds new, uncorrelated features that keep the most **variance**.
- **Steps:**
  1. **Standardise:** z = (x − μ)/σ.
  2. **Covariance matrix:** cov(x₁, x₂) = Σ(x₁ − x̄₁)(x₂ − x̄₂)/(m − 1).
  3. **Eigenvectors** (directions) and **eigenvalues** (importance), where AX = λX.
     - PC1 = direction of maximum variance; PC2 is perpendicular to it.
  4. Keep the top k components (e.g. 95% of variance) and project the data onto them.
- **Uses:** visualisation, compression, faster training (e.g. SVMs). Less used for feature extraction since deep learning.

### Anomaly detection
- **Anomaly** = a point far from "normal" (outlier, novelty).
  - Context matters (freezing temperatures in July).
  - 1-in-1000 events happen often in big data.
- **Causes:** mixed classes (grapefruit among oranges), natural variation, data errors (a 200 lb 2-year-old).
- **Techniques:** statistical, proximity-based, clustering-based (far from centroids; small clusters), reconstruction-based.

**Gaussian method:**
$$p(x;\mu,\sigma^2) = \frac{1}{\sqrt{2\pi}\sigma}e^{-\frac{(x-\mu)^2}{2\sigma^2}} \qquad \mu = \frac{1}{m}\sum x^{(i)}, \quad \sigma^2 = \frac{1}{m}\sum (x^{(i)}-\mu)^2$$
- Fit μ and σ² for each feature. p(x) = product of the per-feature probabilities.
- **Anomaly if p(x) < ε.**
  - Example: (1/10) × (1/20) = 0.005.
- Uses: aircraft engines (heat, vibration), fraud (login frequency, typing speed), manufacturing.

**Evaluating it:**
- Example split: 10,000 good engines + 20 flawed.
  - Train: 6,000 good only.
  - Cross-validation: 2,000 good + 10 flawed.
  - Test: 2,000 good + 10 flawed.
- Data is skewed, so use **precision, recall, F1**, not accuracy. Tune ε on the cross-validation set.

**Anomaly detection vs supervised learning:**

| Anomaly detection | Supervised |
|---|---|
| Very few positives | Plenty of positives and negatives |
| Future anomalies may look new | Future positives look like past ones |
| Fraud, manufacturing defects, data-centre monitoring | Spam, weather, cancer classification |

- **Tips:**
  - Feature selection is critical.
  - Transform non-Gaussian features (log, square root).
  - Engineer ratio or combination features.

---

## Week 9a — K-Means Example (California Housing)

- Features: latitude, longitude, median house value (`usecols=` loads only those columns).
- **Normalise for distance-based methods**, otherwise large-scale features dominate the distance.
  - `train_test_split(test_size=0.33)` then `preprocessing.normalize`.
- `KMeans(n_clusters=3, random_state=0, n_init='auto').fit(X_train_norm)`. Clusters follow geography.
- A boxplot of house value per cluster shows one cluster is clearly cheaper.
- **Choosing K (2–7):** record `model.inertia_` (WCSS, elbow) and `silhouette_score(X, labels, metric='euclidean')`.
- **Silhouette score:** how well each point fits its own cluster (cohesion) vs other clusters (separation).
  - Formula: s = (b − a) / max(a, b), averaged over all points.
    - a = average distance to points in **its own** cluster.
    - b = average distance to points in the **nearest other** cluster.
  - Range: −1 to +1.
  - Example: a = 2, b = 8 → (8 − 2)/8 = **0.75** (good).
  - Near +1 = good.
  - Near 0 = overlapping clusters.
- Trade-off: separation vs compactness. The lecture shows **K = 4**.
- **Train/test split for clustering?**
  - Not needed if the clusters are the end result.
  - Needed if the clusters feed into a supervised model.
