# Sample-Based and Vector Synthesis, Music Information Retrieval and Genre Classification

**Covers:** Lecture 3-2 — Sample-Based Synthesis, Vector Synthesis, Timbral Interpolation and Wave Sequencing · Lecture 4-1 — Music Information Retrieval · Lecture 5-1 — Music Genre Classification (+ sample_based_synthesis.py, vector_synthesis.py, onset_detection_from_scratch.py, spectrum_spectrogram.py, prepare_genre_dataset.py, genre_classification_cnn)

---

## Week 6 — Sample-Based Synthesis, Vector Synthesis and Wave Sequencing

### Sample-based synthesis
- **Sample-based synthesis** = generate notes from **recorded audio**. A **sampler**: selects a source sample → changes its playback parameters (rate/pitch) → applies envelopes/filters → mixes it into the output.
- **Basic principles:**
  1. Record a number of notes across the instrument's range.
  2. Assign each sample to a **group of keys** (a **key zone**). Within the zone, the sample is **pitch-shifted** for each key.
  3. Add effects to enhance the sound.
- Pros: can sound **realistic** (it *is* the real instrument). Cons: needs **lots of memory**; hard to get **natural expression** (every playback of a sample is identical).

### Stretch factor (playback-rate ratio)

$$r = 2^{\,n/12} \qquad r = \frac{f_{\text{target}}}{f_{\text{root}}}$$

- $r$ = playback-rate ratio; $n$ = transposition in semitones.

| n (semitones) | r | Effect |
|---|---|---|
| −12 | 0.5 | Octave down, **twice as long** |
| −5 | ≈ 0.749 | Down a fourth |
| 0 | 1.0 | Original |
| +7 | ≈ 1.498 | Up a fifth |
| +12 | 2.0 | Octave up, **half as long** |

- **Worked:** root 220 Hz, target 330 Hz → $r = 330/220 = 1.5$ (≈ +7 semitones).
- **Pitch and duration are linked:** playing faster raises pitch **and** shortens the sound by $1/r$.
  - **Worked:** 1 s sample (44 100 samples) at $r = 1.5$ → new length = 44 100/1.5 = **29 400 samples = 0.667 s**.
- Also shifts the **formants/body resonances**, so big shifts sound unnatural ("chipmunk" up, "slowed-down" down). → **Multi-sampling** (a sample every few notes) keeps shifts small.

### Sampler code steps
- **load_sample:** `wavfile.read` → stereo → mono with `np.mean(axis=1)` → float32 → **normalise** `audio / max(abs(audio))`.
- **create_note_from_sample:** `pitch_ratio = target_f / sample_f`; `new_length = int(len(sample) / pitch_ratio)`; `resample(sample, new_length)`; then **trim** (if longer than the note) or **zero-pad** (if shorter) to `duration × SAMPLE_RATE`.
- **synthesize_event:** pitch → freq, beats → seconds, create note, × dynamic.
- **create_melody:** buffer of zeros for `max(onset + duration)`; `melody[start:end] += note_audio`; normalise.
- **Beyond the slides — making samples expressive:**
  - **Velocity layers** — record soft/medium/loud versions; choose by velocity (loud piano is brighter, not just louder).
  - **Looping** — loop a steady section so a note can sustain longer than the recording.
  - **Sample-rate mismatch** — if the file is 48 kHz and the output 44.1 kHz, include $48\,000/44\,100$ in the rate, or every note plays ~1.5 semitones flat.

### Three ways to make an evolving timbre

| | **Vector synthesis** | **Timbral interpolation** | **Wave sequencing** |
|---|---|---|---|
| Sources | **Several active at once** (simultaneous) | Two states, A and B | **One after another** (sequential) |
| Question | "What **proportion** of each source is heard now?" | "What lies **between** A and B?" | "**Which** source is active now, and what's **next**?" |
| Control | **XY position** / source weights | Interpolation factor $\alpha$ | **Step list** + timing |
| Result | Dynamic mixture | Continuous transition | Sequential timbral evolution |
| Programming idea | Bilinear mixing | Weighted interpolation | Scheduling + crossfades |

- Shared goal: **control how timbre changes over time**. A "source" can be an oscillator, a sample, an interpolated sound, a sequence, or a whole synth engine.

### Vector synthesis
- **Dynamic mixing of several simultaneous sources**, usually **four** placed at the corners of an **XY plane** (A bottom-left, B bottom-right, C top-left, D top-right).
- The **control position** sets each source's contribution; moving it changes the mix → changes the timbre.
- Path controlled by a **joystick**, envelope, LFO, MIDI controller or automation.
- **Static position** = fixed weights → stable mix (a starting point, not the point of the technique). **Dynamic trajectory** = weights change continuously → timbre moves through the source field.

