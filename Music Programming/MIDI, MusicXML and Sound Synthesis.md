# MIDI, MusicXML and Sound Synthesis

**Covers:** Lecture 2-3 — MIDI: Musical Events, Messages and Files · Lecture 2-4 — MusicXML: Structured Representation and Exchange of Musical Scores · Lecture 3-1 — Sound Synthesis: Building Blocks, Subtractive, Additive and FM Synthesis (+ Mido examples, subtractive_synthesis.py, additive_synthesis.py, fm_synthesis.py)

---

## Week 3 — MIDI: Musical Events, Messages and Files

### What MIDI is
- **MIDI (Musical Instrument Digital Interface)** = a family of standards that lets instruments, controllers, computers and software **exchange digital musical messages**.
- MIDI represents **actions** (what to play, when, how) — **not recorded sound**.
- Messages can: start/stop a note, give a note number, give a velocity, select a channel or program (instrument), change controllers (volume, pan, sustain).

### MIDI vs audio

| | MIDI | Digital audio |
|---|---|---|
| Contains | **Instructions** (note on/off, velocity, controllers) | **Samples** (amplitude values) |
| Makes sound by itself? | ❌ — needs a synthesiser/sampler | ✅ — played directly |
| Depends on | Receiving instrument, patches, effects | Sample rate, bit depth |
| Size | Tiny | Large |
| Editing a note | Easy (change one message) | Hard |

- Chain: key press → MIDI messages → **synthesiser** → audio samples → audio interface → speakers.
- **Same MIDI file can sound different on different systems** — the final sound depends on the synth, its patches/samples, mixing, effects and playback device.

### Live MIDI vs Standard MIDI File (SMF)

| Live MIDI | Standard MIDI File |
|---|---|
| Messages sent **as the performance happens** | Messages + **timestamps stored** for later |
| Timing comes from **arrival time** | Timing is **encoded** (delta times) |
| Key press → note_on; key release → note_off; wheel → pitch bend; pedal → control change | Can be edited, replayed, shared |

### Devices, transports and file aspects
- **Devices:** controllers (keyboards, pads, control surfaces), sound generators (hardware synths, drum machines, samplers), computers (DAWs, virtual instruments), interactive systems (installations, games, lighting/show control).
- **Three aspects:** (1) **messages & semantics** — what action is represented; (2) **transports** — how messages are carried; (3) **files & timing** — how they're stored and scheduled.
- **Transports:** 5-pin DIN (classic hardware cable), USB, Bluetooth MIDI, network MIDI (Wi-Fi/Ethernet, e.g. RTP-MIDI), **virtual ports** (software-to-software on one computer, e.g. loopMIDI, IAC).

### Message bytes
- A **status byte** (≥ 128) says the message type **+ channel**; **data bytes** (0–127) carry values.

$$\text{status} = \text{type base} + \text{channel} \quad (\text{channels } 0\text{–}15 \text{ in code} = 1\text{–}16 \text{ for users})$$

| Message | Base status | Bytes | Example → bytes |
|---|---|---|---|
| **note_off** | 128 (0x80) | 3: status, note, velocity | note 60 → `[128, 60, 0]` |
| **note_on** | 144 (0x90) | 3: status, note, velocity | ch 0, note 60, vel 80 → `[144, 60, 80]` |
| **control_change** | 176 (0xB0) | 3: status, controller, value | CC7 (volume) = 100 → `[176, 7, 100]` |
| **program_change** | 192 (0xC0) | **2**: status, program | program 0 → `[192, 0]` |
| **pitchwheel** | 224 (0xE0) | 3: status, LSB, MSB | pitch 0 (centre) → `[224, 0, 64]` |

- **Worked:** note_on on channel 3 → status = 144 + 3 = **147**.
- Pitch wheel is 14-bit (0–16 383, centre 8192). 8192 = 64 × 128 + 0 → LSB 0, MSB 64. Mido shows it as −8192…+8191 with 0 = centre.
- Common controllers (beyond the slides): **CC1** mod wheel · **CC7** volume · **CC10** pan · **CC64** sustain pedal (≥ 64 = on).

### Note numbers and frequency
- Each pitch = integer **0–127**. **Middle C (C4) = 60**, **A4 = 69**.

$$f = 440 \times 2^{\,(m - 69)/12} \qquad m = 12 \times (\text{octave} + 1) + \text{pitch class}$$

