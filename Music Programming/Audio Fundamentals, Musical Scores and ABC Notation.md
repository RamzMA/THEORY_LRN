# Audio Fundamentals, Musical Scores and ABC Notation

**Covers:** Lecture 1 — Introduction to Audio and Music · Lecture 2-1 — Musical Scores as Symbolic Representations · Lecture 2-2 — ABC Notation as a Text-Based Music Representation (+ WaveProperties.py, Noise.py, Symbolic Music Events v2.py, abc_music21_to_wav.py)

---

## Week 1 — Introduction to Audio and Music

### Sound and audio signals
- **Sound** = a mechanical disturbance (pressure variation) that travels through a **medium** (air, water, solid). When it reaches an auditory system it may produce an **auditory sensation**.
  - Chain: vibrating source → pressure wave through medium → ear → perception.
- **Audio signal** = an analogue or digital *representation* of sound.

| | Analogue signal | Digital signal |
|---|---|---|
| Time | Continuous | **Sampled** at discrete instants |
| Amplitude | Continuous | **Quantised** to discrete levels (bit depth) |
| Storage | Closely follows the original pressure wave | Stored and processed as numbers |

**Beyond the slides — sampling basics you need for calculations:**
- **Sample rate** $f_s$ = samples per second (Hz). CD audio = 44 100 Hz.
- **Nyquist frequency** = $f_s/2$ — the highest frequency a digital signal can represent. Anything above it **aliases** (folds back as a wrong, lower frequency).
  - Example: $f_s = 44\,100$ Hz → Nyquist = 22 050 Hz. $f_s = 22\,050$ Hz → Nyquist = 11 025 Hz.
- **Bit depth** = bits per sample. 16-bit gives $2^{16} = 65\,536$ levels (range −32 768 to 32 767).
- **Duration of N samples** = $N / f_s$.

### Properties of a sound wave

| Property | Meaning | Unit | Perceptual link |
|---|---|---|---|
| **Amplitude (A)** | Size of the wave (peak displacement/pressure) | — (or Pa) | Loudness |
| **Period (T)** | Time for one complete cycle | seconds | — |
| **Wavelength (λ)** | Physical length of one cycle | metres | — |
| **Frequency (f)** | Cycles per second | hertz (Hz) | Pitch |
| **Waveform** | Shape of the wave | — | Timbre (harmonic content) |

$$T = \frac{1}{f} \qquad \lambda = \frac{v}{f}$$

- $v$ = speed of sound (≈ 343 m/s in air at room temperature).
- **Worked example:** A4 = 440 Hz → $T = 1/440 = 0.00227$ s = 2.27 ms; $\lambda = 343/440 = 0.78$ m.

### Basic waveforms (beyond the slides — harmonic content)

| Waveform | Harmonics present | Harmonic amplitude | Sound |
|---|---|---|---|
| **Sine** | Fundamental only | — | Pure, plain |
| **Square** | Odd only (1, 3, 5, …) | $1/n$ | Hollow, clarinet-like |
| **Triangle** | Odd only | $1/n^2$ (falls fast) | Soft, close to sine |
| **Sawtooth** | All (1, 2, 3, …) | $1/n$ | Bright, buzzy, brassy/string-like |

- More/stronger upper harmonics → **brighter** timbre. This is why saw/square are used as sources for subtractive synthesis.

### Amplitude in code
- Changing amplitude = **multiplying the signal by a scaling factor k**:
  - $k = 0$ → silence; $0 < k < 1$ → quieter; $k = 1$ → no change; $k > 1$ → louder (can clip above ±1).
- Frequency is unchanged by scaling.

### Creating a time array (WaveProperties.py)
```python
sample_rate = 2000; duration = 0.04
time = np.arange(int(sample_rate * duration)) / sample_rate
```
- **Worked numbers:** $2000 \times 0.04 = 80$ samples → indices 0…79 → times 0.0 s to $79/2000 = 0.0395$ s, step $\Delta t = 1/2000 = 0.0005$ s. Shape = (80,).
- The last time is 0.0395 s, **not** 0.04 s, because `arange` stops before the end.

### generate_wave()
- **Phase:** $\phi = 2\pi f t$
- Waveform choice: `np.sin(phase)` (sine), `signal.square(phase)` (square), `signal.sawtooth(phase, width=0.5)` (symmetric **triangle**), `signal.sawtooth(phase)` (rising **sawtooth**).
- Unsupported shape → raises `ValueError`.
- Returns `amplitude * wave` (NumPy array, one value per time sample).

