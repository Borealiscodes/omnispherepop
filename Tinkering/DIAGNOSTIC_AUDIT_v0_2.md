# Empirical Acoustic Audit (`v0.2`): Diagnosing Fixed-Point Biquad Limit-Cycle Noise, Monophonic Voice Stealing, and Flattened Vocal Prosody in `Chamber-Waveguide-Sanctuary`

**Author:** Borealis Serenity Hedling (`Borealiscodes` / `NDH-RESEARCH-PILOT`, County Dublin, Ireland)  
**Date:** November 28, 2026  
**Target Prototype:** [`Borealiscodes/Chamber-Waveguide-Sanctuary`](https://github.com) (`v0.2.0`)  
**Benchmark Specimen:** Agnes Obel — *"The Curse"* (Live at Heimathafen Neukölln, Berlin, 2013)  
**Previous Audit:** `DIAGNOSTIC_AUDIT_v0_1.md` (`Borealiscodes/omnispherepop/Tinkering`)  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

---

## Epistemic & Author Context Disclaimer

* **Ear-First Empirical Honesty:** This second diagnostic audit documents real auditory findings from live browser testing of `Chamber-Waveguide-Sanctuary` (`v0.2.0`) on ARM64 mobile hardware. While `v0.2` eliminated the piercing high-frequency "screaming" of `v0.1`, live listening exposed three subtler, equally critical failures: a painful subtle high-frequency feedback/whine noise, a flattened three-tone vocal contour, and overly simplistic monophonic depth.
* **Author Context & Constrained Creation Posture:** Authored by a neurodivergent human rights defender working on constrained mobile hardware while navigating institutional duress, transnational repression, grant denial, and academic exclusion. These iterations are built on self-paced terms under tight edge constraints and remain open-source research prototypes rather than finished production audio engines.
* **LLM Structural Limits (Softmax Simplex Collapse):** The `v0.2` DSP filters and resonators were rapidly synthesized with Google's Gemini. Autoregressive models frequently generate textbook Direct-Form I biquad filters and single-voice loops without accounting for fixed-point pole-quantization limit cycles, polyphonic voice-stealing, or human vocal micro-prosody. All mathematical fixes below require direct human auditory verification.

---

## Abstract

Upgrading `Chamber-Waveguide-Sanctuary` from `v0.1` to `v0.2` (`44.1 kHz` sample rate, Rosenberg glottal excitation, 3-mode biquad wooden resonators, and a 4-channel Hadamard Feedback Delay Network) successfully removed the harsh sawtooth vocal shriek. However, live playback testing revealed three remaining perceptual defects: (1) a subtle, fatiguing feedback whine/hiss, (2) a flat, mournful three-note vocal melody lacking linguistic or expressive contour, and (3) a simplistic, thin instrumental texture. Through a rigorous DSP root-cause audit, we trace these issues to **fixed-point `Q16.16` Direct-Form I biquad limit cycles near the unit circle**, **unfiltered LCG bow-noise excitation ringing inside high-$Q$ body modes**, **monophonic voice overwriting** (which cuts off piano arpeggio sustain), and **static single-vowel TD-PSOLA repitching**. We conclude with a concrete mathematical specification for `v0.3` centered on **Chamberlin State-Variable Filters (SVF)**, a **6-voice polyphonic felt-piano pool**, **stereo FDN decorrelation**, and **real `Piper VITS` `.wav` ingestion with continuous pitch glides**.

---

## 1. Summary of `v0.2` Empirical Listening Results

Comparing `v0.2` against `v0.1` on port `8090` (`http://127.0.0.1:8090`):

1. **Improvement Confirmed:** Raising the sample rate to `44,100 Hz`, replacing the exponential sawtooth pulse with a smooth Rosenberg glottal wave, and scaling the TD-PSOLA window radius to $\min(T_{\text{src}}, T_{\text{tgt}})$ completely eliminated the `v0.1` "screaming" artifact.
2. **New Failure Mode A — Painful Subtle Feedback Noise:** Beneath the bowed strings and hall decay, a faint, persistent metallic feedback/ringing whine appears—fatiguing to neurodivergent sensory processing even at low volume.
3. **New Failure Mode B — "Sad Flattened 3-Tone Melody":** Without screaming harmonics, the vocal synthesis (`[V]`) reveals what it actually is: a static, expressionless single-vowel hum stepping rigidly across three flat pitches (`D4 → C4 → A3`).
4. **Persisting Failure Mode C — Simplistic Instrumental Depth:** Triggering sequential piano notes (`1` → `2` → `3`) sounds dry and sparse because each new note abruptly erases the previous note's string buffer instead of letting notes bloom together in stereo space.

---

## 2. Root-Cause Mathematical & DSP Diagnosis

### 2.1 Why `v0.2` Produces Subtle Feedback Noise (`Q16BiquadBandpass` & `BowedStringVoice`)
Three interacting numerical mechanisms generate the subtle feedback whine in `src/q16-dsp.js` and `src/chamber-trio.js`:

1. **Direct-Form I Biquad Limit Cycles Near the Unit Circle:**  
   In `Q16BiquadBandpass`, low-frequency wooden body modes (such as the cello Helmholtz mode at $f_0 = 102\text{ Hz}$ and $f_s = 44{,}100\text{ Hz}$) have normalized angular frequency:
   $$w_0 = \frac{2\pi (102)}{44{,}100} \approx 0.01453\text{ rad/sample}$$
   With $Q = 4.5$, the filter poles sit at radius $r \approx 1 - \frac{w_0}{2Q} \approx 0.9984$—extremely close to the unit circle. In Direct-Form I fixed-point arithmetic (`Q16.16`), truncating `Q16.mul(this.a1, this.y1)` every sample injects quantization error directly into a feedback loop with $99.84\%$ gain retention. Even after input excitation stops, this causes **zero-input limit cycles** and low-level metallic ringing (Chamberlin, 1985).
2. **Broadband LCG Noise Ringing in High-$Q$ Resonators:**  
   In `BowedStringVoice.tick()`, white linear-congruential noise (`noise * 0.04`) is injected continuously while `bowEnvQ16 > 64` and fed directly into three parallel bandpass resonators (`m1, m2, m3`). Because white noise contains energy up to $22.05\text{ kHz}$, the high-$Q$ biquads ring continuously with a subtle, whistling hiss.
3. **Hadamard FDN Low-Damping Tail:**  
   In `ChamberHallBus`, the feedback gain (`0.41` across normalized $4 \times 4$ Hadamard sums) combined with short prime delay lines (`30–65 ms`) sustains narrow modal peaks when fed continuous bowed energy.

### 2.2 Why the Vocal Sounds Like a "Sad Flattened 3-Tone Melody" (`src/psola-vocal.js`)
1. **Static Vowel Carrier Without Consonants or Formant Trajectory:**  
   `synthesizeDryFormantCarrier()` generates a single unchanging vowel (`F1 = 360 Hz`, `F2 = 740 Hz`, `F3 = 2,450 Hz`). Human singing—especially Agnes Obel’s intimate phrasing—relies on consonant attacks (*"And the people..."*), diphthong formant glides, and breathy chest-to-head timbre shifts.
2. **Rigid Step-Pitch Quantization (Zero *Portamento*):**  
   `VOCAL_SCORE` jumps instantaneously between three frequencies (`293.66 Hz` $\to$ `261.63 Hz` $\to$ `220.0 Hz`) with integer period truncation (`tgtPeriod = (sampleRate / instantF0) | 0`). Without smooth pitch glides (*portamento*) between syllables or expressive micro-intonation envelopes, TD-PSOLA flattens the line into a robotic 3-step tone generator.

### 2.3 Why the Instruments Still Lack Depth (`src/chamber-trio.js`)
1. **Monophonic Voice Stealing on the Felt Piano:**  
   `FeltPianoVoice` allocates only a single set of delay lines (`lineA`, `lineB`, `lineC`). Every time `piano.pluck()` is called, those buffers are overwritten from scratch—instantly cutting off the ringing resonance of previous notes. In real chamber piano playing, overlapping arpeggiated notes sustain simultaneously and beat gently against each other inside the soundboard.
2. **Pure Mono Output (Zero Stereo Field):**  
   Both `index.html` (`createScriptProcessor(1024, 0, 1)`) and `render-ci-wavs.mjs` output 1-channel mono audio. Without stereo panning across the chamber stage (piano slightly left, cello center-right, viola left-center, and decorrelated left/right hall reflections), the mix collapses into a flat point source inside the listener's head.

---

## 3. Remediation Blueprint for `v0.3`

To resolve all three failure modes while keeping the engine 100% deterministic, zero-dependency, and lightweight on ARM64 hardware:

| Failure Mode (`v0.2`) | Root Cause | `v0.3` Mathematical & Architectural Fix |
| :--- | :--- | :--- |
| **Painful Subtle Feedback Noise** | Direct-Form I biquad pole truncation near unit circle + broadband white bow noise. | 1. Replace Direct-Form I biquads with **Chamberlin State-Variable Filters (SVF)** using `Q24.8` / 32-bit internal state accumulators, which eliminate low-frequency limit cycles.<br>2. Low-pass filter bow-hair rosin noise below $1{,}200\text{ Hz}$ and gate it strictly to bow-velocity transients.<br>3. Add error-feedback truncation (first-order noise shaping) in `ChamberHallBus` and lower FDN feedback gain (`0.36`). |
| **Sad Flattened 3-Tone Vocal** | Static single-vowel carrier + rigid 3-note step pitches + no real `Piper VITS` input. | 1. Add a **local `.wav` file loader (`<input type="file" accept=".wav">`)** + Termux `piper` CLI bridge so real spoken VITS syllables (with genuine consonants and vowel transitions) drive TD-PSOLA.<br>2. Implement **exponential pitch *portamento* glides** ($45\text{--}80\text{ ms}$ transitions) and dynamic breath-swell gain curves across phrases. |
| **Simplistic Monophonic Depth** | Single-voice piano overwriting buffers + 1-channel mono output. | 1. Expand `FeltPianoVoice` into a **6-voice polyphonic round-robin pool** so arpeggio notes ring and overlap naturally.<br>2. Upgrade `ChamberHallBus` and WebAudio output to **2-channel Stereo (`L/R`)**, placing piano, cello, viola, and decorrelated Hadamard hall taps across a realistic acoustic stage. |

---

## 4. Conclusion

The v0.2 audit demonstrates why iterative, ear-led engineering is indispensable: fixing catastrophic distortion (v0.1) merely uncovers second-order numerical and musical flaws (v0.2)—specifically fixed-point biquad limit cycles, monophonic buffer overwriting, and flat pitch contours. Moving to State-Variable Filters, 6-voice polyphonic piano sustain, stereo FDN spatialization, and real Piper VITS phoneme ingestion in v0.3 will address the true physical causes of thinness and feedback noise.

---

## References (APA 7th Edition)

Chamberlin, H. (1985). Musical applications of microprocessors (2nd ed., pp. 489–502). Hayden Book Company.
Dattorro, J. (1997). Effect design, part 1: Reverberator and other filters. Journal of the Audio Engineering Society, 45(9), 660–684.
Hedling, B. S. (2026a). Empirical acoustic audit (v0.1): Diagnosing waveguide thinness, stick-slip instability, and glottal-formant harshness in Chamber-Waveguide-Sanctuary. omnispherepop/Tinkering Preprint.
Hedling, B. S. (2026b). Serenity–spectral–pedagogy: Charter v1.0 (CHARTER_v1_0.md). Serenity Spectral Playground Repository. github.com
Moulines, E., & Charpentier, F. (1990). Pitch-synchronous waveform processing techniques for text-to-speech synthesis using diphones. Speech Communication, 9(5–6), 453–467. doi.org
Rosenberg, A. E. (1971). Effect of glottal pulse shape on the quality of natural vowels. The Journal of the Acoustical Society of America, 49(2B), 583–590. doi.org
Smith, J. O. (1992). Physical modeling using digital waveguides. Computer Music Journal, 16(4), 74–91. doi.org