| m | Note | f (Hz) |
|---|---|---|
| 60 | C4 | 261.63 |
| 61 | C♯4/D♭4 | 277.18 |
| 62 | D4 | 293.66 |
| 64 | E4 | 329.63 |
| 67 | G4 | 392.00 |
| 69 | A4 | 440.00 |
| 72 | C5 | 523.25 |

- **Worked:** C4 → $m = 12 \times 5 + 0 = 60$; $f = 440 \times 2^{-9/12} = 261.63$ Hz. G4 → $m = 60 + 7 = 67$; $f = 440 \times 2^{-2/12} = 392.00$ Hz.
- Code must reject note numbers outside 0–127 (`ValueError`).
- MIDI stores the **number only**: note 66 could be F♯4 or G♭4 — the **spelling is lost** (MusicXML/ABC keep it).

### Velocity
- **Velocity (0–127)** = how hard the key was struck. It is a **performance control**, not loudness itself — a synth may map it to amplitude, brightness, sample choice, etc.
- Simple linear mapping: $\text{amplitude} = v / 127$.

| Velocity | Amplitude |
|---|---|
| 0 | 0.00 |
| 64 | 0.50 |
| 80 | 0.63 |
| 127 | 1.00 |

- Reverse (dynamic → velocity): `round(dynamic × 127)`. **Worked:** 0.8 × 127 = 101.6 → **102**.

### Robust MIDI programming
- **Stuck notes:** a note keeps sounding if note_on arrives but note_off never does. Fixes:
  - track active notes in a set keyed by `(channel, note)`;
  - treat **note_on with velocity 0** as a note_off;
  - send **all-notes-off / cleanup** when closing;
  - send note_off in a `finally:` block so it's sent even if an error occurs.
- **Channels** let several parts share one connection (e.g. ch 1 piano, ch 2 bass). **Channel 10 = percussion** by convention (index 9 in code).
- **Controllers → synth parameters:** normalise $v/127$, then scale. Example: cutoff = min + norm × (max − min). With range 200–8000 Hz and CC value 64: $200 + 0.504 \times 7800 = 4131$ Hz.

### Standard MIDI Files and timing
- **SMF** = binary file. Stores **tracks, messages, relative (delta) timing, tempo/meter metadata, track names/meta-events**. Does **not** store recorded audio, instrument samples, a guaranteed timbre, or a full engraved score.
- **Delta time** = ticks since the **previous message in the same track** → compact. A player rebuilds absolute time by summing deltas.
- **ticks_per_beat (PPQ)** = timing resolution, ticks per quarter note (e.g. **480**).
- **Tempo** stored as **microseconds per beat** in a `set_tempo` meta message:

$$\text{tempo }(\mu s/\text{beat}) = \frac{60\,000\,000}{\text{BPM}} \qquad \text{ticks} = \text{beats} \times \text{ticks\_per\_beat}$$

- **Worked:** `bpm2tempo(100)` = 60 000 000 / 100 = **600 000 µs/beat**. 1 beat at 480 PPQ = 480 ticks → 1 tick = 600 000/480 = 1250 µs.
- **Worked file (480 PPQ, melody (60,1.0) (62,1.0) (64,1.0) (67,2.0)):** each note = note_on (time 0) + note_off (time = duration ticks).

| Message | Delta | Absolute ticks |
|---|---|---|
| note_on 60 | 0 | 0 |
| note_off 60 | 480 | 480 |
| note_on 62 | 0 | 480 |
| note_off 62 | 480 | 960 |
| note_on 64 | 0 | 960 |
| note_off 64 | 480 | 1440 |
| note_on 67 | 0 | 1440 |
| note_off 67 | 960 | 2400 |

### Mido essentials
- `Message("note_on", channel=0, note=60, velocity=80)`; `print(msg)`; `msg.bytes()` → raw bytes.
- File: `MidiFile(ticks_per_beat=480)`, `MidiTrack()`, `MetaMessage("set_tempo", tempo=bpm2tempo(100))`, `program_change`, then save.
- Inspect: loop tracks, `absolute_ticks += message.time`.
- Ports: `mido.get_input_names()` / `get_output_names()`; `open_input()` (iterate incoming messages) / `open_output()` (`port.send(msg)`).
- Event → MIDI: one symbolic event needs **two messages** (note_on + note_off).