**Bilinear interpolation weights** ($0 \le x, y \le 1$):

$$w_A = (1-x)(1-y) \quad w_B = x(1-y) \quad w_C = (1-x)y \quad w_D = xy$$

$$\text{output} = w_A A + w_B B + w_C C + w_D D$$

- Weights **always sum to 1**: $(1-x+x)(1-y+y) = 1$ → the overall level stays steady while the balance changes.
- **Worked — centre (0.5, 0.5):** every weight = 0.25.
- **Worked — (0.25, 0.75):** $w_A = 0.75 \times 0.25 = 0.1875$ · $w_B = 0.25 \times 0.25 = 0.0625$ · $w_C = 0.75 \times 0.75 = 0.5625$ · $w_D = 0.25 \times 0.75 = 0.1875$ · sum = 1.0. Source C dominates.
- **Corner (1, 0):** $w_B = 1$, others 0 → only B.
- Code must raise `ValueError` if x or y is outside [0, 1].
- Lab "static" example: sine 0.4 + square 0.2 + saw 0.3 + triangle 0.1 (weights sum to 1), then normalise × amplitude.

### Timbral interpolation (morphing)
- Calculate **intermediate states** between two sound representations (A and B).

$$y(t) = (1-\alpha)\,A(t) + \alpha\,B(t)$$

- $\alpha = 0$ → A · $\alpha = 0.5$ → equal mix · $\alpha = 1$ → B. Sweeping $\alpha$ over time morphs A into B.
- **Worked:** $\alpha = 0.3$, $A(t) = 0.8$, $B(t) = -0.2$ → $0.7 \times 0.8 + 0.3 \times (-0.2) = 0.56 - 0.06 = 0.50$.
- Vector synthesis is effectively 2-D interpolation between 4 sources.

### Wave sequencing
- **Schedule different waves/samples over time** as an ordered list of steps.
- Each step may specify: **source**, **duration**, **pitch offset**, **amplitude**, **crossfade time**, **repeat/probability**.
- Render: for each step take `int(duration × sr)` samples of the source, × amplitude, then `np.concatenate`.
  - **Worked (44.1 kHz):** steps of 0.20 s, 0.30 s, 0.10 s → 8820 + 13 230 + 4410 = **26 460 samples = 0.6 s**.
- **Crossfades** between steps make transitions **smoother** (no clicks or abrupt timbre jumps): fade the outgoing step down while the next fades up over a short overlap.
  - Beyond the slides: a **linear** crossfade dips in loudness halfway for unrelated sources; an **equal-power** crossfade ($\cos$/$\sin$ gains) keeps loudness steady.

> **Exam answer:** Sample-based synthesis replays recordings at rate $r = 2^{n/12}$ (which also changes duration by $1/r$); vector synthesis mixes simultaneous sources with XY bilinear weights that sum to 1; wave sequencing plays sources as timed steps, ideally with crossfades.

---

## Week 7 — Music Information Retrieval (MIR)

### What MIR is
- **MIR** = interdisciplinary field that **extracts, organises, searches and evaluates information from music data**.
- **Inputs:** audio, MIDI/MusicXML/ABC, lyrics & metadata, scores & annotations, user interaction data.
- **Outputs:** detected events and beats, pitch/melody, audio features, labels and similarity scores, search results/recommendations.

| Task | Question | Output |
|---|---|---|
| **Onset detection** | When did events begin? | Timestamps |
| **Beat & tempo** | Where is the pulse, how fast? | Beat times, BPM |
| **Pitch/melody estimation** | Which f0 is present? | Hz or note name |
| **Classification** | What category? | Instrument/genre label |
| **Similarity & retrieval** | Which items are most alike? | Ranked results |
| **Automatic transcription** | Which symbolic events explain the audio? | MIDI / score |
| **Recommendation** | What should be suggested next? | Playlist / ranking |

### Applications
- **Libraries & archives:** catalogue search uses metadata (title, composer, performer, genre); MIR adds **content-based** search (similar melodies/rhythms, instruments, tempo/key/chords, repeated sections, duplicates). Helps **legacy collections** with missing metadata, unlabelled/noisy recordings and collections too big to annotate — but **expert verification** is still needed.
- **Copyright:** extract **audio fingerprints** and features from new releases; compare with databases of protected works; report matching passages, timestamps and transformations (pitch shift, time stretch). **A high similarity score is evidence of a possible match, not proof of infringement.**
- **Recording studio:** score following, aligning recordings with MIDI/MusicXML, comparing takes, auto-labelling sections, navigating multitrack sessions.

