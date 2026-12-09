# Audio Data Augmentation, Music Recommendation and Generative Music AI

**Covers:** Lecture 5-2 — Audio Data Augmentation · Lecture 6-1 — Music Recommendation Systems · Lecture 7-1 — An Introduction to Generative Music AI (+ dataaugmentation.py, audiomentationstutorial.py)

---

## Week 8 — Audio Data Augmentation

### What and why
- **Data augmentation** = increase the number of training examples a model sees by applying **transformations** to existing data (original → transform → new, slightly different example with the **same label**).
- **Goal:** **cover the problem space** as fully as possible — show the model the variation it will meet in the real world (different loudness, noise, tempo, key, room).
- **Why it matters for audio:**
  - addresses **data scarcity** (labelled audio is expensive);
  - increases **robustness** (to noise, level, small pitch/tempo changes);
  - improves **accuracy**;
  - **reduces overfitting** (model can't just memorise exact clips);
  - saves the cost of collecting and labelling more data.
- **Augmented data is NOT as good as additional real data** — it only re-shapes what you already have; it can't add genuinely new musical content.

### Augmentation chains
- Apply **several transformations in sequence** (e.g. noise → time stretch → gain).
- **Randomly select** which transforms to apply **and** their **parameters** each time → every epoch sees different versions.

### Which data to augment
- **Training set only.**
- Augmenting validation/test data → **data leakage** (test examples are just variants of training examples → over-optimistic scores).
- Order: **1. split** into train / validation / test **first**, **2. then** augment the training set.

### When to augment: offline vs real-time

| | **Offline** | **Real-time (online)** |
|---|---|---|
| When | Precompute transformed copies **before** training | Transform **during** training, each batch |
| Hardware | Usually **CPU** → slower | Usually **GPU** (e.g. `torchaudio.transforms`) → faster |
| Storage | **More** (stores all copies) | None extra |
| Compute | Done once → cheaper in the long run | Repeated every epoch → expensive in the long run |
| Code | Separate from model code | **Coupled** with the model code |
| Variety | Fixed set of copies | New random version every epoch |
| Deployment | — | Easier (augmentation lives in the training pipeline) |

### The golden rule
- **Augmented samples must be credible** — they must still sound like a realistic example of the **same class**.
- **Too extreme** augmentation **lowers accuracy**: it can create **implausible** examples or **change the class meaning** (e.g. a huge time-stretch turns drum & bass into something hip-hop-like but keeps the "drum & bass" label; a pitch shift of an octave changes an instrument's character).

### Raw-audio transformations

| Transform | What it does | Notes |
|---|---|---|
| **Time shifting** | Move the audio earlier/later (roll or pad) | Teaches position invariance |
| **Time stretching** | Change speed **without** changing pitch | `librosa.effects.time_stretch(y, rate)`: rate > 1 faster, < 1 slower |
| **Pitch scaling** | Change pitch **without** changing speed | `librosa.effects.pitch_shift(y, sr, n_steps)` |
| **Noise addition** | Add random noise | Robustness to noisy recordings |
| **Impulse response addition** | Convolve with a room/device IR | Simulates reverb / different spaces |
| **Low/high/band-pass filters** | Remove frequency regions | Simulates phones, cheap speakers |
| **Polarity inversion** | Multiply by −1 | Sounds identical to humans, but the waveform numbers change for the model |
| **Random gain** | Multiply by a random factor | Robustness to recording level |

- **Lab code (dataaugmentation.py):**
  - `add_white_noise`: `noise = np.random.normal(0, signal.std(), size)`; `signal + noise * factor`.
  - `time_stretch(signal, rate)`; `pitch_scale(signal, sr, num_semitones)`; `random_gain`: × `uniform(min, max)`; `invert_polarity`: × −1.
- **Worked — time stretch:** 30 s clip, rate 2 → **15 s**, same pitch. Rate 0.8 → 37.5 s.
- **Worked — pitch scale +4 semitones:** frequency ratio $2^{4/12} = 1.26$ (A4 440 Hz → 554.4 Hz, C♯5), same duration.
- **Worked — noise level (beyond the slides):** factor 0.5 means noise std = 0.5 × signal std → SNR = $20\log_{10}(1/0.5)$ = **6.02 dB** (quite noisy). Factor 0.1 → **20 dB**.

$$\text{SNR}_{\text{dB}} = 20\log_{10}\!\left(\frac{\text{RMS}_{\text{signal}}}{\text{RMS}_{\text{noise}}}\right)$$

### Spectrogram transformations
- **Time masking** — blank out (set to 0/mean) a random block of **consecutive time frames**.
- **Frequency masking** — blank out a random band of **consecutive frequency bins/Mel bands**.
- Also **time stretching** and **pitch scaling** applied to the spectrogram.
- Why masking works: forces the model to use **several cues** instead of relying on one region (like dropout on the input). This style of masking is called **SpecAugment**.

| | Raw-audio augmentation | Spectrogram augmentation |
|---|---|---|
| Applied to | Waveform, before feature extraction | Spectrogram / Mel-spectrogram |
| Examples | Noise, gain, IR, filtering, shift, stretch, pitch | Time masking, frequency masking, stretch, pitch |
| Cost | Must recompute features after | Cheap, fast on GPU |

### Augmentation libraries

| Library | Key features | Online/offline | Hardware |
|---|---|---|---|
| **librosa** | Excellent audio processing; **basic time stretch & pitch shift** | **Offline** | CPU |
| **audiomentations** | **Loads of transforms** (raw + spectrogram); **augmentation chains** (`Compose`); integrates with Keras/PyTorch | Online + offline | **CPU only** |
| **torch-audiomentations** | Inspired by audiomentations; **PyTorch-focused**; decent number of transforms | **Online** | **GPU** |
| **torchaudio.transforms** | **Time/frequency masking**, time stretch, pitch shift; chains; perfectly integrated with PyTorch | **Online** | **GPU** |

- **Which to use:** minimal needs → **librosa** · using PyTorch → **torchaudio** · PyTorch + more transforms → **torch-audiomentations** · complex augmentation needs → **audiomentations**.

> **Exam answer:** Augmentation applies credible, randomly chosen transformations (noise, stretch, pitch shift, gain, IR, filtering, time/frequency masking) to the **training set only, after splitting**, to cover the problem space, reduce overfitting and improve robustness — but it never fully replaces real extra data, and extreme transforms can change the label's meaning.

---

## Week 10 — Music Recommendation Systems

### Where it fits
- Symbolic representation → synthesis → MIR (features) → classification (labels) → **recommendation: select and rank music for a listener**.

### What a recommender system is
- Algorithms that **personalise content by predicting user preferences**.
- Feedback types:
  - **Explicit** — ratings, likes (clear but rare).
  - **Implicit** — plays, skips, replays (plentiful but noisy).
- **Goal:** select and **rank** relevant items while supporting **long-term satisfaction, discovery, diversity and user control** (not just short-term clicks).

### Music recommenders
- Personalise tracks, artists, albums, playlists using: **audio features**, **metadata**, **lyrics**, **social signals** (what similar listeners play), **context** (listener's situation).
- Music is harder because:
  - tracks are **short** → each play gives little information;
  - **context shifts quickly** (study → commute → gym);
  - users **replay** songs a lot (repetition is normal, unlike films).

### Why music is special

| Challenge | Meaning |
|---|---|
| **Enormous catalogues** | 100M+ tracks → huge search space |
| **Constant cold start** | New songs/artists daily with no interaction data |
| **Context matters** | Time, location, device, activity |
| **Sequence awareness** | Order of plays in a session predicts the next track |
| **Bias & fairness** | Less-popular artists need fair exposure |

### Data and signals

| Signal family | Examples |
|---|---|
| **User–item interaction** | Play, completion, skip, save, replay |
| **Audio content** | Mel spectrogram, MFCC, tempo, key, embedding |
| **Text & metadata** | Title, artist, genre, tags, lyrics |
| **Context** | Time, device, activity, session |
| **Social / co-listening** | Shared listeners, playlists, communities |

### Four technique families
1. Collaborative filtering (CF) · 2. Content-based filtering (CBF) · 3. Context-aware & session-based · 4. Hybrid.

### Collaborative filtering (CF)
- **Assumption:** **similar users like similar music**, and tracks often **co-listened** are related. Uses **only the user–item interaction patterns** — needs **no understanding of the audio**.
- Data = a **user–item matrix** (rows users, columns tracks, cells = play counts/ratings; mostly empty).

**1. Memory-based (neighbourhood) CF**
- **User–user:** find listeners with similar histories → recommend what they like that you haven't heard.
- **Item–item:** find tracks played by the same listeners → recommend tracks similar to the one playing now.
- Good baselines, easy to explain, fast **candidate generation**.

**2. Model-based CF (matrix factorisation)**
- Learn a compact vector (**latent factors**) for each user $\mathbf{p}_u$ and each track $\mathbf{q}_i$ capturing taste/style.
- Predicted preference = **dot product**:

$$\hat{r}_{ui} = \mathbf{p}_u \cdot \mathbf{q}_i = \sum_k p_{uk}\,q_{ik}$$

- **Worked:** user $\mathbf{p}_u$ = [0.9, 0.1] (say: "energetic", "acoustic"); track A $\mathbf{q}_A$ = [0.8, 0.2] → 0.72 + 0.02 = **0.74**; track B $\mathbf{q}_B$ = [0.1, 0.9] → 0.09 + 0.09 = **0.18** → recommend A.
- Beyond the slides: the factors are learned by making $\mathbf{p}_u\cdot\mathbf{q}_i$ match the **known** cells (e.g. least squares with regularisation, via SGD or alternating least squares); the empty cells are then filled by the predictions.

**Implicit feedback and weighting**
- Explicit ratings are rare → rely on plays, replays, skips, likes; give **stronger signals more confidence** (e.g. more plays → higher weight; a common form is $c_{ui} = 1 + \alpha \cdot \text{plays}_{ui}$).

| Signal | Possible interpretation |
|---|---|
| Like / rating | Relatively strong explicit preference |
| Full play | Positive interest — **or passive listening** |
| Replay | Strong interest — or accidental |
| Early skip | Possible dislike, wrong context, or interruption |
| Playlist addition | Strong positive intent |
| Search + immediate play | Strong short-term intent |
| **No play** | Usually **unknown**, not necessarily dislike |

**CF pros & cons**

| Pros | Cons |
|---|---|
| No item feature extraction needed | **Cold start** — new users (no history) and new tracks (no plays) |
| Highly personalised; **serendipitous** discoveries | **Popularity bias** — learns from past plays, so popular tracks get pushed more and niche ones stay hidden (a feedback loop) |
| Works for "abstract" items like music | **Sparsity** — thin/fragmented data weakens similarities and factors |
| Captures taste; scales to large catalogues | |

### Content-based filtering (CBF)
- Recommend tracks **similar in content** to music you already like.
- Data: **audio** (tempo, key, timbre, energy → learned **embeddings**), **metadata** (artist, genre, year, mood tags), **lyrics/NLP** (themes, sentiment, keywords).
- Turn each track into a **vector**, then measure similarity, e.g. **cosine similarity**:

$$\cos(\mathbf{a},\mathbf{b}) = \frac{\mathbf{a}\cdot\mathbf{b}}{\|\mathbf{a}\|\,\|\mathbf{b}\|}$$

- **Worked:** $\mathbf{a}$ = [1, 2, 0], $\mathbf{b}$ = [2, 3, 1] → dot = 2 + 6 + 0 = 8; $\|\mathbf{a}\| = \sqrt5 = 2.236$; $\|\mathbf{b}\| = \sqrt{14} = 3.742$ → cos = 8/8.367 = **0.956** (very similar). Cosine ignores vector length, so it compares **direction** (style), not magnitude.
- **Audio → track embedding pipeline:** audio → Mel spectrogram/MFCCs → (neural network) → **track embedding** (compact vector of timbre, instrumentation, rhythm, harmony, mood, production style) → **similarity search**.

| CBF pros | CBF cons |
|---|---|
| Handles **new-item cold start** (a new track can be embedded before anyone plays it) | Doesn't solve a **brand-new user** with no stated interests (needs onboarding choices, context, popularity/editorial priors, demographics) |
| **Transparent/explainable** ("similar tempo, timbre, mood") | **Limited novelty** — keeps recommending similar items → low diversity, **over-specialisation** |
| | Needs rich, accurate metadata or feature extraction |
| | Misses **community trends** without collaborative signals |

### Context-aware and session-based recommendation
- **Context-aware:** adds **situational variables** (time, device, location, activity) to the user–track score — e.g. calm music at 11 pm on a phone, upbeat at the gym.
- **Session-based:** predicts the next item from the **ordered interactions in the current session** only (short, time-bounded) — ideal for **anonymous users** or taste that changes by situation. (Typically sequence models: Markov chains, RNNs, transformers.)
- Tasks: **next-song prediction**, **playlist continuation**, **session re-ranking**.
- Benefits: better "what's next?" accuracy; handles rapid mood shifts.
- **Signals:** actions (plays, skips, likes/dislikes, add-to-playlist, replays), context (time-of-day, device, location), **sequence features** (order, recency, session start/end markers).

### Hybrid models
- **Combine** signals (collaborative behaviour + track content + listening context): **CF captures taste communities; content handles cold start**.
- Result: robust to sparse data, better **coverage** and control. Standard in real streaming/video/shopping systems.
- Ways to combine (beyond the slides): **weighted** (blend scores), **switching** (use CBF for new tracks, CF otherwise), **feature combination** (one model fed both interaction and content features), **cascade** (one method generates candidates, another re-ranks).

### Technique comparison

| | CF | CBF | Context/session | Hybrid |
|---|---|---|---|---|
| Uses | User–item interactions | Item content (audio, metadata, lyrics) | Situation + recent sequence | All of these |
| New track | ❌ cold start | ✅ | Partly | ✅ |
| New user | ❌ | ❌ (needs some interests) | ✅ (session only) | Better |
| Novelty/serendipity | High | Low | Medium | Tunable |
| Explainability | "Similar listeners liked it" | "Sounds like X" | "Fits your session" | Mixed |

### Challenges and ethics
- **Cold start & sparsity** — little history → weak predictions.
- **Popularity bias & fairness** — popular music dominates; under-represented artists get less exposure.
- **Transparency & explainability** — users should know *why* a track was suggested.
- **Privacy** — collect only the behavioural data needed and protect it.
- **Curation power & gatekeeping** — algorithms and editors shape what people discover, which affects culture and artists' careers.

- **Evaluating recommenders (beyond the slides):** precision@k = relevant items in the top k ÷ k; recall@k = relevant items in the top k ÷ all relevant items. **Worked:** top-10 list contains 4 tracks the user later saved, out of 8 they saved overall → precision@10 = 0.4, recall@10 = 0.5.

> **Exam answer:** A hybrid recommender combines collaborative filtering (taste from user–item interactions, via neighbours or latent-factor dot products), content-based filtering (track embeddings compared with cosine similarity, solving new-track cold start) and context/session signals, to rank music that is relevant yet diverse.

---

## Week 10 — Introduction to Generative Music AI

### Classifying generative music systems — five questions
1. **What's the goal?** Melody, chord progressions, drums, loops, full tracks, jazz improvisation; for films, games, ads, concerts, social media.
2. **Who uses it?** Composers, songwriters, developers, researchers, consumers, marketing agencies.
3. **How autonomous is it?** A spectrum: **human–machine co-creation** → **human supervision** → **fully autonomous**.
4. **How is music generated?** The algorithm/technique (rules, probabilistic models, neural networks…).
5. **How is music represented?** **Symbolic** (MIDI, ABC, MusicXML) or **audio**.

### The ideal music representation
- Objective and quantifiable · easy to manipulate · captures **all** musical details · **compact**. No single representation does all four → trade-off between symbolic and audio.

### Symbolic representations
- Encode music as **symbols** (notes, instruments) — like a **score** — in a form a machine can digest.

| Type | Encodes | Tuple |
|---|---|---|
| **MIDI** | Performance events | (timestamp, MIDI note, velocity) |
| **MusicXML** | Full notation in XML | e.g. `<step>E</step><alter>-1</alter><octave>4</octave><duration>2</duration><type>half</type>` = E♭4 half note |
| **Piano roll** | Grid of pitch × time | (pitch, t_start, t_end) |
| **Tablature** | Guitar fingering | (string, fret, duration) |
| **ABC** | Plain-text score | e.g. `CCGG|AAG2|FFEE|DDC2|` |

- **Piano roll as a matrix (beyond the slides):** 128 pitch rows × time-step columns, 1 = note on. **Worked:** 8 bars of 4/4 at 16th-note resolution → 8 × 16 = 128 time steps → a 128 × 128 binary matrix — tiny compared with audio.
- Linked disciplines: music theory, composition, computational musicology.
- **Symbolic generation example:** a GPT-2-style transformer (MuseNet) trained on MIDI files that **predicts the next token**.
  - **How next-token generation works (beyond the slides):** music is turned into a sequence of **tokens** (e.g. `NOTE_ON_60`, `TIME_SHIFT_120`, `NOTE_OFF_60`, `VELOCITY_80`). The model learns $P(\text{next token} \mid \text{previous tokens})$; generation samples one token, appends it, and repeats (**autoregressive**). Same idea as text language models.

| Symbolic pros | Symbolic cons |
|---|---|
| **Compact** | **Oversimplified** — musical limitations |
| Easy to manipulate | **Limited performance info** (expression, timing nuance) |
| Clear and precise | **No production info** (timbre, mixing, effects) |
| Lots of **compositional** info | **Output isn't audio** — must be rendered by a synth |
| Captures **long-term dependencies** (structure) | |
| **Small models** | |

- **Symbolic is ideal** when **structure + composition** is the focus — notated Western music (classical, jazz).
- **Not ideal** when **performance + production** is the focus:
  - **EDM** — built on synthesised timbres, drum patterns, loops, effects, automation, mixing and sound design, not a written score.
  - **Drone music** — a sustained/repeated tone that develops through gradual changes in timbre, texture, loudness, filtering and space, not through separate notes.

### Audio representations
- **Waveform** (raw samples) · **Spectrogram** (time–frequency) · **Audio embeddings** (compact learned vectors, e.g. [0.34, 0.55, 0.23, 0.36, …]).
- Linked disciplines: digital signal processing, MIR, sound design, music cognition.
- **Audio generation** can output a waveform directly, or a spectrogram that is then converted to audio (beyond the slides: a magnitude spectrogram has no phase, so a **vocoder**/phase reconstruction step is needed).
- Example audio-based models: **Jukebox**, **MusicLM**, **MusicGen**, **RAVE**.

| Audio pros | Audio cons |
|---|---|
| Lots of **performance** info | **Huge dimensionality / size** |
| Lots of **production** info | Difficult to manipulate |
| Complex and rich | **No compositional info** (no explicit notes/structure) |
| **Output is audio** directly | Large models |
| | Hard to capture **long-term dependencies** |

- **Why audio is so large — worked (beyond the slides):** 30 s at 44.1 kHz mono = 30 × 44 100 = **1 323 000 samples**, versus maybe ~100 note events for the same 30 s in MIDI. Keeping a chorus consistent with a verse 60 s earlier means relating samples millions of steps apart → hard long-term structure. That's why audio models often generate compressed **embeddings/tokens** from a neural audio codec instead of raw samples.
- **Audio generation is ideal** for **performance + production** focus (EDM, drone); **not ideal** for **structure + composition** (notated classical music).

### Symbolic vs audio generation — summary

| | Symbolic | Audio |
|---|---|---|
| Like | A **score** | A **recording** (waveform or a transform of it) |
| Strong on | **Compositional** detail | **Performance & production** detail |
| Model size | Small, compact | Large |
| Output | Needs **rendering** to audio | **Directly** audio |
| Long-term structure | Easier | Harder |
| Best for | Classical, jazz, notated music | EDM, drone, sound design |

> **Exam answer:** Generative music systems are classified by goal, user, autonomy, technique and representation; symbolic generation (MIDI/ABC/MusicXML, often next-token prediction) is compact and good at composition and long-term structure but must be rendered to sound, while audio generation (waveform/spectrogram/embeddings) captures performance and production directly but is huge and struggles with long-range structure.