> **Exam answer:** MIDI stores performance instructions (note_on/off with note number 0–127 and velocity 0–127, plus controllers and program changes) with delta-time timing — not audio — so the sound depends on the receiving synthesiser.

---

## Week 3 — MusicXML

### What and why
- **MusicXML** = an open **XML-based** format for representing, **exchanging** and **archiving** digital sheet music.
- Strongest when **the notation itself matters**: notes, rests, measures, parts, voices, lyrics, articulations, layout.
- Used to move scores between notation editors, DAWs, education and analysis tools; parsed with **standard XML tools** (parse, search, validate, transform).
- File suffixes: **`.musicxml`** = uncompressed XML · **`.mxl`** = **ZIP-compressed** package · `.xml` = older generic suffix.

### XML basics

| XML provides (syntax) | MusicXML adds (vocabulary) |
|---|---|
| Hierarchical data with **elements** and **attributes** | Predefined music tags (`<note>`, `<pitch>`, `<measure>`) |
| One **root element**; tags properly nested | Rules for valid score structure |
| Standard parsers, namespaces, validation via a **schema** | Elements for notation, performance and layout |

- "MusicXML parsing = XML parsing + music-specific meaning."

### Document structure (score-partwise)
```
score-partwise                  ← root
├── work / work-title           ← metadata
├── identification / creator    ← metadata
├── part-list / score-part id="P1"   ← declares parts
└── part id="P1"
    ├── measure number="1"
    │   ├── attributes   (divisions, key, time, clef)
    │   └── note …
    └── measure number="2" …
```
- **Metadata:** title, composer/creator, part names, encoding software.
- **Musical content:** measures, attributes, notes/rests, chords/voices, barlines, layout.
- **Partwise vs timewise (beyond the slides):** `score-partwise` = parts contain measures (most common); `score-timewise` = measures contain parts.

### Key elements

| Element | Meaning | Example |
|---|---|---|
| `<divisions>` | Duration units **per quarter note** | `2` |
| `<key><fifths>` | Key signature: + = number of sharps, − = number of flats | `0` = C major, `2` = D major, `-1` = F major |
| `<time><beats>/<beat-type>` | Time signature | `4` / `4` |
| `<clef><sign><line>` | Clef | G on line 2 = treble |
| `<pitch><step><alter><octave>` | Note pitch; alter +1 = sharp, −1 = flat | step C, alter 1, octave 4 = **C♯4** |
| `<rest/>` | Rest instead of pitch | — |
| `<duration>` | Length in **divisions** | `8` |
| `<type>` | Notated value (graphic) | `quarter`, `half` |
| `<chord/>` | This note sounds **with the previous note** (same onset) | — |
| `<voice>` | Voice number for polyphony | `1` |
| `<backup>` / `<forward>` | Move the time cursor back/forward (for multiple voices) | — |

### Divisions → beats

$$\text{beats (quarter notes)} = \frac{\text{duration}}{\text{divisions}}$$

- **Worked (divisions = 2):** duration 8 → 4 beats (whole note) · duration 2 → 1 beat (quarter) · duration 4 → 2 beats (half rest) · duration 1 → 0.5 beat (eighth).
- **Worked (divisions = 480):** duration 720 → 1.5 beats (dotted quarter).
- Then seconds = beats × 60/BPM.

### Python parsing pipeline (ElementTree)
1. `ET.parse(filename)` → get root.
2. Read **divisions** (convert duration units → beats).
3. Loop over **measures** (keep measure numbers).
4. Loop over **notes**: pitch or rest, duration, (dynamic).
5. Create events `{pitch, onset, duration, …}`.
6. **Advance onset** by duration — **except** for `<chord/>` notes (same onset) and voices/backup.

- **Limitations of the simple teaching parser:** assumes one part, one voice, no chords, no altered pitches, no ties, one unchanged divisions value, no backup/forward.
- A real parser must handle polyphony/voices, multiple parts, changing attributes, chords, **ties, tuplets, grace notes**, backup/forward and layout → use a library.

### Libraries

| Library | Good for |
|---|---|
| **music21** | Musicology/theory analysis: parsing (`converter.parse()` reads MusicXML, ABC, MIDI), conversion, transposition, chord and key analysis |
| **Partitura** | Loading/exporting MusicXML and MIDI as structured **note arrays**; score–performance alignment; MIR |