### Time domain vs frequency domain

| | Time domain | Frequency domain |
|---|---|---|
| Shows | Amplitude over time (the waveform) | Energy across frequencies (spectrum) |
| Computed by | Directly from samples | Fourier transform on short frames |
| Strengths | Cheap, simple, **real-time** friendly | Reveals **harmonics**, spectral shape |
| Applications | Amplitude analysis, silence/clipping detection, attack/decay, **onset detection**, segmentation | **Pitch detection**, harmonic/timbre analysis, filtering, bandwidth, spectral onset detection |
| Limitations | Sensitive to level & noise; no pitch/harmony info; weak for soft/legato onsets; amplitude ≠ loudness | Loses precise **time position** within a frame |

- Neither is universally better — **choose by task**.

### Frames, windows and hop length
- Music changes over time → analyse **short, overlapping frames**.
- **Frame length** = samples analysed together. Longer → **better frequency resolution**, **worse time localisation**, more computation.
- **Hop length** = samples the frame moves forward each step. Shorter → more feature values per second, better tracking of changes, **more overlap**, more computation.
- **Window function** (e.g. Hann) tapers samples near frame edges → avoids abrupt discontinuities → reduces **spectral leakage**.

$$\text{frame duration} = \frac{\text{frame length}}{f_s} \qquad \text{hop duration} = \frac{\text{hop}}{f_s} \qquad \text{feature rate} = \frac{f_s}{\text{hop}}$$

$$\text{overlap} = \frac{\text{frame} - \text{hop}}{\text{frame}} \qquad \text{number of frames} \approx 1 + \left\lfloor\frac{N - \text{frame}}{\text{hop}}\right\rfloor$$

- **Worked ($f_s$ = 22 050, frame 2048, hop 512):** frame = 2048/22 050 ≈ **0.0929 s**; hop = 512/22 050 ≈ **0.0232 s**; feature rate = 22 050/512 ≈ **43.07 values/s**; overlap = 1536/2048 = **75 %**.
- **FFT bin spacing (beyond the slides):** $\Delta f = f_s / N_{\text{FFT}}$ = 22 050/2048 ≈ **10.77 Hz**; `rfft` gives $N/2 + 1 = 1025$ bins (0 Hz to Nyquist). Bigger frame → finer $\Delta f$.

### Amplitude (peak) envelope

$$E[m] = \max_{n \in \text{frame } m} |x[n]|$$

- One peak value per frame: `np.max(np.abs(frames), axis=1)` (each row = one frame, so `axis=1` works across the samples in a frame).
- Shows attacks, decays, amplitude changes, silent/active regions.
- Uses: sharp attacks, loud events, clipping, evidence for onsets.
- Limits: **sensitive to single noise spikes** (one extreme sample sets the value), depends on frame length, usually needs smoothing.

### RMS (root mean square) amplitude

$$\text{RMS}[m] = \sqrt{\frac{1}{N}\sum_{n=0}^{N-1} x_m[n]^2}$$

- **Square** (stops + and − cancelling) → **mean** (overall energy) → **square root** (back to amplitude scale).
- `np.sqrt(np.mean(frames * frames, axis=1))`.
- **Worked:** frame [0.5, −0.5, 0.5, −0.5] → RMS = √0.25 = **0.5**, peak = 0.5. Frame [0, 0, 0, 1] (one spike) → RMS = √(1/4) = **0.5**, peak = **1.0** → RMS is far less affected by the spike.

| | Peak envelope | RMS |
|---|---|---|
| Measures | Largest sample per frame | Average energy per frame |
| Smoothness | Jumpy | Smoother |
| Outliers/spikes | Very sensitive | Less sensitive |
| Equals loudness? | No | No |
| Uses | Attacks, clipping | Silence/activity detection, dynamics, segmentation, onsets |

### Onsets
- **Onset** = estimated **beginning of a musically significant event** (piano key struck, drum hit, sung note start).
- In **symbolic data** the onset is stored directly (`onset_beats`). In **audio** it must be **estimated** from evidence: rapid amplitude rise, spectral change, phase change, pitch/timbre change.
- An onset is **not** necessarily: a beat, the maximum-amplitude point, the first non-zero sample, or the start of a measure.
- Legato, bowed instruments, reverb and gradual attacks make onsets **ambiguous**.

### Onset detection algorithm (amplitude-change) — full worked example
**Settings:** $f_s$ = 1000 Hz · frame 100 · hop 50 · smoothing 3 frames · threshold radius 2 frames · sensitivity 3 · minimum gap 0.20 s · frame-centre offset = 100/2 = 50 samples.

