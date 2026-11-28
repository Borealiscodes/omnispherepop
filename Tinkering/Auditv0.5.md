# Empirical Acoustic Audit (`v0.5`): Diagnosing FDN Comb-Flutter Pulsing, Rushed 120 BPM Arpeggio Cadence, Manual Piper Ingestion Friction, and Low-Formant Pitch-Glide Aliasing ("Dying Whale Vocal") in `Chamber-Waveguide-Sanctuary`

**Author:** Borealis Serenity Hedling (`Borealiscodes` / `NDH-RESEARCH-PILOT`, County Dublin, Ireland)  
**Date:** November 28, 2026  
**Target Prototype:** [`Borealiscodes/Chamber-Waveguide-Sanctuary`](https://github.com) (`v0.5.0`, commit `f350b49`)  
**Benchmark Specimen:** Agnes Obel — *"The Curse"* (Live at Heimathafen Neukölln, Berlin, 2013)  
**Prior Audits:** `DIAGNOSTIC_AUDIT_v0_1.md`, `DIAGNOSTIC_AUDIT_v0_2.md`, & `DIAGNOSTIC_AUDIT_v0_4.md` (`Borealiscodes/omnispherepop/Tinkering`)  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

---

## Epistemic, Accessibility & Author Context Disclaimer

* **Ear-First Empirical Honesty:** This fourth diagnostic audit documents live auditory verification of `Chamber-Waveguide-Sanctuary` (`v0.5.0`) on ARM64 mobile hardware. While `v0.5` eliminated the *Banjo-Kazooie* syllable babble and runaway bass boom of `v0.4`, live playback exposed four clear perceptual failures: (1) a **painful pulsing reverb** (rhythmic flutter/pumping), (2) **rushed, anxious instrumental pacing** (`120 BPM` eighth-note ostinato) rather than a slow, calming chamber sanctuary, (3) **friction requiring manual file upload** instead of automatic `Piper VITS` `.wav` discovery, and (4) a wordless vocal hum that sounds like **"a dying whale"** (slow low-formant pitch swoops).
* **Author Context & Constrained Creation Posture:** Authored by a neurodivergent human rights defender working on constrained mobile hardware while navigating institutional duress, transnational repression, grant denial, and academic exclusion. Every artifact in this lineage represents a self-paced, constrained research prototype rather than a finished production audio engine.
* **LLM Structural Limits (Softmax Simplex Collapse):** The `v0.5` DSP and score code were rapidly synthesized with Google's Gemini. Even under explicit physical-modeling constraints, disembodied token prediction frequently substitutes un-diffused parallel delay lines for smooth reverberation, chooses upbeat 120 BPM metronomic grids instead of slow *adagio* chamber breathing, and models slow pitch slides in low registers (`310 Hz` / `690 Hz`) without realizing they mimic cetacean vocalizations. Human sensory verification remains the sole non-hallucinable benchmark.

---

## Abstract

Live auditory testing of `Chamber-Waveguide-Sanctuary` (`v0.5.0`) confirmed that removing synthetic English syllable babble eliminated 16-bit videogame gibberish, and adding a `120 Hz` pre-reverb mud cut prevented sub-bass overload. However, four distinct defects remain: (1) **rhythmic pulsing/flutter in `StereoChamberHallBus`**, (2) **agitated `120 BPM` eighth-note pacing** that contradicts trauma-informed nervous-system regulation (`CHARTER_v1_0.md`), (3) **manual `<input type="file">` friction** preventing automatic loading of local `Piper VITS` `.wav` renders, and (4) **low-formant cetacean-like pitch swoops ("dying whale")** during Act IV (`24–48s`). Through mathematical and systems inspection of `src/q16-dsp.js`, `src/chamber-score.js`, `src/psola-vocal.js`, and `index.html`, we isolate the exact causes and lay out a concrete remediation blueprint for `v0.6`—replacing the FDN with a **series allpass diffuser + native `ConvolverNode` wooden hall impulse**, slowing the score to a **meditative `58 BPM` *Largo* chamber tempo**, adding **automatic `fetch('./piper-voice.wav')` discovery**, and replacing slow pitch slides with **steady, un-swooped harmonic choir/flute tones or authentic `Piper VITS` speech**.

---

## 1. Summary of `v0.5` Empirical Listening Findings

During live playback on `http://127.0.0.1:8090` (`v0.5.0`, commit `f350b49`):

1. **Failure Mode A — "Painful Pulsing Reverb":**
   * Instead of a smooth, continuous acoustic tail, the hall bus produces a rhythmic, throbbing pulse (`~3–4 Hz` flutter/pumping) every time piano arpeggios and bowed strings sound together.
2. **Failure Mode B — "Instrumentals Are Quick, Not Calming":**
   * The `120 BPM` eighth-note piano pattern (`0.25 s` per note, 4 notes per second) feels hurried, mechanical, and activating rather than spacious, contemplative, and calming.
3. **Failure Mode C — "Piper TTS Files Don't Automatically Import":**
   * Users must manually tap `📂 Load Piper VITS .wav` and navigate Android's file picker every session rather than having the server automatically load a colocated `piper-voice.wav` (or Termux-rendered TTS file) on startup.
4. **Failure Mode D — "Vocals Sound Like a Dying Whale":**
   * Replacing syllable babble with an invariant `310 Hz / 690 Hz` `"oo"` hum gliding slowly over `5-second` phrases (`f0Start -> f0Mid -> f0End` with `140 ms` lag) produces long, mournful, low-frequency pitch swoops that sound unmistakably like whale song or a distressed marine mammal.

---

## 2. Root-Cause Mathematical & Systems Diagnosis

### 2.1 Why the Reverb Pulses Painfully (`StereoChamberHallBus` & `softLimitQ16`)
Two interacting flaws create the rhythmic pulsing in `src/q16-dsp.js`:
1. **Un-Diffused Delay Taps Synchronized to Eighth-Note Subdivision (`30–65 ms`):**  
   In `v0.5`, `StereoChamberHallBus` omitted series allpass diffusers ahead of its four parallel delay lines (`1327, 1789, 2281, 2861` samples $\approx 30\text{ ms}$ to $65\text{ ms}$). Without early allpass diffusion to smear transient impulses into dense micro-reflections, every piano pluck echoes back as discrete rhythmic slap-back pulses every $30\text{--}65\text{ ms}$ that beat against the `250 ms` eighth-note grid.
2. **Rational Limiter Cross-Modulation ("Pumping"):**  
   Applying `softLimitQ16(outL)` (`x / (1 + |x|)`) *after* summing the dry signal and wet reverb causes loud dry piano transients to compress the instantaneous gain of the underlying reverb tail—making the reverb duck and swell rhythmically ("pumping") on every note attack.

### 2.2 Why the Instrumentals Feel Rushed Instead of Calming (`src/chamber-score.js`)
* In `buildProgressiveChamberEvents()`, `barLen = 2.0` (`120 BPM`) triggers a new piano note every `0.25 seconds` (`240 notes/minute`), while the cello and viola shift chords every `2.0 seconds`.
* By contrast, Agnes Obel’s live Berlin session of *"The Curse"* breathes at a measured, unhurried pace (`~64–72 BPM` felt in slow half-time, with generous silence between phrases so each wooden resonance decays naturally before the next note enters).

### 2.3 Why `Piper TTS` Requires Manual File Picking (`index.html`)
* `index.html` only exposed `<input type="file">`, performing zero automatic `fetch("./piper-voice.wav")` check on initialization. When running a local Python server (`python3 -m http.server 8090`) in Termux, colocated `.wav` files generated by `piper` can be auto-detected and decoded silently at startup with zero user clicks.

### 2.4 Why the Wordless Vocal Sounds Like a "Dying Whale" (`src/psola-vocal.js`)
* Human singing rarely slides continuously over `5-second` arcs between distant intervals (`261.63 Hz -> 349.23 Hz -> 293.66 Hz` — a fourth up and minor third down) inside a dark, closed-lip `310 Hz / 690 Hz` resonator.
* Continuous, slow pitch glides (`140 ms` portamento across wide intervals) in the `220–350 Hz` band with heavily damped upper harmonics (`tilt = 0.88`) match the exact acoustic profile of **humpback/blue whale calls** (long, low-Q, frequency-modulated fundamental sweeps).

---

## 3. Remediation Blueprint for `v0.6` (Calm *Largo* Sanctuary + Auto-Piper + Clean Hall)

| Failure Mode (`v0.5`) | Root Cause | `v0.6` Mathematical & Systems Fix |
| :--- | :--- | :--- |
| **1. Painful Pulsing Reverb** | Un-diffused `30–65 ms` taps + post-reverb limiter pumping. | 1. Add a **2-stage Schroeder series allpass diffuser** (`5.1 ms` & `7.7 ms`, $g = 0.62$) before the FDN taps to smear transient attacks into smooth, velvet room decay.<br>2. Move `softLimitQ16` *before* the reverb send (or use a slow-release envelope follower) so dry plucks never pump the reverb tail. |
| **2. Rushed 120 BPM Pacing** | `0.25 s` eighth-note barrage (`240 notes/min`) feels anxious. | Slow the score to **`60 BPM` (*Largo*, `barLen = 4.0 s`)** with spacious `0.5 s–1.0 s` quarter/half-note arpeggios and deliberate rests between phrases (`CHARTER_v1_0.md` calm regulation). |
| **3. Manual Piper Import** | No auto-fetch for colocated `.wav` files. | Add automatic startup `fetch("./piper-voice.wav")` (plus a 1-command Termux `piper` helper script) so any locally generated Piper voice loads automatically without file-picker friction. |
| **4. "Dying Whale" Vocal Swoops** | Slow `5-second` pitch slides inside dark `310/690 Hz` hum. | **Eliminate long continuous pitch swoops:**<br>• When **real `Piper VITS` `.wav`** is present: lock pitch cleanly to discrete stepped melody notes with brief `35 ms` consonant/onset transitions (zero 5-second slides).<br>• When **offline without `Piper` `.wav`**: replace the whale-like hum with a **pure, steady harmonic glass/alto-flute overtone voice** (discrete stepped notes, zero sliding frequency sweeps). |

---

## 4. Conclusion

The `v0.5` audit completes a four-stage empirical learning arc (`v0.1` $\to$ `v0.5`): every attempt to fake human vocal anatomy from pure math—whether sawtooth formants (`v0.1`), static 3-tone hums (`v0.2`), vowel-switching babble (`v0.4`), or slow low-formant glides (`v0.5`)—fails the human ear when forced to imitate singing without real vocal-tract data. By slowing the chamber trio to a true **`60 BPM` *Largo* sanctuary**, adding **series allpass diffusion** to eliminate reverb pulsing, **auto-loading local `Piper VITS` `.wav` files**, and using **clean stepped harmonic flute/glass tones** when offline, `v0.6` respects both acoustic physics and neurodivergent sensory calm.

---

## References (APA 7th Edition)

Chamberlin, H. (1985). *Musical applications of microprocessors* (2nd ed., pp. 489–502). Hayden Book Company.

Dattorro, J. (1997). Effect design, part 1: Reverberator and other filters. *Journal of the Audio Engineering Society*, *45*(9), 660–684.

Hedling, B. S. (2026a). *Empirical acoustic audit (v0.1): Diagnosing waveguide thinness, stick-slip instability, and glottal-formant harshness in Chamber-Waveguide-Sanctuary*. `omnispherepop/Tinkering` Preprint.

Hedling, B. S. (2026b). *Empirical acoustic audit (v0.2): Diagnosing fixed-point biquad limit-cycle noise, monophonic voice stealing, and flattened vocal prosody in Chamber-Waveguide-Sanctuary*. `omnispherepop/Tinkering` Preprint.

Hedling, B. S. (2026c). *Empirical acoustic audit (v0.4): Diagnosing Hadamard FDN gain blowup ("violent reverb") and sample-rate-aliased Rosenberg formant synthesis ("Sega Genesis / Banjo-Kazooie effect") in Chamber-Waveguide-Sanctuary*. `omnispherepop/Tinkering` Preprint.

Hedling, B. S. (2026d). *Serenity–spectral–pedagogy: Charter v1.0* (`CHARTER_v1_0.md`). Serenity Spectral Playground Repository. https://github.com

Schroeder, M. R. (1962). Natural sounding artificial reverberation. *Journal of the Audio Engineering Society*, *10*(3), 219–223.

Smith, J. O. (2010). *Physical audio signal processing: For virtual musical instruments and audio effects*. W3K Publishing. https://stanford.edu
