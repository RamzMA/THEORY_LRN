# Neural Nets and Word Embeddings, Text Processing and PoS Tagging, WordNet N-grams and Parsing

Covers: Week 7 — L7 Neural Nets Light & the Multi-Layer Perceptron, L8 Embeddings and Word2vec · Week 8 — L9 NLP Intro: Text Processing, PoS Tagging, NER, Accuracy · Week 10 — L10 NLP: WordNet, N-gram Models, Parsing

---

## Week 7 — Neural Nets & Word Embeddings

### The perceptron (single neuron)
- Inputs $x_1 \dots x_m$ plus **$x_0 = 1$ always** (its weight $w_0$ acts as the bias).
- Each input × its own weight, all added → **net**, then a **squashing function** f gives output y:

$$\text{net} = \sum_{i=0}^{m} w_i x_i, \qquad y = f(\text{net})$$

- **Squashing function**: maps net into a fixed range (step → {0,1}; sigmoid → (0,1)).

### How a neuron learns
1. Initialise weights to **small random values**.
2. Feed in a training input.
3. Compute net, squash → output y.
4. Compare to target t → **error** $= t - y$.
5. Change each $w_i$ **in proportion to its contribution** to the error.
6. Repeat over the data until error is small.

- **Perceptron learning rule** (beyond slides), learning rate η:

$$w_i \leftarrow w_i + \eta\,(t - y)\,x_i$$

- Worked: $w = (w_0, w_1, w_2) = (0, 0, 0)$, $\eta = 0.1$, step output (1 if net > 0). Input $(x_1, x_2) = (1, 1)$, target 1.
  - net = 0 → y = 0 → error = 1.
  - Each $w_i \leftarrow 0 + 0.1 \times 1 \times 1$ → $w = (0.1, 0.1, 0.1)$.
  - Input with $x_i = 0$ → that weight doesn't change (it didn't contribute).

### Learning AND (spreadsheet example)
| x1 | x2 | AND | OR | XOR |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

- Trained neuron stops at $w_0 = -0.244$, $w_1 = 0.221$, $w_2 = 0.221$. Check (step at 0):
  - (0,0): $-0.244$ → 0 ✓
  - (0,1) / (1,0): $-0.244 + 0.221 = -0.023$ → 0 ✓
  - (1,1): $-0.244 + 0.442 = 0.198$ → 1 ✓
- Cumulative error → 0 during training. Different training data (OR) → different final weights.

### Linear separability
- With 2 inputs, the weights define a **line** $w_0 + w_1x_1 + w_2x_2 = 0$; output 1 on one side, 0 on the other.
- In N inputs: a **hyperplane** in N-D space.
- **AND, OR**: one line separates the 1s from the 0s → **linearly separable** → one neuron can learn them.
- **XOR**: 1s at (0,1),(1,0), 0s at (0,0),(1,1) — diagonal corners → **no single line works** → a single-layer perceptron **can't represent** XOR.
- **Exam answer**: XOR isn't linearly separable, so one perceptron (one line) can't learn it; a hidden layer combines several lines to carve out the region.

### Multi-layer perceptron (MLP) solves XOR
- More **layers**, not just more neurons → each hidden neuron draws a line; the next layer **combines lines**.
- Worked XOR network (step units, beyond slides):
  - $h_1$ = OR: $-0.5 + x_1 + x_2$
  - $h_2$ = AND: $-1.5 + x_1 + x_2$
  - out = $h_1$ AND NOT $h_2$: $-0.5 + h_1 - h_2$

| x1,x2 | h1 | h2 | out net | out |
|---|---|---|---|---|
| 0,0 | 0 | 0 | −0.5 | 0 |
| 0,1 | 1 | 0 | 0.5 | 1 |
| 1,0 | 1 | 0 | 0.5 | 1 |
| 1,1 | 1 | 1 | −0.5 | 0 |

### Backpropagation
1. **Forward pass**: apply input, compute outputs layer by layer.
2. Compare output with the training target → **error**.
3. **Backward pass**: send the error back through the net, **layer by layer in reverse**, updating weights.
4. Iterate over the corpus of (input, output) pairs.

- Why it's needed (beyond slides): hidden neurons have no target, so their error is worked out from how much they fed into the output error — the **chain rule** of calculus.
- Weights move **downhill on the error** (gradient descent): $w \leftarrow w - \eta \frac{\partial E}{\partial w}$.
- Needs a **differentiable** activation (sigmoid, tanh, ReLU) — step has zero gradient everywhere, so it can't be used.
- Sigmoid derivative: $\sigma'(z) = \sigma(z)(1 - \sigma(z))$; max 0.25 at $z=0$ → in deep nets the product of many small derivatives **vanishes**.