- Rule: parse by hand to **learn** the structure; use libraries for **real** projects.
- Structured score data can be **queried** (e.g. relational search of polyphonic patterns in a score database that imports/exports MusicXML).

### Format comparison

| Format | Best for | Main limitation |
|---|---|---|
| **MusicXML** | Rich score notation, exchange, archiving | Verbose; feature support varies between apps |
| **ABC** | Plain-text melodies, compact notation | Weak for complex engraved scores |
| **MIDI** | Performance messages, timing, playback | No notation details (spelling, beams, layout) |
| **Audio** | The actual sound | Very hard to recover notes/symbolic events |

> **Exam answer:** MusicXML is about the *score* (notation, spelling, layout), MIDI is about *performance instructions*, and audio is *the sound itself*; MusicXML durations are in divisions per quarter note, so beats = duration ÷ divisions.

---

## Week 4 — Sound Synthesis: Building Blocks, Subtractive, Additive and FM

### Synthesis techniques in the module
- Subtractive · Additive · FM / phase modulation · Sample-based · Wavetable · Vector synthesis & wave sequencing · Granular · Physical modelling.
- They differ in how they create and control the **spectral** (frequency) and **temporal** (time) evolution of a sound.

### Oscillators
- **Oscillator** = generates a **periodic** signal. Parameters:
  - **Frequency** — how rapidly the waveform repeats (pitch).
  - **Amplitude** — its magnitude.
  - **Waveform shape** — its harmonic structure (timbre).
- Harmonics of fundamental $f$: $f, 2f, 3f, 4f, \dots$

| Waveform | Harmonics | Amplitude of nth harmonic |
|---|---|---|
| **Sine** | 1 only | — |
| **Triangle** | Odd | ≈ $1/n^2$ (falls fast → soft) |
| **Square** | Odd | ≈ $1/n$ |
| **Pulse** | Depends on **duty cycle** | — |
| **Sawtooth** | Odd + even | ≈ $1/n$ (brightest) |
| **Noise** | Aperiodic, broadband | — |

- **Pulse duty cycle (beyond the slides):** duty $d$ = fraction of the cycle that is "high". 50 % = square (even harmonics missing). For $d = 1/k$, every $k$-th harmonic is missing: 25 % duty → harmonics 4, 8, 12 … missing. Narrower pulse = thinner, nasal sound.
- **Fourier idea:** adding more sine harmonics with the right amplitudes makes the sum approach the ideal saw/square shape.
  - Sawtooth ≈ $\sum_{n=1}^{N} \frac{1}{n}\sin(2\pi n f t)$ · Square ≈ $\sum_{n \text{ odd}} \frac{1}{n}\sin(2\pi n f t)$.

| Simple waveform | Complex waveform |
|---|---|
| Regular, repeating shape; usually one oscillator | Many frequency components (**partials**) |
| One component or predictable harmonics | Spectrum/shape/amplitude can change over time |
| Static timbre (e.g. sine) | Rich timbre (instruments, speech, most synth sounds) |

### Aliasing and Nyquist

$$f_{\text{Nyquist}} = \frac{f_s}{2} \qquad (44\,100 \text{ Hz} \rightarrow 22\,050 \text{ Hz})$$

- Components **at or above Nyquist** can't be represented; they **fold back** as **aliases** at lower, wrong frequencies.
- Aliased frequency (for $f_s/2 < f < f_s$): $f_{\text{alias}} = f_s - f$.
- **Worked:** 8 kHz fundamental → 3rd harmonic = 24 kHz > 22.05 kHz → aliases to $44.1 - 24 = 20.1$ kHz. 4th harmonic 32 kHz → $44.1 - 32 = 12.1$ kHz (an **inharmonic** component).
- Aliases are **inharmonic** and move in the **wrong direction** as pitch rises (when f goes up, $f_s - f$ goes down).
- Rule: keep every generated frequency ≤ $f_s/2$. (Fixes: band-limited oscillators, oversampling.)

### Filters
- A **filter** changes a sound's spectral content.

