# Empirical Acoustic Audit (`v0.4`): Diagnosing Hadamard FDN Gain Blowup ("Violent Reverb") and Sample-Rate-Aliased Rosenberg Formant Synthesis ("Sega Genesis / Banjo-Kazooie Effect") in `Chamber-Waveguide-Sanctuary`

**Author:** Borealis Serenity Hedling (`Borealiscodes` / `NDH-RESEARCH-PILOT`, County Dublin, Ireland)  
**Date:** November 28, 2026  
**Target Prototype:** [`Borealiscodes/Chamber-Waveguide-Sanctuary`](https://github.com) (`v0.4.0`, commit `46bb833`)  
**Benchmark Specimen:** Agnes Obel — *"The Curse"* (Live at Heimathafen Neukölln, Berlin, 2013)  
**Prior Audits:** `DIAGNOSTIC_AUDIT_v0_1.md` & `DIAGNOSTIC_AUDIT_v0_2.md` (`Borealiscodes/omnispherepop/Tinkering`)  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

---

## Epistemic, Accessibility & Author Context Disclaimer

* **Ear-First Empirical Honesty:** This third diagnostic audit records live auditory verification of `Chamber-Waveguide-Sanctuary` (`v0.4.0`) on ARM64 mobile hardware. While `v0.4` successfully eliminated the low-level biquad limit-cycle whine of `v0.2` and established the 4-act progressive contrapuntal structure, live listening uncovered two acute perceptual failures: (1) a **"violent reverb"** buildup that overwhelms the stereo hall bus as polyphonic voices enter, and (2) vocal synthesis that sounds like **"a Sega Genesis dying or early Banjo-Kazooie sound effects"** (16-bit FM/formant-babble aliasing).
* **Author Context & Constrained Creation Posture:** Authored by a neurodivergent human rights defender working on constrained mobile hardware while navigating institutional duress, transnational repression, grant denial, and academic exclusion. Every artifact in this lineage represents a self-paced, constrained research prototype rather than a finished production engine.
* **LLM Structural Limits (Softmax Simplex Collapse):** The `v0.4` DSP code was rapidly synthesized with Google's Gemini. Even under explicit fixed-point and physical-modeling constraints, disembodied token prediction frequently miscalculates feedback matrix energy norms, browser `AudioContext` sample-rate mismatches, and stepped-formant vowel babble—producing code that passes unit tests while sounding chaotic in real transducers. Direct human sensory verification remains the sole non-hallucinable benchmark.

---

## Abstract

Live auditory testing of `Chamber-Waveguide-Sanctuary` (`v0.4.0`) confirmed that Chamberlin State-Variable Filters (SVF) eliminated the `v0.2` zero-input limit-cycle whine and that the 4-act progressive score (`src/chamber-score.js`) created clear sequential entrances across the felt piano, cello, and viola. However, two severe acoustic defects emerged: (1) **runaway/violent reverb energy accumulation** when multiple polyphonic voices enter simultaneously, and (2) **16-bit FM/videogame-style vocal babble** (resembling a dying Sega Genesis YM2612 chip or *Banjo-Kazooie* character speech) during Act IV (`24–48s`). Through mathematical and systems inspection of `src/q16-dsp.js`, `src/psola-vocal.js`, and `index.html`, we isolate five exact root causes: (1) **non-unitary $4 \times 4$ Hadamard scaling (`>> 1` instead of `>> 2`) combined with cumulative 6-voice polyphonic energy injection**, (2) **browser `AudioContext` hardware sample-rate mismatch (`48,000 Hz` hardware vs. `44,100 Hz` DSP constants)**, (3) **explicit Euler Chamberlin SVF instability at $F_3 = 2,450\text{ Hz}$**, (4) **abrupt vowel-to-vowel formant jumping (`VOWELS` babble)**, and (5) **stepped `ScriptProcessorNode` buffer underrun glitches on mobile CPUs**. We conclude with a targeted mathematical remediation plan for `v0.5`.

---

## 1. Summary of `v0.4` Empirical Listening Findings

During live playback on `http://127.0.0.1:8090` (`v0.4.0`):

1. **Structural Wins Confirmed:**
   * Replacing Direct-Form I biquads with Chamberlin SVFs eliminated the subtle `v0.2` zero-input limit-cycle whine.
   * The 4-act progressive arrangement (`Act I` piano → `Act II` cello → `Act III` viola → `Act IV` vocal) and 6-voice polyphonic piano pool successfully created overlapping harmonic movement.
2. **Failure Mode A — "Violent Reverb":**
   * As Act II and Act III layer bowed cello and viola onto the 6-voice piano ostinato, the stereo hall bus (`StereoChamberHallBus`) accumulates dense, booming, explosive reverberant energy that washes out note clarity and threatens sensory overload (`CHARTER_v1_0.md`).
3. **Failure Mode B — "Sega Genesis Dying / Banjo-Kazooie Vocal":**
   * When Act IV (`24s`) triggers `synthesizeLyricAriaBuffer()`, the vocal sounds unmistakably like a 16-bit FM synthesizer pitch-bending erratically or *Banjo-Kazooie* gibberish voice synthesis—metallic, bubbly, warbling, and completely un-human.

---

## 2. Root-Cause Mathematical & Systems Diagnosis

### 2.1 Why the Reverb Becomes "Violent" (`StereoChamberHallBus`)
1. **Uncompensated Polyphonic Summation Gain:**  
   In `v0.2`, only one monophonic piano note and one string voice fed the hall at a time. In `v0.4`, up to **6 piano voices + bowed cello + bowed viola + vocal** sum simultaneously into `dryL` and `dryR` without dynamic headroom scaling, increasing RMS energy entering the FDN by $+9\text{ dB}$ to $+12\text{ dB}$.
2. **Insufficient High-Frequency Absorption & Cross-Channel Coupling:**  
   In `StereoChamberHallBus.processStereo()`, the Hadamard matrix sums four delay lines (`h0 = (d0 + d1 + d2 + d3) >> 1`, which has spectral norm $\sqrt{4}/2 = 1.0$, i.e., **lossless unitary energy** before `fbGain = 0.35`). Because `injL` and `injR` are injected into *both* `lines[0..1]` and `lines[2..3]` simultaneously (`injL` fed twice, `injR` fed twice), total injected energy is doubled on every sample. Combined with light one-pole damping (`0.76–0.84`), low-mid energy ($150\text{--}450\text{ Hz}$) builds up explosively during sustained bowed chords.

### 2.2 Why the Singing Sounds Like a "Sega Genesis Dying / Banjo-Kazooie" (`src/psola-vocal.js` & `index.html`)
Five interacting bugs create the exact acoustic signature of 1990s console FM/formant gibberish:

1. **The "Banjo-Kazooie" Formant-Babble Effect (`VOWELS` Table):**  
   In Rare’s *Banjo-Kazooie* (1998), character speech was synthesized by rapidly switching short pitched vowel formants (`ah -> eh -> ee -> oh -> uh`) every $250\text{--}500\text{ ms}$ with simple noise bursts for consonants. `DERIVED_LYRIC_SCORE` unintentionally recreated this exact algorithm: 26 discrete syllable blocks switching rapidly between `VOWELS` presets (`ah`, `eh`, `ee`, `uh`, `oh`) every $350\text{--}600\text{ ms}$ with `consBP` noise bursts. Without real coarticulation, nasal antiresonances, or labial/lingual tract transitions, rapid formant switching always sounds like videogame character gibberish.
2. **Chamberlin SVF Phase/Gain Distortion at $F_3 = 2,450\text{ Hz}$:**  
   An explicit-Euler Chamberlin SVF is only accurate when $f_c \ll f_s / 6$. At $F_3 = 2,450\text{ Hz}$ (`consBP` at $3,200\text{ Hz}$), the tuning parameter $f = 2\sin(\pi f_c / f_s) \approx 0.35\text{--}0.45$ approaches the SVF stability boundary, causing severe frequency warping and metallic FM-like ringing on upper harmonics (Smith, 2010).
3. **Aggressive Portamento + Vibrato Pitch Wobble ("Sega Genesis Dying"):**  
   In `synthesizeLyricAriaBuffer()`, `curF0 += (targetF0 + vib - curF0) * 0.0012` has an effective time constant of $\tau \approx \frac{1}{0.0012 \times 44100} \approx 19\text{ ms}$, while consecutive syllables jump by major thirds and fourths (`220 Hz -> 293.66 Hz -> 261.63 Hz -> 329.63 Hz`) every half-second. Rapid pitch swoops across synthetic glottal pulses sound identical to a Sega Genesis YM2612 FM pitch-envelope sweep powering down.
4. **Hardware Sample-Rate Mismatch (`48,000 Hz` Android DAC vs. `44,100 Hz` DSP):**  
   In `index.html`, `new AudioContext({ sampleRate: 44100 })` is frequently ignored or resampled unevenly by Android mobile audio hardware running natively at `48,000 Hz`, shifting every resonant frequency upward by $+8.8\%$ ($48000 / 44100$) and introducing resampling intermodulation artifacts.
5. **Main-Thread `ScriptProcessorNode` CPU Starvation:**  
   Computing 6 `PolyFeltPianoPool` voices (each running 2 delay lines + 2 SVFs) + 2 `BowedStringVoice` instances (6 SVFs) + `StereoChamberHallBus` inside a `2048`-sample `ScriptProcessorNode` callback on a mobile browser main thread causes micro-dropouts and buffer clicks during UI DOM updates (`lyricLine.textContent`).

---

## 3. Remediation Blueprint for `v0.5` (Less-Is-More Acoustic Realism)

Instead of trying to fake English words with synthetic vowel-babble formants (which inevitably triggers the *Banjo-Kazooie* uncanny valley), `v0.5` pivots to **honest acoustic strengths**:

| Subsystem | `v0.4` Failure Cause | `v0.5` Mathematical & Architectural Fix |
| :--- | :--- | :--- |
| **1. Tamed Wooden Hall (`StereoChamberHallBus`)** | Double-injected `injL/injR` + weak damping caused "violent reverb" buildup. | 1. Halve FDN injection gain (`0.14` instead of `0.32`), use single-channel orthogonal injection (`injL` to taps 0,2; `injR` to taps 1,3), and lower feedback gain (`0.26`).<br>2. Add a **master soft-knee limiter** and pre-reverb high-pass filter ($120\text{ Hz}$) so bass cello/piano notes never boom violently. |

| **2. Honest Vocal Architecture (Real `Piper VITS` vs. Wordless *Vocalise*)** | Rapid synthetic vowel-switching (`VOWELS` babble) + $F_3$ SVF warping sounded like Sega Genesis / *Banjo-Kazooie*. | **Drop fake synthetic English syllable babble completely:**<br>• **Mode A (Built-in Default):** Replace synthetic syllables with a **wordless, breathy mezzo-soprano *vocalise* (`"oo"` / `"mm"` closed-lip hum)** using a single warm, invariant 2-formant low-pass tract ($F_1 = 310\text{ Hz}, F_2 = 690\text{ Hz}$, zero $F_3$ SVF ringing) and slow, legato $140\text{ ms}$ glides.<br>• **Mode B (Spoken/Sung Lyrics):** Use **real `Piper VITS` `.wav` files** for actual English words, where genuine human vocal-tract formants are already present. |
| **3. Native `ctx.sampleRate` & Zero-DOM Audio Loop** | Hardcoded `44100` vs. `48000` Android DAC mismatch + DOM writes inside `onaudioprocess`. | Initialize all DSP voices dynamically from **`ctx.sampleRate`** (whether `44.1 kHz` or `48 kHz`), and move all DOM text updates (`actLabel`, `lyricLine`) out of `onaudioprocess` into a decoupled `requestAnimationFrame` loop. |

---

## 4. Conclusion

The `v0.4` audit exposes a crucial boundary in computational audio: **synthesizing recognizable human lyrics from pure math without a trained neural vocoder falls straight into the *Banjo-Kazooie* formant-babble valley**, while uncalibrated polyphonic summation turns an intimate hall into violent reverberation. By taming the Hadamard FDN energy budget, matching native `ctx.sampleRate`, and replacing fake syllable babble with either a **warm wordless *vocalise* hum** or **authentic `Piper VITS` `.wav` audio**, `v0.5` aligns mathematical honesty with genuine sensory calm.

---

## References (APA 7th Edition)

Chamberlin, H. (1985). *Musical applications of microprocessors* (2nd ed., pp. 489–502). Hayden Book Company.

Dattorro, J. (1997). Effect design, part 1: Reverberator and other filters. *Journal of the Audio Engineering Society*, *45*(9), 660–684.

Hedling, B. S. (2026a). *Empirical acoustic audit (v0.1): Diagnosing waveguide thinness, stick-slip instability, and glottal-formant harshness in Chamber-Waveguide-Sanctuary*. `omnispherepop/Tinkering` Preprint.

Hedling, B. S. (2026b). *Empirical acoustic audit (v0.2): Diagnosing fixed-point biquad limit-cycle noise, monophonic voice stealing, and flattened vocal prosody in Chamber-Waveguide-Sanctuary*. `omnispherepop/Tinkering` Preprint.

Hedling, B. S. (2026c). *Serenity–spectral–pedagogy: Charter v1.0* (`CHARTER_v1_0.md`). Serenity Spectral Playground Repository. https://github.com

Rosenberg, A. E. (1971). Effect of glottal pulse shape on the quality of natural vowels. *The Journal of the Acoustical Society of America*, *49*(2B), 583–590. https://doi.org

Smith, J. O. (2010). *Physical audio signal processing: For virtual musical instruments and audio effects*. W3K Publishing. https://stanford.edu