### Network design (TensorFlow Playground questions)
- Task: predict colour {0,1} from a coordinate (x, y).
- Bigger nets fit harder patterns; aim for the **smallest** net that works (fewest neurons/layers).
- Circle pattern: 1 hidden layer, ≥ 3 neurons (3 lines make a triangle around the centre). Diagonal split: 1 neuron. XOR-quadrants: 2+ hidden neurons. Spiral: several layers.
- Learning rate too high → unstable / overshoots; too low → slow.
- A hole with no data in the middle → the net is free to output anything there (needs no extra neurons, but its guess there is unreliable).

### Summary
- An ANN is really a large **function with millions of tunable parameters** (weights), arranged in layers; learning = tuning them.
- **Deep** = many layers (and many numbers per layer) → needs lots of data and compute.

---

### Word embeddings
- **Embedding** = a short vector of real numbers representing a word (typically 100–1000 numbers; vocabulary ~50,000 words).
- Bridges **symbolic** (words) and **sub-symbolic** (neural numbers) AI.
- **Distributional hypothesis**: "you shall know a word by the company it keeps" — words in similar contexts get similar vectors.
- **Dense**: every number used (vs one-hot: 50,000 slots, one 1).

### Word2vec idea
- Train a shallow neural network on a **fake task** (predict words from neighbours).
- The task itself is thrown away; the learned **hidden-layer weights are the word vectors**.
- Embeddings start **random** → backprop adjusts them → words with similar (input, output) pairs converge to similar vectors.
- Trained on a big corpus (> 10 million words). **Word order is not used** inside the window.

### CBOW vs skip-gram
| | CBOW (Continuous Bag of Words) | Skip-gram |
|---|---|---|
| Task | context → predict **centre word** | centre word → predict **context words** |
| Example | "the quick _ fox jumps" → brown | brown → the, quick, fox, jumps |
| Speed | faster | slower (several predictions per word) |
| Good at | frequent words, smoother vectors | **rare words**, small data |

### Context window
- Words within ±k of the centre word (in practice ±5 → 10 words). `[mask]` for missing words at edges.
- Example, window ±2, "The quick brown fox jumps over the lazy dog", integer IDs The=1 quick=2 brown=3 fox=4 jumps=5 over=6 the=1 lazy=7 dog=8:

| X1 | X2 | X3 | X4 | Y (centre) |
|---|---|---|---|---|
| 1 | 2 | 4 | 5 | 3 (brown) |
| 2 | 3 | 5 | 6 | 4 (fox) |
| 4 | 5 | 1 | 7 | 6 (over) |
| 5 | 6 | 7 | 8 | 1 (the) |

### Why not feed integers? → one-hot
- Integer IDs imply **false order and size** (dog = 8 "bigger" than the = 1; average of 2 and 4 = "brown"?) → meaningless to a network.
- **One-hot**: vector the length of the vocabulary, all 0 except a 1 at the word's position. Used for input and output.
- Vocabulary 10,000, hidden layer ~500 → embedding length 500; input weight matrix 10,000 × 500 — row $i$ = word $i$'s vector.
- For speed, only a **few of the zero outputs are sampled** each update (**negative sampling**) instead of updating all 10,000.

### Cosine similarity of word vectors
$$\cos\theta = \frac{\mathbf{a}\cdot\mathbf{b}}{\|\mathbf{a}\|\,\|\mathbf{b}\|}$$
- Uses the **angle**, ignores magnitude (magnitude tracks word frequency, not meaning).
- Range −1 to 1 (embeddings can be negative).
- Worked: $a = (1, 2, 0)$, $b = (2, 4, 1)$: $a\cdot b = 2 + 8 + 0 = 10$; $\|a\| = \sqrt5 = 2.236$; $\|b\| = \sqrt{21} = 4.583$; $\cos = 10/10.248 = 0.976$ → very similar.

### Uses of word2vec
1. **Similarity** between two words.
2. **Most similar words** to a word (or vector).
3. **Analogies / compound relations**: brother − man + woman ≈ sister; king − man + woman ≈ queen.
   - dog : puppy :: cat : kitten · eat : chew :: drink : sip