| Parameter | Meaning |
|---|---|
| **Cutoff frequency** | Where attenuation begins (−3 dB point) |
| **Resonance / Q** | Boost (emphasis) around the cutoff; high Q → whistling/"wah" peak |
| **Order / slope** | How fast it attenuates past cutoff: ≈ **6 dB/octave per order** (4th order = 24 dB/oct) |
| **Key tracking** | Cutoff follows the played pitch (higher notes → higher cutoff, so brightness stays consistent) |
| **Modulation amount** | How much an envelope/LFO moves the cutoff |

| Filter type | Keeps | Removes |
|---|---|---|
| **Low-pass** | Below cutoff | Highs → darker, warmer |
| **High-pass** | Above cutoff | Lows → thinner |
| **Band-pass** | A band around a centre | Both sides |
| **Band-stop / notch** | Everything except a band | A narrow band |

### ADSR envelope
- Describes how a **control value evolves over time** — not a waveform. It's **multiplied by** (amplitude) or **mapped onto** (e.g. filter cutoff) another parameter.

| Stage | Type | Meaning |
|---|---|---|
| **Attack** | time | note-on → maximum |
| **Decay** | time | maximum → sustain level |
| **Sustain** | **level** | held while the key is down |
| **Release** | time | note-off → silence |

- Implementation: `attack = linspace(0,1)`, `decay = linspace(1, S)`, `sustain = full(S)` for `max(0, gate − A − D)`, then `release = linspace(S, 0)`; concatenate.
- **Worked (44.1 kHz, gate 1.0 s, A 0.1 s, D 0.2 s, S 0.7, R 0.3 s):** attack 4410 samples · decay 8820 · sustain $1.0 - 0.1 - 0.2 = 0.7$ s = 30 870 · release 13 230. Total = 57 330 samples = **1.3 s** (gate + release). (In Python `int(0.7*44100)` gives 30 869 because of float rounding — a 1-sample difference.) Release starts from 0.7, not 1.0.

### LFO (low-frequency oscillator)
- An oscillator at low frequency (typically < 20 Hz) used as a **control signal**, not heard directly. Code is the same as a normal sine, just slow: `depth * sin(2π·rate·t)`.

| LFO target | Effect |
|---|---|
| Pitch | **Vibrato** |
| Amplitude | **Tremolo** |
| Filter cutoff | Cyclic timbre movement ("wah") |
| Pan | Stereo movement |

### From events to audio (lab pipeline)
1. Define note events (pitch, onset_beats, duration_beats, dynamic, articulation; `"rest"` events).
2. Pitch → frequency: `midi = 12*(octave+1) + note_numbers[note]`, $f = 440 \cdot 2^{(m-69)/12}$; `rest` → `None`.
3. Beats → seconds: `beats * 60 / TEMPO` (120 BPM: 2 beats = 1 s).
4. Generate one note with the chosen synthesis method.
5. Apply envelope.
6. Place/mix on the timeline: `melody[start:end] += note_audio`; total length from `max(onset + duration)`; normalise `melody /= max(abs(melody))` (guard against an all-silent buffer → divide by zero).
7. Play (`sounddevice`) and save (`scipy.io.wavfile.write`).

### Subtractive synthesis
- **Idea:** start with a **harmonically rich source** and **remove** what you don't want — like carving.
- Steps:
  1. **Oscillator(s)** — sawtooth, square, pulse, triangle, noise (often mixed).
  2. **Filter** — usually low-pass with resonance.
  3. **Amplitude envelope (ADSR)** — loudness over time.
  4. **Filter envelope** — moves the cutoff over time (separate from the amp envelope).
  5. **LFOs** — modulate pitch, amplitude, cutoff, pulse width, pan.
- Attack is triggered by note-on; decay/sustain follow automatically; release starts at note-off.
- Lab code: `sawtooth(2πft)` → `butter(4, 4000, "lowpass", output="sos")` → `sosfilt` → normalise → × amplitude. (4th-order Butterworth = 24 dB/oct, cutoff 4 kHz.)
- Typical sounds: deep basses, searing leads, sweeping pads, resonant filter sweeps.
- **Why a filter envelope matters:** a real plucked/brass sound is brightest at the attack then gets darker; opening the filter at note-on and closing it during decay copies that.

### Additive synthesis
- **Idea:** **build** a complex sound by **summing sine waves** (partials). Based on Fourier analysis: any periodic wave = sum of sines.

$$\text{output}(t) = \sum_{n=1}^{N} A_n \sin(2\pi f_n t + \phi_n)$$