### Loudness
- **Loudness** = perceptual judgement of quiet → loud. Not the same as amplitude.
- Depends on:
  - **Amplitude** — bigger usually louder.
  - **Frequency** — ears are most sensitive around 2–5 kHz; very low/high tones sound quieter at the same amplitude.
  - **Duration** — longer sounds can seem louder than short ones of the same amplitude.
  - **Hearing sensitivity** — differs between people.

### Decibels (dB)
- A **logarithmic** way to express a *relative* level or a change in level.
- Why: covers huge ranges compactly; good for comparing changes; matches how we think about loudness/gain.
- 0 dB = reference level; positive = increase; negative = decrease.

$$\text{dB (amplitude)} = 20\log_{10}\!\left(\frac{A_2}{A_1}\right) \qquad \text{dB (power)} = 10\log_{10}\!\left(\frac{P_2}{P_1}\right)$$

- **Worked examples (amplitude):**
  - ×2 → $20\log_{10}2 = 20 \times 0.301 = +6.02$ dB (the slide's "≈ 6 dB = doubling").
  - ×0.5 → −6.02 dB.
  - ×10 → +20 dB; ×0.1 → −20 dB.
  - ×1 → 0 dB.
- **Reverse:** gain from dB: $k = 10^{\text{dB}/20}$. −12 dB → $10^{-0.6} = 0.251$.

### Timbre
- **Timbre** = the "colour" that lets you tell two sounds apart at the **same pitch and similar loudness** (e.g. violin vs voice at A4 = 440 Hz).
- Shaped by:
  1. **Harmonic content** — relative strengths of the harmonics.
  2. **Waveform shape** — different shapes have different harmonics.
  3. **Temporal envelope** — how the sound changes over time (**ADSR**: attack, decay, sustain, release).
- **Bright** timbre = more high-frequency content (sharper, energetic). **Mellow** timbre = fewer high harmonics (smoother, calm).

### Pitch
- **Pitch** = perceptual attribute that orders sounds from low to high.
- Mostly set by the **fundamental frequency (f0)**, but spectral content can also affect it.
  - A complex tone (440, 880, 1320, 1760 Hz…) and a pure 440 Hz sine both have pitch A4.
- Low frequency ↔ low pitch (e.g. 110 Hz); high frequency ↔ high pitch (e.g. 880 Hz).
- **Pitch is perceived logarithmically** — by frequency **ratio**, not difference.

### Octaves
- **Octave** = frequency ratio of **2:1**. Notes an octave apart share the same note name.

| Pair | Ratio | Difference | Octave? |
|---|---|---|---|
| 100 → 200 Hz | 2:1 | 100 Hz | ✅ |
| 1000 → 1100 Hz | 1.1:1 | 100 Hz | ❌ |
| 1000 → 2000 Hz | 2:1 | 1000 Hz | ✅ |

- Same 100 Hz difference, different musical intervals → **equal ratios = equal intervals; equal differences ≠ equal intervals.**
- C across octaves (A4 = 440 Hz, 12-TET): C0 16.35 · C1 32.70 · C2 65.41 · C3 130.81 · **C4 261.63 (middle C)** · C5 523.25 · C6 1046.50 · C7 2093.00 · C8 4186.01 Hz. Each is ×2 the previous.

### Note names, semitones and cents
- Chromatic scale: **A, A♯/B♭, B, C, C♯/D♭, D, D♯/E♭, E, F, F♯/G♭, G, G♯/A♭** (12 pitch classes).
- **Semitone** = interval between adjacent notes (e.g. A → B♭).
- 1 octave = **12 semitones**; 1 semitone = **100 cents**; 1 octave = **1200 cents**.

$$\text{cents} = 1200\,\log_2\!\left(\frac{f_2}{f_1}\right) \qquad \text{semitones} = 12\,\log_2\!\left(\frac{f_2}{f_1}\right)$$

- **Worked:** 440 → 880 Hz: $1200 \log_2 2 = 1200$ cents.
- **Worked:** 440 → 450 Hz: $1200 \log_2(1.02273) = 1200 \times 0.03244 = 38.9$ cents (out of tune by ~39 cents).

### Music and its elements
- **Music** (module definition) = intentionally organised sound and silence used for expression or interaction.

| Element | Meaning |
|---|---|
| **Rhythm** | Organisation of sound and silence in time |
| **Melody** | Sequence of pitches forming a recognisable tune |
| **Harmony** | Several notes sounding at the same time |
| **Timbre** | Tone colour of a sound/instrument |

### Acoustics vs psychoacoustics

| | Acoustics | Psychoacoustics |
|---|---|---|
| Question | What is happening **physically**? | How is the sound **perceived**? |
| Deals with | Source, medium, measurement (sound pressure, frequency) | Pitch, loudness, timbre, hearing, context, experience |
| Key point | Measurable quantities | Same physical sound can be perceived differently |

### Noise
- Three meanings:
  - **Everyday:** unwanted sound.
  - **Signal processing:** unwanted disturbance added to a signal.
  - **Synthesis:** a deliberately generated **random (stochastic) signal**, used for drums, wind, textures, risers, effects.
- **Musical sound** = regular/periodic → definite pitch. **Noise** = irregular/random → no definite pitch.

| Noise type | Spectrum | Power vs frequency | Sound |
|---|---|---|---|
| **White** | Flat — equal intensity per Hz | constant | Hiss (bright) |
| **Pink** | Falls gently — **equal energy per octave** | $\propto 1/f$ (−3 dB/octave) | Balanced, "natural" (rain) |
| **Brownian (red)** | Falls steeply — more low frequency | $\propto 1/f^2$ (−6 dB/octave) | Deep rumble |

- Why pink = equal energy per octave: each octave is twice as wide in Hz, but power per Hz halves, so energy per octave stays the same.

### Python audio libraries

| Library | Read/write | Formats | Extra |
|---|---|---|---|
| **wave** (standard library) | Read + write | **WAV only** (uncompressed) | Gives sample rate, channels |
| **pydub** | Read + write + **edit** | Compressed + uncompressed | Reverse, fade in/out, change volume |
| **soundfile** | Read + write | Compressed + uncompressed | Returns NumPy arrays |
| **PyAudio** | Play + **record from microphone** | — | Stream-based |
| **pygame** | Play | — | — |

---

## Week 2 — Musical Scores as Symbolic Representations

### A note as a musical event
- A **note** is a **symbolic event**: instructions for *what* to play, *when*, *how long* and *how* — it contains **no audio**. A synthesiser or sampler turns it into sound.

| Parameter | Meaning | Example |
|---|---|---|
| **Pitch** | Which note | C4, D♯4 |
| **Onset** | When it starts | 0.0 beats |
| **Duration** | How long it lasts | 1.0 beats |
| **Dynamic** | How loud (0.0–1.0) | 0.8 |
| **Instrument** | Which sound source | sine, piano |
| **Articulation** | How it's played | staccato, legato |

### Note durations (quarter note = 1 beat)

| Note | Beats | Rest equivalent |
|---|---|---|
| Whole | 4.0 | Whole rest (usually = a full measure, so depends on meter) |
| Half | 2.0 | Half rest = 2 beats |
| Quarter | 1.0 | Quarter rest = 1 beat |
| Eighth | 0.5 | Eighth rest = 0.5 beat |
| Sixteenth | 0.25 | — |

- **Dot** adds half the note's value; each extra dot adds half of the *previous addition*.
  - Dotted quarter = 1 + 0.5 = **1.5**. Double-dotted quarter = 1 + 0.5 + 0.25 = **1.75**. Dotted half = 2 + 1 = **3**.
- **Tie** joins notes of the **same pitch** into one sustained sound: quarter + quarter tied = **2 beats** (one note, not two).
- **Beams** connect eighth notes and shorter; they show grouping and do **not** change duration.

```python
def dotted_duration(beats, dots=1):
    total, addition = beats, beats / 2
    for _ in range(dots):
        total += addition; addition /= 2
    return total     # dotted_duration(1.0) = 1.5, dotted_duration(1.0, 2) = 1.75
```

### Tempo and BPM
- **Tempo** = speed of musical time. **BPM** = number of reference beats per minute.

$$\text{seconds per beat} = \frac{60}{\text{BPM}} \qquad \text{seconds} = \text{beats} \times \frac{60}{\text{BPM}}$$

| Case | Calculation | Result |
|---|---|---|
| 1 beat at 60 BPM | 60/60 | 1.0 s |
| 1 beat at 120 BPM | 60/120 | 0.5 s |
| 2 beats at 120 BPM | 2 × 0.5 | 1.0 s |
| 1 beat at 90 BPM | 60/90 | 0.667 s |
| 2 beats at 90 BPM | 2 × 0.667 | 1.333 s |
| 1 beat at 100 BPM | 60/100 | 0.6 s |

- Code should reject `bpm <= 0`.

### Onset, duration, offset

$$\text{offset} = \text{onset} + \text{duration}$$

| Pitch | Onset | Duration | Offset |
|---|---|---|---|
| C4 | 0.0 | 1.0 | 1.0 |
| D4 | 1.0 | 1.0 | 2.0 |
| E4 | 2.0 | 2.0 | 4.0 |

### Representing rests in code
1. **Move time forward** — skip ahead by the rest's duration.
2. **Array of zeros** — `np.zeros(int(seconds * sr))` (digital silence).
3. **Missing-note value** — e.g. `None` (or `"REST"`) in a melody list.

### Representing pitch
- Pitch = **letter (step)** + **accidental** + **octave number** (e.g. F♯4).
- **Accidentals:** ♯ sharp = +1 semitone; ♭ flat = −1 semitone; ♮ natural = cancels a previous sharp/flat.
- **Enharmonic equivalents** = different names, same pitch: C♯ = D♭, F♯ = G♭, A♯ = B♭.
- **Pitch class** = note name ignoring octave (C3, C4, C5 are all pitch class C).
- **Chromatic scale** = all 12 pitch classes in one octave; in **12-TET** (twelve-tone equal temperament) the octave is split into 12 equal semitones.

### Calculating note frequencies (equal temperament)

$$f = f_{\text{ref}} \times 2^{\,n/12} \qquad (f_{\text{ref}} = 440 \text{ Hz for A4})$$

- $n$ = semitone offset from A4 (positive above, negative below).
- One semitone ratio: $2^{1/12} \approx 1.05946$ → each semitone ≈ **+5.95 %** in frequency.
- Semitone position in code: `position = octave × 12 + SEMITONES_FROM_C[note]` (C=0, C♯=1 … B=11). A4 position = $4 \times 12 + 9 = 57$. Offset $n$ = position − 57.

| Note | n from A4 | Calculation | f (Hz) |
|---|---|---|---|
| A3 | −12 | $440 \times 2^{-1}$ | 220.00 |
| C4 | −9 | $440 \times 2^{-0.75} = 440 \times 0.5946$ | 261.63 |
| E4 | −5 | $440 \times 2^{-5/12} = 440 \times 0.7492$ | 329.63 |
| G4 | −2 | $440 \times 2^{-2/12} = 440 \times 0.8909$ | 392.00 |
| A4 | 0 | $440 \times 1$ | 440.00 |
| A5 | +12 | $440 \times 2$ | 880.00 |

- C4 check: position = 48 + 0 = 48 → $n = 48 - 57 = -9$. ✔
- **Inverse (beyond the slides):** $n = 12\log_2(f/440)$. MIDI note number $m = 69 + 12\log_2(f/440)$ (A4 = 69, C4 = 60).
  - Example: 330 Hz → $12\log_2(0.75) = 12 \times (-0.415) = -4.98$ ≈ −5 → E4.

### Chords and polyphony
- **Sequential melody:** each note has its own onset, one after another.
- **Chord:** two or more notes with the **same onset**, sounding together.
- **Polyphony:** notes with different onsets/durations whose time intervals **overlap**.

### Measures and time signatures
- **Measure (bar)** = recurring group of beats. **Time signature** = numerator (how many) / denominator (which note value).

$$\text{quarter-note units per measure} = \text{numerator} \times \frac{4}{\text{denominator}}$$

| Time sig. | Calculation | Quarter-note units | Feel |
|---|---|---|---|
| 4/4 | 4 × 4/4 | 4 | 4 quarter beats |
| 3/4 | 3 × 4/4 | 3 | 3 quarter beats (waltz) |
| 6/8 | 6 × 4/8 | 3 | 6 eighth subdivisions grouped into **2 big beats** |
| 2/4 | 2 × 4/4 | 2 | 2 quarter beats |

- **Simple vs compound (beyond the slides):** in **simple** meters (2/4, 3/4, 4/4) each beat splits in 2; in **compound** meters (6/8, 9/8, 12/8) each beat is a dotted note that splits in 3. So 6/8 and 3/4 both hold 3 quarter-note units, but 6/8 is felt in 2 and 3/4 in 3.

### Symbolic-events-to-audio pipeline (Symbolic Music Events v2.py)
1. **Configuration + events** — frozen `@dataclass` `SynthesisConfig` (sample rate, BPM, output file, A4 reference) and `MusicEvent` (pitch or `REST`, onset_beats, duration_beats, dynamic, articulation). Keeping settings in one validated object avoids loose global variables.
2. **Note name → frequency** — parse letter/accidental/octave with a regex; `REST` → `None` (no frequency); then $f = 440 \times 2^{n/12}$.
3. **Time, articulation, validation** — beats → seconds; apply the articulation ratio:

$$\text{performed duration} = \text{notated duration} \times \text{articulation ratio}$$

| Articulation | Ratio | Effect |
|---|---|---|
| **Staccato** | 0.50 | Short, detached — sounds for 50 % |
| **Normal** | 0.90 | Small gap between notes |
| **Legato** | 1.00 | Full length, smoothly connected |

   - Validation: pitch valid (or REST); onset ≥ 0; duration > 0; dynamic in 0.0–1.0; articulation supported.
   - **Worked:** 2 beats, staccato, 90 BPM → notated $2 \times 60/90 = 1.333$ s → performed $1.333 \times 0.5 = 0.667$ s.
4. **Synthesise one note** — `n = max(1, round(duration × sr))`; `t = arange(n)/sr`; `dynamic × sin(2π f t)`; then a short **attack/release envelope**.
   - Why the envelope: a waveform that starts or stops at a non-zero sample jumps abruptly → audible **click**.
5. **Rests, chords, mixing** — place each note at `start = round(onset_seconds × sr)`; `output[start:end] += note_audio`. Rests add nothing.
   - `+=` is the key: overlapping notes are **summed**, which creates chords/polyphony.
6. **Normalise, save, plot** — summing can exceed ±1, so normalise **only if needed**:

$$\text{audio}_{\text{out}} = \text{audio} \times \frac{\text{target peak}}{\text{peak}} \quad \text{if peak} > \text{target}$$

   - **Worked:** a 3-note chord peaks at 2.4, target 0.9 → scale = 0.9/2.4 = 0.375. Relative balance between notes is kept.
   - Save as **16-bit PCM WAV**; plot; optional playback.

> **Exam answer:** A symbolic note stores pitch, onset, duration, dynamic and articulation; the program converts pitch to Hz with $440\cdot2^{n/12}$, beats to seconds with $60/\text{BPM}$, synthesises each note, and sums overlapping notes into one timeline.

---

## Week 2 — ABC Notation as a Text-Based Music Representation

### What ABC is and why it's useful
- **ABC notation** = a **plain-text** system for writing musical scores with letters, numbers and symbols.
- Useful for programming because it is:
  - human-readable and editable without special software;
  - compact (notes, rests, rhythm);
  - easy to store, share, search and **version-control**;
  - easy to **parse** and transform algorithmically;
  - renderable as normal notation and convertible to performance events.

| Representation | Form | Best for |
|---|---|---|
| Music sheet | Graphical score | Human performers |
| **ABC** | Compact plain text | Typing, sharing, simple parsing |
| Python events | Structured data (onset, duration, pitch) | Synthesis and processing |

### Structure of an ABC file
1. **Header** — metadata and interpretation settings (one field per line, `Letter:value`).
2. **Tune body** — the musical tokens (pitches, lengths, rests, accidentals, bar lines, repeats, chords).

| Field | Meaning | Example |
|---|---|---|
| **X:** | Reference number — **must be first** | `X:1` |
| **T:** | Title — usually second | `T:Simple Melody` |
| **C:** | Composer / source | `C:Traditional` |
| **M:** | Meter (time signature) | `M:4/4`, `M:6/8` |
| **L:** | **Unit (default) note length** | `L:1/4` = quarter note |
| **Q:** | Tempo | `Q:1/4=120` = 120 quarter-note beats/min |
| **K:** | Key — **normally ends the header** | `K:C`, `K:D` |

- Parsing rule: skip blank lines and `%` comments; a line whose 2nd character is `:` (before the body starts) is a header field; after `K:` the body begins.
- Validation: raise an error if required fields (X, T, K) are missing; warn if no `L:`.

### Pitch and octaves
- `A–G` = pitch letters. **Uppercase C = C4 (middle C) octave**; **lowercase c = one octave higher (C5)**.
- **Comma `,`** after a letter = one octave **down** per comma. **Apostrophe `'`** = one octave **up** per apostrophe.

| ABC | Pitch |
|---|---|
| `C,` | C3 |
| `C` | C4 |
| `c` | C5 |
| `c'` | C6 |
| `B,` | B2 |

### Accidentals, rests, bar lines, comments
- Accidentals go **before** the note: `^` sharp, `_` flat, `=` natural. `^C` = C♯, `_D` = D♭, `=E` = E♮.
- **Accidental resolution order** (how the parser decides a note's pitch): explicit accidental on the note → accidental earlier in the **same measure** (carries to the bar line) → **key signature** (e.g. `K:D` makes every F and C sharp).
- `z` = rest; takes the same length modifiers as notes (`z2`, `z/2`).
- Bar lines: `|` bar line · `|]` end of piece · `|:` start repeat · `:|` end repeat · `|1` / `|2` first/second endings.
- **Beaming:** eighth/sixteenth notes written **with no space** between them are beamed together (`ABcd`); spaces break beams.
- `%` starts a comment.

### Note lengths
- Lengths are relative to the **`L:` unit length**, **not** to the meter `M:`.

$$\text{actual length} = L \times \text{modifier} \qquad \text{beats (quarter = 1)} = L \times \text{modifier} \times 4$$

| Modifier | Meaning |
|---|---|
| (none) | 1 × unit |
| `2` | 2 × unit |
| `3` | 3 × unit |
| `/2` or `/` | ½ × unit |
| `/4` | ¼ × unit |
| `3/2` | 1.5 × unit |

- **Worked (L:1/16):** `A` = 1/16 (sixteenth) · `A2` = 2/16 = 1/8 (eighth) · `A4` = 4/16 = 1/4 (quarter) · `A8` = 8/16 = 1/2 (half).
- **Worked (L:1/8, Q:1/4=100):** default note = 1/8 whole = 0.5 beat; `C2` = 2/8 = 1/4 whole = **1 beat**; `C8` = 1 whole = **4 beats**; seconds per beat = 60/100 = **0.6 s**, so `C2` lasts 0.6 s and `C8` lasts 2.4 s.
- Parser returns `Fraction` objects (`"3/2"` → `Fraction(3, 2)`; `"/"` → `Fraction(1, 2)`) to avoid floating-point errors.

### Order of a note's symbols
**accidental → letter → octave marks → length**
- Example: `^c'4` = C♯6 lasting 4 units; `c'4` = high C (C6) lasting 4 units.

### Chords
- Simultaneous notes go in **square brackets**: `[CEG]2` = C-major chord (C4, E4, G4) lasting 2 × unit length.
- In Python it is **one event with several pitches** sharing one onset.

### ABC → WAV program (abc_music21_to_wav.py)
- **Config:** sample rate 44 100 Hz; fallback BPM 100 (used if no `Q:`); default dynamic 0.70; master gain 0.75. All in a `frozen=True` dataclass (immutable).
- **Data classes:** `AbcHeader`, `MusicalEvent` (pitches list, onset_beats, duration_beats, dynamic, articulation), `ParsedTune`, `RenderedAudio`.
  - Why dataclasses: readable fields, automatic `__init__`, `frozen=True` stops accidental changes.
- **Pipeline:** ABC text → split header/body → parse durations & pitches → events on a beat timeline → frequencies → sine synthesis + envelope → mix (`+=`) → WAV.
- **Event loop:** `onset = 0`; for each token: compute `duration`, append event, then `onset += duration`.
  - Sequential notes get new onsets; a **chord** = one event with several pitches; a **rest** = event with pitches `("REST",)`.
- **Envelope:** attack 0.01 s, release 0.03 s — removes clicks at the start/end of each tone.
- **Worked event list** for `|: C2 D2 E2 F2 | G4 G2 z2 | [CEG]4 …` with L:1/8: C4 onset 0 dur 1 · D4 1/1 · E4 2/1 · F4 3/1 · G4 onset 4 dur 2 · G4 6/1 · REST 7/1 · chord (C4, E4, G4) onset 8 dur 2.

> **Exam answer:** ABC is a plain-text score format: header fields (X, T, M, L, Q, K) set how to read the tune, and the body's letters, octave marks and length modifiers (relative to L:) are parsed into timed pitch events for synthesis.