1. **Frame** the audio: frame 0 = samples 0–99, frame 1 = 50–149, frame 2 = 100–199 …
2. **Peak envelope** (10 frames): [0.05, 0.06, 0.08, 0.60, 0.50, 0.12, 0.10, 0.70, 0.55, 0.12]
3. **Smooth** with a centred 3-frame moving average (zero padding at the edges):

$$E_s[m] = \frac{E[m-1] + E[m] + E[m+1]}{3}$$

   - Frame 2: (0.06 + 0.08 + 0.60)/3 = **0.247** · Frame 7: (0.10 + 0.70 + 0.55)/3 = **0.450**
   - Result: [0.037, 0.063, 0.247, 0.393, 0.407, 0.240, 0.307, 0.450, 0.457, 0.223]
   - Note: a **centred** average uses future frames too, so it **broadens** peaks and can **shift** them slightly.
4. **Positive change (onset strength):**

$$D[m] = E_s[m] - E_s[m-1] \qquad O[m] = \max(0, D[m])$$

   - Frame 2: 0.247 − 0.063 = **0.184** · Frame 5: 0.240 − 0.407 = −0.167 → **0**
   - Result ≈ [0.000, 0.026, 0.184, 0.146, 0.014, 0.000, 0.067, 0.143, 0.007, 0.000] (frame 0 = 0, no previous frame).
5. **Normalise** by the max (0.184): [0.000, 0.141, 1.000, 0.793, 0.076, 0.000, 0.364, 0.777, 0.038, 0.000]
   - Guard: if the max is 0 (silent audio), **don't divide** — otherwise 0/0 → NaN.
6. **Adaptive threshold** for each frame using its neighbourhood (±2 frames):

$$T[m] = \text{median}_{\text{local}} + 3\,(\text{MAD}_{\text{local}} + 0.01)$$

   - **MAD** = median absolute deviation = median of $|x_i - \text{median}|$ — a **robust** spread measure (not dragged by the big peak like standard deviation is).
   - 3 = sensitivity (higher → fewer detections); 0.01 = floor so silence doesn't give a zero threshold. Both are **tunable hyperparameters**.
   - Frame 2: neighbourhood [0.000, 0.141, 1.000, 0.793, 0.076] → median **0.141** → deviations [0.141, 0, 0.859, 0.652, 0.065] → MAD **0.141** → $T = 0.141 + 3(0.151) =$ **0.594**.
   - Full threshold: [0.594, 1.687, 0.594, 0.594, 1.486, 1.486, 0.334, 0.182, 0.777, 0.182]
7. **Candidates** = local maximum **and** above threshold.
   - Frame 2: 1.000 > 0.141, 1.000 ≥ 0.793, 1.000 > 0.594 ✔ · Frame 7: 0.777 > 0.364, > 0.038, > 0.182 ✔ → candidates **[2, 7]**.
8. **Minimum gap:** round(0.20 × 1000 / 50) = **4 frames**. 7 − 2 = 5 ≥ 4 → keep both (if closer, keep only the stronger).
9. **Frame → time** (frame centre):