4. **Compare documents and corpora** (e.g. a word's nearest neighbours in corpora from different periods → meaning change).
- Other uses: translation (learn two languages' embeddings together); song embeddings from playlists for recommendation.

### Problems
- **Bias**: learns stereotypes from text (man − computer programmer + woman → homemaker; father : doctor :: mother : nurse).
- **Always gives an answer**, meaningful or not (wheel : car :: intestines : ?).
- **One vector per word** → can't separate senses (bank = river / money).
- Ignores word order.
- Most-similar lists contain odd results (antonyms like hot/cold appear in the same contexts → similar vectors).

### Related models
| Model | How | Context-sensitive? |
|---|---|---|
| **Word2vec** | predict words from local window (neural) | no — one vector per word |
| **GloVe** | factorise global **co-occurrence matrix** + dimensionality reduction | no |
| **ELMo** | LSTM over the sentence | **yes** |
| **BERT** | pretrained **Transformer**, bidirectional; can be fine-tuned; whole-sentence embeddings | **yes** — bank gets different vectors in each sense |
| Lancaster Sensorimotor Norms | compact **human-written** vectors | no |

- GloVe example: closest to king − man + woman: queen (2.84), prince (3.66), elizabeth (3.72) … (smaller distance = closer).
- **Exam answer**: word2vec trains a shallow network to predict words from their context (CBOW) or context from a word (skip-gram); the hidden weights become dense vectors where similar words are close by cosine similarity.

---

## Week 8 — NLP: Text Processing & PoS Tagging

### Why NLP
- Text is the most common data format; ~70% of data is **unstructured**.

### Text processing tasks (pipeline order)
**tokenise → (stop-word removal) → stem / lemmatise → PoS tag → chunk / chink → NER → (sentiment)**

### Tokenisation
- Split text into **tokens** (words, punctuation).
```python
word_tokenize("God is Great! I won a lottery.")
# ['God','is','Great','!','I','won','a','lottery','.']
```
- Simple approach: regex word boundaries `\b` (spaces, `, . ? ! ( ) { }`).
- Hard cases: `don't`, `Sean's`, `WW2`/`WWII`, `this (and that)`, citations, times and dates, `Mc Daid`/`McDaid`, `check-in`/`check - in`, `mother-in-law`, email addresses.
- Different tokenisers disagree on hard cases — and **every later step builds on the tokens**.

### Subword tokenisers (LLMs)
| | Word tokeniser | BPE | WordPiece |
|---|---|---|---|
| Unit | whole words | frequent subword pieces | frequent subword pieces |
| Unknown words | out-of-vocabulary | built from pieces → none | built from pieces → none |
| Used by | NLTK | GPT models | BERT |

- **BPE (Byte-Pair Encoding)** (beyond slides): start from characters; repeatedly **merge the most frequent adjacent pair** into one token until the vocabulary is the target size.
  - Worked: words low×5, lower×2, newest×6, widest×3. Pair counts: `e s` 9 (newest 6 + widest 3), `s t` 9, `w e` 8, `l o` 7, `o w` 7 … → merge `es`, then `es t` → `est` (9) …
- **WordPiece**: similar, picks merges by likelihood; continuation pieces marked `##`; adds `[CLS]` (start) and `[SEP]` (end). "tokenization" → `token`, `##ization`.
- BERT adds **token, segment (sentence number) and positional embeddings**.
- Token counts differ by model (same text: 218 tokens GPT-4o vs 233 GPT-3); code tokenisers differ again. ~1 token ≈ ¾ of a word in English.

### Stop words
- Very common words with little content (the, is, on, a, at, for); they do grammatical work.
- **No agreed list** (30 or 500 words?) — depends on corpus and application.
- Helps keyword search/classification; **hurts** tasks needing grammar or negation ("not good" → "good").

### Stemming vs lemmatisation
| | Stemming | Lemmatisation |
|---|---|---|
| Method | crude fixed suffix-chopping rules | dictionary + word structure (morphology), often uses PoS |
| Output | may not be a real word: cries → **cri** | real root form (lemma): cries → **cry** |
| Irregulars | ran → ran | ran → **run** |
| Speed | fast | slower, more accurate |

- Lemmas: cat ← cats, cat · study ← studies, study · cry ← cries, cry · run ← run, ran, running, runs.
```python
WordNetLemmatizer().lemmatize("studies")   # 'study'
```

### Sentiment analysis
- Is the writer's attitude positive, negative or neutral? Quantifies emotion/opinion, including punctuation, emoji, slang.
- **VADER**: `neg`, `neu`, `pos` (these 3 **sum to 1**) + **compound** score in [−1, +1] (normalised weighted composite).
- **TextBlob**: **polarity** [−1, +1] and **subjectivity** [0, 1] (0 = fact, 1 = opinion).
- VADER's rules — why the slide's sentences score differently (beyond slides):

| Feature | Effect | Example |
|---|---|---|
| `!` | boosts intensity | "funny!" > "funny." |
| CAPS | boosts | "VERY SMART" > "very smart" |
| Booster words | increase | very, really, incredibly |
| Hedges | decrease | "kind of good" < "good" |
| "but" | weights the clause **after** "but" more | "plot was good, but…not great" → negative |
| Negation | flips | "isn't a horrible book" → mildly positive |
| Emoticons/slang | scored | `:)`, `:D`, "sux", "lol" |

### Part-of-speech (PoS) tagging
- Assign **one PoS tag to each word** in a sentence.
- Tag sets: Brown 87, **Penn 45**, C5 61, C7 146, **Universal 12**.

| Universal tag | Examples |
|---|---|
| VERB | run, eat, is, played |
| NOUN | dog, city, Ireland |
| PRON | he, her, it, who |
| ADJ | happy, blue, fast |
| ADV | quickly, very, often |
| ADP (prepositions) | in, on, at, with |
| CONJ | and, or, but, because |
| DET | the, a, this, those |
| NUM | one, 100, first |
| PRT (particles) | up, off, not, to (infinitive) |
| X (other) | foreign words, typos, emoji |
| . | punctuation |

- Common Penn tags: NN noun, NNS plural, NNP proper noun, VB verb base, VBD past, VBP present, MD modal, DT determiner, JJ adjective, RB adverb, IN preposition, PRP pronoun, TO "to", CD number.
```python
nltk.pos_tag_sents(tokens, tagset='universal')
# [('I','PRON'),('hated','VERB'),('that','ADP'),('film','NOUN'),...]
```

### PoS ambiguity
- **10–30%** of common words have more than one possible tag.
- "The man saw a **fly**" (noun) vs "The man saw you **fly**" (verb).
- Noun/verb pairs: bank, fly, match, harbour, dog, fence, google, walk.
- Corpus frequencies: can = AuxV 45%, Verb 35%, Noun 20%; dog = Noun 97%, Verb 3%.

### Bayes' theorem
$$P(A \mid B) = \frac{P(A)\,P(B \mid A)}{P(B)}$$
- Turns the easy-to-measure "backwards" probability $P(\text{symptom} \mid \text{disease})$ into the one we want $P(\text{disease} \mid \text{symptom})$.
- Worked:
  - $P(\text{covid} \mid \text{cough}) = \frac{0.03 \times 0.4}{0.95} = \frac{0.012}{0.95} = 0.0126$ (1.3%)
  - $P(\text{cold} \mid \text{cough}) = \frac{0.01 \times 0.8}{1} = 0.008$
  - Measles: $P(\text{measles}) = 0.000086$, $P(\text{spots}) = 0.016$. If $P(\text{spots} \mid \text{measles}) = 1$ (assumed): $\frac{0.000086}{0.016} = 0.0054$ (0.54%).
- For tagging: $P(\text{tag} \mid \text{word}) = \frac{P(\text{tag})\,P(\text{word} \mid \text{tag})}{P(\text{word})}$

### Three ways to tag
| # | Maximise | Problem |
|---|---|---|
| 1 | $\arg\max_t P(t \mid w_i)$ for each word alone | "can" always AuxV, even about Coca-Cola → silly tag sequences |
| 2 | $\arg\max_{t_{1..n}} \prod_i P(t_i \mid w_i)$ over the whole sentence | still ignores neighbours: "the can will rust" → can still modal |
| 3 | $\arg\max_{t_{1..n}} \prod_i P(t_i \mid t_{i-1})\,P(w_i \mid t_i)$ | **best** — uses previous tag (bigram context) |

- Method 3 = **HMM tagger**. Note: it uses $P(w_i \mid t_i)$ (word **given** tag), not $P(t_i \mid w_i)$ — Bayes flipped it and $P(w)$ is constant so it drops out.
- $P(t_i \mid t_{i-1})$ = **transition** probability; $P(w_i \mid t_i)$ = **emission** probability.
- Worked (illustrative numbers): "…saw you **fly**", previous tag PRON.
  - Verb: $P(V \mid PRON)\,P(fly \mid V) = 0.4 \times 0.001 = 0.0004$
  - Noun: $P(N \mid PRON)\,P(fly \mid N) = 0.05 \times 0.002 = 0.0001$
  - → **VERB** wins even though "fly" alone is more likely a noun.
- Finding the best whole sequence efficiently uses the **Viterbi** algorithm (dynamic programming; keeps the best path into each tag at each word).

### Hidden Markov Models (HMM)
- **Markov property**: the next state depends **only on the current state** — "what's done is done"; all history is bound up in the current state.
- **Hidden**: the states (tags) aren't seen, only the outputs (words).
- Each step: current state + next input → next state, then repeat.

#### Weather predictor (Markov chain)
Transition matrix (row = today, column = tomorrow):

| | sunny | cloudy | rainy |
|---|---|---|---|
| **sunny** | 0.6 | 0.3 | 0.1 |
| **cloudy** | 0.2 | 0.3 | 0.5 |
| **rainy** | 0.4 | 0.1 | 0.5 |

- Each row sums to 1.
- $P(r \mid c) = 0.5$ (rain tomorrow, given cloudy today).
- Rain tomorrow **and** the day after: $P(r \mid c) \times P(r \mid r) = 0.5 \times 0.5 = 0.25$.
- Rain the day after tomorrow (any weather tomorrow) = row cloudy × column rainy = $(P^2)_{c,r}$:

$$0.2(0.1) + 0.3(0.5) + 0.5(0.5) = 0.02 + 0.15 + 0.25 = 0.42$$

### Chunking
- Group words into **non-overlapping** short phrases (e.g. **base noun phrases**: "apple juice", "John Smyth").
- Output: shallow tree = **chunk structure**. Defined by regex patterns over **PoS tags**, not characters.
- Pattern `NP: {<DT>?<JJ>*<NN>}` = optional determiner, any adjectives, a noun.
```python
cp = nltk.RegexpParser('NP: {<DT>?<JJ>*<NN>}')
cs = cp.parse(pos_tags)
```
- Worked (beyond slides): "the little yellow dog barked" → DT JJ JJ NN VBD → **[NP the little yellow dog]** barked.
- **Chinking** (beyond slides): remove a sequence *from* a chunk, pattern `}<VBD|IN>+{` → splits a chunk at verbs/prepositions.

| | Chunking | Full parsing |
|---|---|---|
| Output | flat phrases | complete nested tree |
| Speed / robustness | fast, robust | slower, fails on messy text |

### Named Entity Recognition (NER)
| Type | Examples |
|---|---|
| ORGANIZATION | Georgia-Pacific Corp., WHO |
| PERSON | Eddy Bonte |
| LOCATION | Murray River, Mount Everest |
| DATE / TIME | June; 1:30 p.m. |
| MONEY / PERCENT | GBP 10.40; 18.75 % |
| FACILITY | Washington Monument, Stonehenge |
| GPE (geo-political entity) | South East Asia, Midlothian |

- Pipeline: `nltk.ne_chunk(nltk.pos_tag(word_tokenize(text)))`.
- **Errors in the slide output**: "European" → GPE, "Google" → PERSON, "Quirke" → GPE, "Co Tipperary" → PERSON, "Fawnagowan" → ORGANIZATION. Shows NER relies on capitalisation/context and makes mistakes.
- Many common words can also be entities (Apple, Bank) → ambiguity.

### Measuring accuracy — confusion matrix
| | Actually yes | Actually no |
|---|---|---|
| **Predicted yes** | **TP** correct result | **FP** one too many |
| **Predicted no** | **FN** missed one | **TN** correct non-result |

$$\text{Precision} = \frac{TP}{TP+FP} \qquad \text{Recall} = \frac{TP}{TP+FN} \qquad \text{Accuracy} = \frac{TP+TN}{\text{Total}}$$

- **Precision**: of what we returned, how much was right?
- **Recall**: of everything right, how much did we find?
- **F1** (beyond slides): $F_1 = \frac{2PR}{P+R}$.
- Worked: TP 8, FP 2, FN 4, TN 86 (total 100):
  - $P = 8/10 = 0.80$; $R = 8/12 = 0.667$; Accuracy $= 94/100 = 0.94$
  - $F_1 = \frac{2(0.8)(0.667)}{0.8 + 0.667} = \frac{1.067}{1.467} = 0.727$
- Accuracy misleads when classes are **imbalanced** (here 94% looks great but a third of real positives were missed).
- **Exam answer**: precision measures how many returned items are correct, recall how many correct items were returned; there's usually a trade-off.

---

## Week 10 — NLP: WordNet, N-grams & Parsing

### Data hierarchy (slide order, bottom → top)
- **Data** → (interpret) → **Knowledge** → (codify) → **Information** → (optimise) → **Wisdom**; acquire at the base.

### Meaning from external resources
- Tag words using known resources (maps, dictionaries, thesauri), e.g. "Springfield" — but there are many Springfields → context needed.

### WordNet
- **Lexical database** of words linked by meaning (free, open). ~65,000 noun synsets + 12,500 verb/adjective/adverb synsets.
- **Synset**: set of words interchangeable in some context without changing meaning = one **sense**.
- A word belongs to several synsets (one per sense). Noun "car" has 5:
  1. car, auto, automobile, machine, motorcar
  2. car, railcar, railway car, railroad car
  3. cable car, car
  4. car, gondola (airship compartment)
  5. car, elevator car
- Naming: `car.n.01` = word, PoS, sense number.
```python
wn.synsets('dog')                          # all senses
wn.synset('cat.n.01').definition()
dog.lowest_common_hypernyms(cat)           # [Synset('carnivore.n.01')]
```
- Also used for **lemmatisation**.

### WordNet relations
| Relation | Meaning | Example |
|---|---|---|
| **Hypernym / hyponym** | "is a kind of" | wheat is a kind of grain (wheat = hyponym, grain = hypernym) |
| Instance | "is an instance of" | Einstein is an instance of physicist |
| **Meronym / holonym** | part / member / substance of | wheel part of vehicle; robin member of thrushes; caffeine substance of coffee |
| Verb hypernym (troponym) | "X is one way to Y" | trot is one way to walk; drive → travel |

- **Noun hierarchy**: deep, single root **entity** (cat → feline → carnivore → placental → mammal → vertebrate → chordate → animal → organism → living thing → object → physical entity → entity).
- **Verb hierarchy**: shallow, broad, **no common root**.

### WordNet similarity metrics
- **LCS (Lowest Common Subsumer)**: deepest shared ancestor (dog & cat → carnivore).

| Metric | Formula (beyond slides) | Based on |
|---|---|---|
| **Path** | $\frac{1}{1 + \text{shortest path length}}$ | hypernym-link distance |
| **Wu–Palmer (WuP)** | $\frac{2 \times \text{depth(LCS)}}{\text{depth}(s_1) + \text{depth}(s_2)}$ | depth of the LCS and the two terms |
| **Lin** | $\frac{2 \times IC(\text{LCS})}{IC(s_1) + IC(s_2)}$, $IC(c) = -\log P(c)$ | **information content** from corpus frequency |

- Path worked: cat–dog = 0.2 → path length 4.
- WuP worked: LCS depth 12, terms at depths 13 and 15 → $24/28 = 0.857$.
- Slide table:

| Pair | Path | WuP | Lin |
|---|---|---|---|
| cat–dog | 0.2 | 0.866 | 0.866 |
| cat–chair | 0.2 | 0.81 | 0.21 |
| table–chair | 0.25 | 0.85 | 0.80 |
| table–cat | 0.12 | 0.667 | 0.17 |
| car#1–car#5 (automobile vs elevator car) | 0.08 | 0.5 | 0.0 |

- NLTK: cat–dog WuP 0.857, cat–cow 0.687, cat–chair 0.333.
- Lin separates cat–chair (0.21) from cat–dog (0.866) far better than path (both 0.2) — specific shared ancestors carry more information than "entity".

| | WordNet similarity | Word2vec similarity |
|---|---|---|
| Source | hand-built hierarchy | learned from corpus |
| Measures | taxonomic "is-a" closeness | shared contexts (relatedness) |
| Senses | separate per sense | one vector per word |
| Coverage | fixed vocabulary | any word in the corpus |

### N-gram models — sequence probability
- Estimate how likely (how "good") a sequence is from corpus counts.
- **Letter 1-gram**: single letter frequencies (English: e t a o i n s r h d …). **Letter 2-gram**: pairs ("er" high, "qq" very low). Language-dependent.
- **Word 1-gram (unigram)**: word frequencies alone → "the the the the the" scores highly → too crude.
- **Word 2-gram (bigram)**: word pairs. **N-gram**: any length.

### Chain rule and the Markov approximation
Exact (chain rule):
$$P(w_1 \dots w_n) = \prod_i P(w_i \mid w_1 \dots w_{i-1})$$
$$P(\text{the cat is on the mat}) = P(\text{the}\mid\langle s\rangle)\,P(\text{cat}\mid\langle s\rangle\,\text{the})\,P(\text{is}\mid\langle s\rangle\,\text{the cat}) \dots P(\langle/s\rangle\mid\dots\text{mat})$$

- Long histories are never seen in data → **truncate** history to the last 1 word (**bigram**) or 2 words (**trigram**):

$$\text{bigram: } P(w_i \mid w_{i-1}) \qquad \text{trigram: } P(w_i \mid w_{i-2}\,w_{i-1})$$

- `<s>` / `</s>` mark sentence start/end.
- Estimate by counting:

$$P(w_i \mid w_{i-1}) = \frac{\text{count}(w_{i-1}\,w_i)}{\text{count}(w_{i-1})}$$

- Slide worked:
  - $P(\text{oil} \mid \text{arabian}) = 62/471 = 0.132$ (13%)
  - $P(\text{minister} \mid \text{arabian oil}) = 8/25 = 0.32$ (32%)
- Worked bigram sentence (beyond slides). Corpus: `<s> I am Sam </s>` · `<s> Sam I am </s>` · `<s> I do not like green eggs and ham </s>`

| Bigram | Count / count(prev) | P |
|---|---|---|
| I \| `<s>` | 2/3 | 0.667 |
| am \| I | 2/3 | 0.667 |
| Sam \| am | 1/2 | 0.5 |
| `</s>` \| Sam | 1/2 | 0.5 |

$$P(\langle s\rangle\text{ I am Sam }\langle/s\rangle) = \tfrac23 \times \tfrac23 \times \tfrac12 \times \tfrac12 = \tfrac{4}{36} = 0.111$$

- Unseen bigram → probability 0 → whole sentence 0. Fix with **smoothing**, e.g. add-one (Laplace): $\frac{\text{count}+1}{\text{count(prev)} + V}$.
- "John saw Mary" = high probability; "radiate aardvark ethanol" = ~0.
- **Zipf's law**: word frequency ∝ 1/rank → straight line on a log-log plot; a few words are very common, most are rare.
- Predicting the next word ("The best thing about AI is its ability to …") = what LLMs do, with a learned model instead of counts.
- **Exam answer**: an n-gram model approximates a sentence's probability as the product of each word's probability given only the previous n−1 words, estimated from corpus counts.

### Why parsing (deep structure)
- PoS tags alone aren't enough; you need the **tree structure**.
- "The metal blocks the tube" vs "The metal blocks [that] the tube supports disintegrated" — the longer one forces re-interpreting "blocks" (garden-path sentence).
- "Dogs dogs dog dog dogs" = Dogs [that] dogs dog, dog [other] dogs (dog = verb "to follow"); same structure as "Mice [that] cats chase eat cheese".

### Trees ↔ nested lists
- **Prefix notation**: first item = node label (root), the rest = its children.
```
(S (NP (D the) (N dog)) (VP (V chased) (NP (D the) (N cat))))
["S", ["NP", ["DT","the"], ["NN","dog"]], ["VP", ["V","saw"], ...]]
```
```python
t = Tree.fromstring('(S (NP this tree) (VP (V is) (AdjP pretty)))')
t.draw()      # or TreePrettyPrinter(t).text()
```
- Alternative reading: all items at the same list level = siblings in the tree.
- Lists can also be drawn as **linked lists** or **cons-box diagrams** (Lisp).

### Tree positions
- Every node has a unique index list: root `[0]`, its children `[0 0]`, `[0 1]`, grandchildren `[0 0 0]` …
- **Up** a level: delete the last index · **left** sibling: last index − 1 · **right** sibling: last index + 1.
- e.g. from `[0 1 0]`: up → `[0 1]`; right → `[0 1 1]`.

### Phrase-structure grammar
- **Parsing**: match a string to a grammar using known word categories → a parse tree.
- The **main verb** decides sentence structure:

| Rule | Verb type | Example |
|---|---|---|
| S → NP VP | intransitive | The man cried |
| S → NP VP NP | transitive | The ball hit the roof |
| S → NP VP NP Prep NP | bi-transitive (direct + indirect object) | The man hit the roof with his head |

- **Recursion / embedded sentences**: S → NP Rel S VP NP; relative clauses flagged by which / that / who ("the cat that lived in the house that Jack built").
- Rel-Cl → RelPn S; PP → Prep S (a sentence within a sentence).

### Noun phrases
- **Head** = the noun (people, places, things, concepts).
- Proper noun (John, Dublin) · count noun (dog, man) · mass noun (sand, water) · pronoun (it).
- **Concept combination** NP → Det N N: **head noun is last** → "dog jacket" is a kind of jacket, not a dog (candy apple, water glass).

| Rule | Example |
|---|---|
| NP → Pn | Tim |
| NP → Det N | the man |
| NP → Det Adj N | the fat man |
| NP → Det Adj Adj N | the small yellow car |
| NP → Det N N | the car door |
| NP → Adj N N | blue suede shoes |
| NP → NP PP | the guy on the left |
| NP → NP Rel-P | the man who … |
| NP → NP and NP | cats and dogs |

### Verbs
- **Tense**: time (go, will go, went).
- **Aspect**: progressive (am watching), perfect (have watched).
- **Mood/voice**: active (I am watching) vs passive (I am being watched).
- **Modality**: possibility/necessity (may, can, must).
- Examples: I watch (present active) · I can watch (modal) · I watched (past) · I am watching (progressive) · I have watched (perfect) · I will be watching (future progressive) · I will have been watched (future perfect passive).
- **Auxiliaries restrict the next verb's form**: be + -ing (be fishing) · have + past participle (have fished) · do + infinitive (do fish) · modal + infinitive (can fish). In a chain, only the first is tensed ("I would have been fishing").

| Rule | Example |
|---|---|
| VP → V | (he) left |
| VP → V NP | ate the cake |
| VP → Aux V | will go |
| VP → Aux V NP | will eat cake |
| VP → V Adv / Adv V | left immediately |
| VP → V NP Adv | ate it quickly |

### Agreement (long-distance dependencies)
- Represent features as sets and **intersect**; empty set = ungrammatical.
1. **Subject–verb** (number + person): I am ✓ ({1s} ∩ {1s} = {1s}); *He am ✗ ({3s} ∩ {1s} = ∅).
2. **Quantifier–noun** (number): this man / these men; *this men.
3. **Determiner–noun** (gender, French): le stylo, la femme; *la stylo.
4. **Number word–noun** (Irish): beirt daoine, dhá scian.
- Codes: 1s = 1st person singular (I), 2s = 2nd singular (you), 1p = 1st plural (we), 3s = 3rd singular (he).

### Ambiguity — multiple parse trees
- "I shot an elephant in my pyjamas": (I shot (an elephant) (in my pyjamas)) — I wore them; vs (I shot (an elephant (in my pyjamas))) — the elephant did.
- "I saw the man with the telescope": the telescope attaches to "saw" (instrument) or "man" (he has it). = **PP-attachment ambiguity**.

### Constituency vs dependency parsing
| | Constituency | Dependency |
|---|---|---|
| Nodes | words + **abstract phrase nodes** (S, NP, VP, PP) | **only words** |
| Structure | nested phrases (like a compiler parse tree) | binary **head → dependent** relations |
| Example "The cat sat on the comfortable chair" | S → NP(the cat) VP(sat PP(on NP(…))) | sat → cat (subject), sat → on, on → chair, chair → the, chair → comfortable |
| Good for | grammar structure | who-did-what relations; free word order languages |

### Information extraction (IE)
- Turn parses into **predicates**: relation(Noun1, Noun2).
- "I shot an elephant in my pyjamas":
  - Reading 1: shot(I, elephant), in(I, pyjamas)
  - Reading 2: shot(I, elephant), in(elephant, pyjamas)

### Coreference resolution
- Link all expressions referring to the same entity.
- "A man went driving in his car and then parked it" → (man, his), (car, it).
- Chains: Paul Allen ← Allen, he, Paul; Bill Gates ← whom, Bill; Lakeside School ← Lakeside, their high school.
- Full pipelines (e.g. Stanford CoreNLP): `tokenize, ssplit, pos, lemma, ner, parse, coref` → JSON.

### Summary
- Tagging is the lowest level (can be regex); PoS tagging often uses **HMMs**; then chunking and NER; n-grams give sentence probability; parsing gives deep structure; always **measure accuracy** to compare approaches.