- $A_n$ amplitude, $f_n$ frequency, $\phi_n$ phase of the nth component; $N$ = number of components.
- **Harmonic** additive: $f_n = n f_0$. **Inharmonic partials** = non-integer multiples (bells, metal). Real sounds contain both.
- Changing the $A_n$ changes the timbre; each partial can have its **own envelope** (e.g. high partials die faster).
- **Worked harmonics of 440 Hz:** 440, 880, 1320, 1760, 2200 Hz (n = 1…5).
- Lab code: $\sin(f) + 0.5\sin(2f) + 0.3\sin(3f) + 0.2\sin(4f)$, then normalise.
- **Drawback:** many partials × separate envelopes = **many parameters and lots of computation**.

### FM (frequency modulation) synthesis
- **Idea:** one oscillator (**modulator**) varies the **frequency** of another (**carrier**). This creates new components called **sidebands** → rich spectra from only two oscillators.

$$y(t) = A\sin\!\big(2\pi f_c t + I \sin(2\pi f_m t)\big)$$

- $A$ output amplitude · $f_c$ carrier frequency · $f_m$ modulator frequency · $I$ **modulation index**.
- Steps: generate modulator → set its strength (index) → it varies the carrier → shape carrier with an amplitude envelope → sidebands appear.
- **Sidebands** at:

$$f_c \pm n f_m, \quad n = 1, 2, 3, \dots$$

  - **Ratio $f_c : f_m$** decides **where** sidebands land. Integer ratios (1:1, 2:1, 3:2) → **harmonic**. Non-integer (1:1.4, 2.7:1) → **inharmonic** (bell, metallic, percussive).
  - **Index $I$** decides **how many** sidebands are strong. Small $I$ → near-sine; larger $I$ → more sidebands → **brighter**.
  - Negative frequencies **reflect** back to positive (with inverted phase).
- **Worked — lab code ($f_c = 440$, $f_m = 880$, $I = 5$):** sidebands 440 ± 880n → 1320, −440 (→ 440), 2200, −1320 (→ 1320), 3080 … → all **odd multiples of 440** → harmonic, square-ish (odd harmonics only).
- **Worked — 1:1 ($f_c = f_m = 440$):** 0, 880, 1320, 1760 … → all harmonics → sawtooth-like.
- **Worked — inharmonic ($f_c = 440$, $f_m = 616$, ratio 1:1.4):** 1056, −176 (→ 176), 1672, 792 … → not multiples of 440 → bell-like.
- **Beyond the slides — bandwidth (Carson's rule):** about $I + 1$ significant sideband pairs; bandwidth $B \approx 2 f_m (I + 1)$. Example $f_m = 880$, $I = 5$: $B \approx 2 \times 880 \times 6 = 10\,560$ Hz. Sideband amplitudes follow Bessel functions $J_n(I)$, which is why the spectrum changes unevenly as $I$ changes.
- **Why FM is hard to program:** small parameter changes cause big, non-intuitive spectral jumps (vs. turning one cutoff knob in subtractive).
- **Making FM evolve:** put an **envelope on the index** — high index at the attack (bright) decaying to a low index (mellow) mimics real instruments.

### Synthesis comparison

| | Subtractive | Additive | FM |
|---|---|---|---|
| Starts from | Rich waveform (saw/square/noise) | Many sine waves | 2+ sine oscillators |
| Main operation | **Remove** frequencies with a filter | **Sum** partials | **Modulate** carrier frequency |
| Brightness control | Filter cutoff | Amplitudes of high partials | Modulation index $I$ |
| Harmonic/inharmonic | Set by source | Choose each partial | Set by $f_c : f_m$ ratio |
| Strengths | Intuitive, analogue sounds | Total spectral control | Rich/metallic sounds, cheap to compute |
| Weaknesses | Limited to source's harmonics | Many parameters, heavy computation | Unintuitive, can alias |
| Typical sounds | Bass, leads, pads, sweeps | Organs, evolving tones | Electric piano, bells, brass |

> **Exam answer:** Subtractive filters a harmonically rich source; additive sums sine partials $\sum A_n\sin(2\pi f_n t+\phi_n)$; FM uses a modulator to vary a carrier's frequency, creating sidebands at $f_c \pm n f_m$ whose spacing is set by the ratio and whose number/brightness is set by the index $I$.