$$t = \frac{\text{frame index} \times \text{hop} + \text{frame length}/2}{f_s}$$

   - Frame 2: (100 + 50)/1000 = **0.150 s** · Frame 7: (350 + 50)/1000 = **0.400 s**.
   - **Worked (other settings):** frame 20, hop 256, frame 1024, $f_s$ 22 050 → (5120 + 512)/22 050 = **0.2554 s** (without the centre offset you'd get 0.2322 s = frame start).

### Onset detector errors

| Error | Likely causes |
|---|---|
| **False positive** | Background noise, **reverberation**, tremolo, repeated peaks from one event, unrelated level jumps |
| **Missed onset** | **Soft attacks**, **legato**, bowed instruments, overlapping notes, gradual increases |
| **Timing offset** | Smoothing and frame size shift the estimate earlier/later |

- Works well for drums, plucked notes, piano, clear synth notes, percussive attacks.
- **Evaluation:** an estimate is correct if within a **tolerance window** (e.g. ±50 ms). Reference 1.000 s, estimate 1.031 s → |0.031| ≤ 0.050 → **match**.
- Then compute **precision, recall, F1** (see Genre Classification below). **Worked:** 12 true onsets, 10 detected, 8 matched → TP 8, FP 2, FN 4 → P = 0.80, R = 0.667, F1 = 0.727.

### Onset vs beat vs tempo

| | Onset | Beat | Tempo |
|---|---|---|---|
| Meaning | Start of a detected event | A regular **pulse** position | **Rate** of the pulse (BPM) |
| Example output | 0.25, 0.74, 1.23 s | 0.50, 1.00, 1.50 s | 120 BPM |
| Notes | Need not fall on beats | A beat can hold 0, 1 or many onsets | Global, local, or **ambiguous between metrical levels** |

### Global tempo estimation by autocorrelation
1. Compute the **onset-strength envelope**.
2. **Centre** it: $O_c[m] = O[m] - \text{mean}(O)$ — removes the constant positive baseline so the **periodic variation** stands out (otherwise every lag gets a large positive score).
3. **Autocorrelation** — compare the signal with a **delayed copy of itself**; a big sum means the pattern **repeats at that lag**:

$$R[\ell] = \sum_{m=0}^{N-1-\ell} O_c[m]\,O_c[m+\ell]$$

   - **Worked (beyond the slides):** $O_c$ = [1, −1, 1, −1] → $R[0] = 4$, $R[1] = -3$, $R[2] = 2$, $R[3] = -1$ → strongest non-zero lag = **2** (the pattern repeats every 2 frames).
   - Code normalises by $R[0]$ so values are ≤ 1.
4. **Restrict lags** to a realistic tempo range (e.g. 50–200 BPM).
5. Pick the lag $L$ with the **highest** autocorrelation in that range.
6. Convert lag → BPM using the envelope's sampling rate:

$$r = \frac{f_s}{\text{hop}} \qquad \text{beat period} = \frac{L}{r} \qquad \text{BPM} = \frac{60\,r}{L}$$

$$L_{\min} = \frac{60\,r}{\text{BPM}_{\max}} \qquad L_{\max} = \frac{60\,r}{\text{BPM}_{\min}}$$

- **Worked:** $f_s$ = 22 050, hop 256 → $r$ = **86.13 frames/s**. At 120 BPM, beat = 0.5 s → $L = 0.5 \times 86.13 ≈ 43.07$ frames. Lags are whole numbers: $L = 43$ → BPM = 60 × 86.13/43 = **120.2**.
- **Worked lag range (50–200 BPM):** $L_{\min} = 5168/200 = 25.8$ → 25 · $L_{\max} = 5168/50 = 103.4$ → 103.
- **Half/double-tempo ambiguity is normal:** a pattern repeating every beat also repeats every 2 beats, so peaks appear at $L$, $2L$, $L/2$ → 60, 120, 240 BPM can all be "right" at different metrical levels. That's why the code returns **ranked candidates**.
- **Failure modes:** syncopation, weak attacks, irregular rhythm, tempo changes, very short clips, repeated subdivisions, strong off-beats.
- Robust systems add spectral onset features, multiple candidates, **tempo priors**, dynamic programming, beat tracking, local tempo.
- This algorithm estimates **global tempo only** — it does **not** do full beat tracking.

### Spectrum vs spectrogram

| | Spectrum | Spectrogram |
|---|---|---|
| Analyses | One frame/region | A **sequence** of overlapping frames (STFT) |
| Axes | Frequency × magnitude | **Time × frequency × magnitude (colour)** |
| Shows | **What** frequencies: f0, harmonics, brightness, noise | **When** they occur: attacks, sustained harmonics, pitch movement, timbre changes, silence |
| Temporal evolution | ❌ | ✅ |

- **Spectrum code:** take a frame → zero-pad if short → × `np.hanning(N)` → `np.abs(np.fft.rfft(...))` → frequencies `np.fft.rfftfreq(N, 1/sr)`.
- **Spectrogram code:** `librosa.stft(audio, n_fft, hop_length, window="hann")` → `np.abs` → `librosa.amplitude_to_db(S, ref=np.max)` (dB relative to the loudest value, so max = 0 dB).

### Pitch detection
- Estimate the **fundamental frequency $f_0$** of a voiced sound (A3 ≈ 220 Hz, A4 ≈ 440 Hz, A5 ≈ 880 Hz).
- Spectrum peaks at $f_0, 2f_0, 3f_0, \dots$ — but the **largest peak is not always $f_0$** (a strong 2nd harmonic → **octave error**; the fundamental may even be missing). So real estimators use **periodicity** + **sequence** models.
- **YIN (beyond the slides):** a time-domain method — for each candidate period τ, compute the **difference function** $d(\tau) = \sum (x[n] - x[n+\tau])^2$ (small when the signal repeats every τ), normalise it (cumulative mean), and pick the first dip below a threshold → $f_0 = f_s/\tau$.
- **pYIN (probabilistic YIN)** — `librosa.pyin()`: YIN generates **several $f_0$ candidates with probabilities**; then **Viterbi decoding** (an HMM) picks the most likely **smooth pitch sequence** and **voiced/unvoiced** state per frame.
  - Returns `f0` (Hz per frame, **NaN** = unvoiced), `voiced_flag` (True/False), `voiced_probability` (0–1).
  - `fmin`/`fmax` restrict the search range — a narrow realistic range improves results.
- **pYIN limits:** **monophonic only** (not polyphonic transcription); struggles with noise, weak/missing fundamentals, fast pitch changes, reverb, transients, pitches outside fmin–fmax, **octave errors**.

### MIR Python libraries

| Library | Onsets | Tempo/beat | Pitch | Best fit |
|---|---|---|---|---|
| **librosa** | `onset_strength()`, `onset_detect()` | `feature.tempo()`, `beat_track()` | `yin()`, `pyin()`, `piptrack()` | Teaching & research prototypes |
| **aubio** | `aubio.onset` | `aubio.tempo` | `aubio.pitch` (incl. YINFFT) | **Real-time** & command-line |
| **Essentia** | OnsetRate, OnsetDetection | RhythmExtractor2013 | PitchYinFFT … | Huge feature set, production research |
| **mir_eval** | Onset metrics | Beat/tempo metrics | Melody metrics | **Standardised evaluation** |

- **Don't expect identical results** from different libraries: different detection functions, filters, peak-picking, pitch models, tempo priors, confidence measures, defaults (and OS/Python/library versions). **Evaluate against reference annotations**, not against another library.

> **Exam answer:** MIR frames the audio (frame length vs hop trade-off), computes envelopes (peak or RMS), turns positive envelope changes into an onset-strength curve, picks peaks above an adaptive median+MAD threshold for onsets, and finds global tempo as $60r/L$ from the strongest autocorrelation lag of the centred onset curve.

---

## Week 8 — Music Genre Classification

### Binary vs multiclass

| Binary | Multiclass |
|---|---|
| 2 classes (e.g. music vs speech) | 3+ classes (e.g. 10 genres) |
| Output: 1 sigmoid unit (probability of class 1) | Output: **softmax** over all classes |
| Loss: binary cross-entropy | Loss: (sparse) categorical cross-entropy |

### Step 1 — Preparing the data
- **Dataset: GTZAN** — **10 genres × 100 tracks × 30 s** ("the MNIST of sounds"). Includes audio, Mel-spectrogram images, and two CSVs of features (mean & variance per 30 s track, and per **3 s** segment = 10× more rows). One corrupted file (jazz.00054.wav) must be deleted.
- **Increase training data by segmenting** each 30 s track into 3 s pieces → 10× more examples. (A simple form of **data augmentation**.)
  - Keep all segments of one track in the **same split** (train *or* test), otherwise near-identical audio leaks into testing and inflates accuracy.
- Extract **MFCCs** for each segment → save to **JSON** (`prepare_genre_dataset.py`).
- **Worked shape:** 3 s at 22 050 Hz = 66 150 samples; hop 512 → 66 150/512 ≈ 129.2 → **130 frames**; 13 MFCCs → input shape **(130, 13, 1)** (time, coefficients, channel).

### Why a Mel scale
- **Psychoacoustic experiment:** C2→C4 (65 → 262 Hz) and G6→A6 (1568 → 1760 Hz) both differ by ≈ 200 Hz, but the first sounds **much** bigger. Ratio 262/65 ≈ 4.03 (**2 octaves**) vs 1760/1568 ≈ 1.12 (**2 semitones**). → Pitch is perceived **logarithmically**.
- **Mel scale (beyond the slides)** — a perceptual pitch scale, roughly linear below 1 kHz and logarithmic above:

$$m = 2595 \log_{10}\!\left(1 + \frac{f}{700}\right)$$

  - 1000 Hz → **1000 mel**. 65 → 100 mel, 262 → 358 mel (gap ≈ **258 mel**); 1568 → 1325 mel, 1760 → 1416 mel (gap ≈ **92 mel**) — matches what we hear.

### Mel spectrogram
- Spectrogram whose frequency axis is grouped into **Mel bands** (triangular filters, narrow at low f, wide at high f) → energy per Mel band per frame.
- Why for deep learning: a **2-D image-like** representation → **CNNs** can learn local time–frequency patterns.
- Uses: speech recognition, instrument classification, genre classification, sound-event detection.

### MFCCs (Mel-Frequency Cepstral Coefficients)
- A **compact** summary of the **spectral envelope (overall shape)** of each frame — a small vector (e.g. 13 values) instead of the whole spectrum. A sequence of vectors shows how timbre changes over time.
- **How they're computed (beyond the slides):** frame + window → FFT → power spectrum → **Mel filterbank** → **log** (matches loudness perception) → **DCT** (decorrelates; low coefficients = broad spectral shape) → keep the first ~13.
  - "Cepstral" = spectrum-of-a-(log)-spectrum. Low coefficients ≈ timbre/"envelope"; fine pitch detail is mostly thrown away.
- Uses: speech/speaker recognition, instrument recognition, music classification, similarity/retrieval.

| | Mel spectrogram | MFCC |
|---|---|---|
| Keeps | Full time–frequency detail | Compact spectral-shape summary |
| Represents | **Energy in Mel bands over time** | **Coefficients describing spectral envelope over time** |
| Size | Large 2-D (e.g. 128 bands × frames) | Small (e.g. 13 × frames) |
| Best when | Detailed spectral patterns matter; big models/data | Smaller input wanted; less data/compute |

- Neither is universally better — depends on task, data and model.

### Step 2 — The neural network (5 steps)
1. **Build** (architecture) → 2. **Compile** (optimiser, loss, metrics) → 3. **Train** → 4. **Evaluate** (unseen test data) → 5. **Predict** (new inputs).

### Model architecture (MFCC → genre CNN)
```
Input (frames, 13, 1)
3 × [Conv2D (32 → 64 → 128 filters, 3×3, same, no bias) → BatchNorm → ReLU → MaxPool 2×2 → Dropout (0.20 → 0.25 → 0.30)]
GlobalAveragePooling2D → Dense 128 ReLU → Dropout 0.35 → Dense(num_classes, softmax)
```
- **ANN** = network of artificial neurons that learn by adjusting **weights**. **CNN** = uses small **learnable filters** that slide over the input to detect **local patterns** (here: attacks, spectral shapes, timbre changes across time × MFCC).
- **Input layer:** declares the shape (time frames, MFCCs, 1 channel). **Hidden layers:** early = simple local patterns; deeper = combinations → genre traits. **Output layer:** one neuron per genre.
- Why `use_bias=False` before BatchNorm: BN's learned offset (β) does the bias's job.
- **Worked parameter count:** first Conv2D = 3 × 3 × 1 input channel × 32 filters = **288** weights.

### Layer-by-layer meaning

| Layer | What it does | Why |
|---|---|---|
| **Activation function** | Turns a neuron's weighted sum into its output | Adds **non-linearity**; without it, stacked layers collapse into one linear transform |
| **ReLU** $\max(0, x)$ | 0 for negatives, $x$ for positives | Non-linear, cheap, reduces **vanishing gradients** vs sigmoid/tanh |
| **Softmax** | Turns outputs into probabilities in 0–1 that **sum to 1** | Gives a probability per genre; pick the max |
| **BatchNormalization** | Normalises activations per batch, then learns scale (γ) and shift (β) | **More stable, faster** training |
| **MaxPooling2D** | Keeps the max of each small region (2×2) | Smaller maps, less computation, keeps strongest features, slight shift-tolerance |
| **Dropout(p)** | Randomly zeroes a fraction $p$ of units during training | Prevents co-adaptation → **less overfitting** |
| **GlobalAveragePooling2D** | Averages each whole feature map to **one** number | **Far fewer parameters** than Flatten → less overfitting |

**Softmax:**

$$\text{softmax}(z_i) = \frac{e^{z_i}}{\sum_j e^{z_j}}$$

- **Worked:** logits [2.0, 1.0, 0.1] → $e^z$ = [7.389, 2.718, 1.105], sum 11.212 → **[0.659, 0.242, 0.099]**.

**GAP vs Flatten — worked:** with input (130, 13) after three 2×2 'same' pools → (17, 2, 128).
- Flatten → 17 × 2 × 128 = 4352 values → Dense(128) needs 4352 × 128 = **557 056** weights.
- GAP → 128 values → Dense(128) needs 128 × 128 = **16 384** weights (34× fewer).

### Compile
- **Optimiser:** `Adam(learning_rate=0.001)` (the code value).
- **Loss:** `sparse_categorical_crossentropy` — for **integer labels** (0–9). (`categorical_crossentropy` needs one-hot labels.)

$$\text{loss} = -\ln(p_{\text{true class}})$$

  - **Worked:** true genre gets 0.72 → loss = −ln 0.72 = **0.329**; if it got 0.10 → loss = **2.303** (confident wrong answers are punished hard).
- **Metric:** accuracy = % correctly classified.

### Optimisers — what Adam actually is (beyond the slides)

| Optimiser | Update idea | Pros | Cons |
|---|---|---|---|
| **SGD** | $w \leftarrow w - \eta\,g$ (step against the gradient) | Simple; with tuning often **generalises best** | One global learning rate; slow in ravines; sensitive to $\eta$ |
| **SGD + Momentum** | Keep a running average of gradients ($v = \beta v + g$) and step along it | Smooths noise, speeds through flat/ravine regions | Still one global rate |
| **RMSprop** | Divide each weight's step by a running average of **squared** gradients | **Per-parameter** adaptive step: big gradients → smaller steps | No momentum |
| **Adam** | **Momentum (1st moment)** + **RMSprop scaling (2nd moment)** + bias correction | Fast, stable, little tuning — good default | Can generalise slightly worse than tuned SGD |

- **Momentum part** = *which direction* (averaged, so noise cancels). **RMSprop part** = *how big a step for each weight* (parameters with consistently large gradients get damped).
- Pick **Adam** for quick, reliable training (like this lab). Pick **SGD+momentum** when you can tune the learning rate schedule and want the best final generalisation.

### Train
- `model.fit(X_train, y_train, validation_data=(X_val, y_val), epochs=100, batch_size=32, class_weight=…, callbacks=…)`
- **Epoch** = one full pass over the training data. **Batch size** = examples per weight update.
  - **Worked:** 8000 training segments, batch 32 → 8000/32 = **250 updates per epoch**.
- **Validation data** monitors **generalisation**; it **does not update weights**.
- **Class weights** — give rare genres more weight in the loss so the model isn't biased towards big classes. Common "balanced" formula: $w_c = \frac{N}{K \cdot n_c}$.
  - **Worked:** N = 1000, K = 10: a class with 100 examples → 1.0; a class with 50 → **2.0**.

| Callback | Setting | What it does |
|---|---|---|
| **EarlyStopping** | monitor val_accuracy, patience 15, restore_best_weights | Stops if no improvement for 15 epochs; reverts to the **best** epoch's weights |
| **ModelCheckpoint** | save_best_only | Saves the model each time val_accuracy hits a new best |
| **ReduceLROnPlateau** | monitor val_loss, factor 0.5, patience 5, min_lr 1e-6 | Halves the learning rate if val_loss stalls for 5 epochs (finer steps) |

- **Worked LR schedule:** 0.001 → 0.0005 → 0.00025 → … never below 0.000001.

### Evaluate
- `model.evaluate` → test loss & accuracy. `model.predict` → probability rows (each sums ≈ 1). `np.argmax(probs, axis=1)` → predicted labels.
- **classification_report:** per-genre **precision, recall, F1, support**.
- **Confusion matrix** (`normalize="true"`): row = actual genre, column = predicted; each row turned into proportions so genres with different counts are comparable. Off-diagonal cells show **which genres get confused** (e.g. rock ↔ metal).

$$\text{Precision} = \frac{TP}{TP + FP} \qquad \text{Recall} = \frac{TP}{TP + FN} \qquad F_1 = \frac{2PR}{P + R}$$

- **Precision** = of the clips predicted "jazz", how many really were jazz. **Recall** = of the real jazz clips, how many were found. **F1** = harmonic mean (high only if both are high). **Support** = number of true examples of that class.
- **Worked (jazz):** 40 predicted jazz, 30 correct; 50 actual jazz → P = 30/40 = **0.75**, R = 30/50 = **0.60**, F1 = 2(0.75)(0.60)/1.35 = **0.667**.
- **Accuracy can hide problems:** with 95 % rock, always predicting rock scores 95 % accuracy but **0 recall** on every other genre → look at per-class recall/F1 and the confusion matrix.
- `zero_division=0` → returns 0 instead of a warning when a class is never predicted.

### Predict
- Add a batch dimension: `x[np.newaxis, ...]` → shape (1, frames, 13, 1) (models always expect a batch).
- `predict(...)[0]` → the probability vector, e.g. [0.03, 0.10, **0.72**, 0.05, 0.10] → `argmax` = **2**, confidence 0.72.
- `np.argsort(p)[::-1]` lists genres from most to least likely.

> **Exam answer:** Audio is cut into 3 s segments and turned into MFCC (or Mel-spectrogram) matrices; a CNN of Conv→BatchNorm→ReLU→MaxPool→Dropout blocks, global average pooling and a softmax output is trained with Adam and sparse categorical cross-entropy, using validation-based early stopping, and judged with per-class precision/recall/F1 and a confusion matrix.
