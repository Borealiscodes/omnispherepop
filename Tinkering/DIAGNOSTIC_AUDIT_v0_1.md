# Empirical Acoustic Audit (`v0.1`): Diagnosing Waveguide Thinness, Stick-Slip Instability, and Glottal-Formant Harshness in `Chamber-Waveguide-Sanctuary`

**Author:** Borealis Serenity Hedling (`Borealiscodes` / `NDH-RESEARCH-PILOT`, County Dublin, Ireland)  
**Date:** November 28, 2026  
**Target Prototype:** [`Borealiscodes/Chamber-Waveguide-Sanctuary`](https://github.com) (`v0.1.0`)  
**Benchmark Specimen:** Agnes Obel — *"The Curse"* (Live at Heimathafen Neukölln, Berlin, 2013)  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

---

## Epistemic & Author Context Disclaimer

* **Ear-First Empirical Honesty:** This diagnostic preprint documents real auditory failure modes observed during live playback testing of `Chamber-Waveguide-Sanctuary` (`v0.1.0`) on ARM64 mobile hardware. Rather than smoothing over harsh or simplistic output with optimistic claims, we treat auditory failure as primary scientific evidence.
* **Author Context & Constrained Creation Posture:** Authored by a neurodivergent human rights defender working on constrained mobile hardware while navigating institutional duress, transnational repression, grant denial, and academic exclusion. These prototypes are built on self-paced terms under tight hardware limits and represent iterative open-source research scaffolding, not production audio engines.
* **LLM Structural Limits (Softmax Simplex Collapse):** The initial `v0.1` DSP code was rapidly synthesized with Google's Gemini as an architectural baseline. Autoregressive models frequently substitute simplified textbook formulas (such as single-delay-line Karplus-Strong loops and synthetic sine-formant pulses) for complex multi-modal acoustic physics, creating a wide gap between mathematical plausibility on paper and organic beauty in the human ear.

---

## Abstract

Live auditory testing of the `v0.1` `Chamber-Waveguide-Sanctuary` prototype against Agnes Obel’s intimate Berlin chamber recording of *"The Curse"* revealed severe perceptual and acoustic failures: the felt piano, cello, and viola sounded thin, static, and toy-like, while the `TD-PSOLA` vocal synthesis produced a harsh, metallic, screaming timbre incompatible with a trauma-informed sensory sanctuary (`CHARTER_v1_0.md`). Using a Five-Boundary NDH diagnostic audit, we trace these failures to four specific mathematical oversimplifications in `src/q16-dsp.js`, `src/chamber-trio.js`, and `src/psola-vocal.js`: (1) synthetic glottal-pulse aliasing and missing subglottal/nasal damping in the vocal carrier, (2) pitch-period grain-boundary phase discontinuity in integer TD-PSOLA, (3) missing multi-mode wooden body impulse responses and allpass string dispersion in the bowed waveguides, and (4) static four-tap comb-filter reverb lacking dense late diffusion. We conclude with an explicit mathematical remediation blueprint for `v0.2`.

---

## 1. Summary of Observed Auditory Failure Modes

During live browser playback on port `8090`, two primary perceptual failures emerged immediately:

1. **Vocal Synthesis Failure ("Horrific Melody of Screaming"):** Instead of a breathy, close-mic chamber vocal, triggering `[V]` produced a piercing, buzzy, metallic shriek across the `D4 → C4 → A3` contour.
2. **Instrumental Thinness ("Incredibly Simplistic, Lacks Depth"):** The piano (`1`), bowed cello (`2`), and viola (`3`) sounded like thin, flat, electronic buzzers sitting inside a metallic box rather than resonant wooden instruments breathing in a concert hall.

Both failures violate our core **Sensory Sanctuary Invariant** (`CHARTER_v1_0.md` & `Zen-Parable-Embodied-Voice-Edition`): an acoustic environment intended to regulate the nervous system must never emit piercing upper-harmonic buzz or harsh digital transients.

---

## 2. Five-Boundary Root-Cause Diagnosis

### Boundary 1: Vocal Carrier & Glottal Source Physics (`src/psola-vocal.js`)
* **What `v0.1` Did:** Instead of loading a real human phoneme recording from `Piper VITS`, `synthesizeDryFormantCarrier()` generated a synthetic glottal pulse (`Math.exp(-glottalPhase * 6.0) * Math.sin(...)`) multiplied by two undamped sine waves ($F_1 = 440\text{ Hz}$, $F_2 = 880\text{ Hz}$) with zero vocal-tract bandwidth damping and zero aspirated breath noise.
* **Why It Sounded Like Screaming:**
  1. **Sawtooth-Like Harmonic Spike:** A sharp exponential decay reset every glottal period ($155\text{ Hz}$) creates a discontinuity equivalent to a harsh sawtooth wave rich in upper harmonics up to the Nyquist limit ($11.025\text{ kHz}$).
  2. **Octave Resonance Lock ($F_2 = 2 F_1$):** Setting $F_1 = 440\text{ Hz}$ and $F_2 = 880\text{ Hz}$ placed two narrow, undamped resonances an exact octave apart with infinite $Q$-factor (zero bandwidth roll-off), creating a piercing, siren-like "screaming" formant peak.
  3. **Zero Breath Aspiration:** Human close-mic singing (especially Agnes Obel’s intimate delivery) derives warmth from soft glottal closure (Liljencrants–Fant / Rosenberg pulse with gentle return phase) blended with pink-filtered breath turbulence, not pure sine-wave spikes.

### Boundary 2: TD-PSOLA Pitch-Mark Phase & Bandwidth Mismatch
* **What `v0.1` Did:** `renderPsolaChamberVocal()` sliced the carrier at rigid integer multiples of `srcPeriod` (`((rawSrcIdx / srcPeriod) | 0) * srcPeriod`) and overlapped Hann windows at `tgtPeriod` (`293.66 Hz` $\approx 75\text{ samples}$ at `22.05 kHz`) while keeping `winRadius = srcPeriod` (`142 samples`).
* **Why It Failed:**
  1. **Window-to-Period Over-Overlap ($2\times$ Width):** When pitching upward from $155\text{ Hz}$ (`142 samples`) to $293.66\text{ Hz}$ (`75 samples`), overlapping `284-sample` Hann windows every `75 samples` sums nearly four overlapping grains simultaneously—causing severe comb-filtering, amplitude modulation, and phase cancellation between adjacent glottal cycles.
  2. **Low Sample Rate Aliasing (`22,050 Hz`):** At `22.05 kHz`, integer rounding of `tgtPeriod = (22050 / instantF0) | 0` introduces coarse pitch-period quantization jitter ($\pm 1\text{ sample} \approx \pm 23\text{ cents}$ at `D4`), making the vocal sound out-of-tune and warbling.

### Boundary 3: Waveguide String & Bow Physics (`src/chamber-trio.js`)
* **What `v0.1` Did:** `BowedStringVoice` used a single linear-interpolated delay line with a linear clamping multiplier (`Q16.mul(clamped, 0.38)`) and a single one-pole low-pass filter (`bodyLP`) to represent an entire wooden cello or viola.
* **Why It Sounded Thin and Simplistic:**
  1. **Missing Wooden Body Impulse Response (Helmholtz + Top-Plate Modes):** A real cello or viola radiates almost zero sound directly from the string; its warmth comes from the wooden soundbox acting as a complex multi-resonant cavity (Helmholtz air resonance around $95\text{--}110\text{ Hz}$ for cello / $220\text{ Hz}$ for viola, plus top/back plate modes between $180\text{--}550\text{ Hz}$ and bridge hill filtering). A single one-pole filter strips away all wood-body richness, leaving a bare, buzzy oscillator.
  2. **Linear Bow Friction vs. True Hysteretic Stick-Slip:** Replacing a nonlinear bowed-string friction curve (McIntyre, Schumacher, & Woodhouse, 1983) with a linear gain clamp prevents natural Helmholtz corner motion on the string, producing a static buzz instead of a singing bowed tone.
  3. **Missing Piano Soundboard & Inharmonicity (`FeltPianoVoice`):** A real upright piano produces depth from three coupled strings per note, stiff-string dispersion (allpass phase shift), hammer-velocity spectral brightness, and a large wooden soundboard resonator—none of which exist in a 2-line Karplus-Strong loop.

### Boundary 4: Reverb Topology (`src/q16-dsp.js`)
* **What `v0.1` Did:** `ChamberHallBus` summed only four parallel delay taps (`18ms, 29ms, 43ms, 67ms`) with a single shared feedback filter.
* **Why It Sounded Metallic:** Four discrete taps without series allpass diffusers produce audible flutter echoes and hollow metallic comb-filtering rather than the smooth, enveloping wooden warmth of Heimathafen Neukölln.

---

## 3. Remediation Blueprint for `v0.2` (Concrete Mathematical Fixes)

To move from `v0.1` harshness to a genuinely warm, playable chamber sanctuary without adding external dependencies:

| Subsystem | `v0.1` Failure Cause | `v0.2` Mathematical & DSP Upgrade |
| :--- | :--- | :--- |
| **Sample Rate & Precision** | `22,050 Hz` with `ScriptProcessorNode` | Upgrade to **`44,100 Hz`** native browser sample rate (`ctx.sampleRate`) to halve integer period quantization error and eliminate upper-band foldover. |
| **Vocal Source (`Piper` + Rosenberg Glottis)** | Sawtooth pulse + undamped octave sines ($440/880\text{ Hz}$) | 1. Prioritize **real `Piper VITS` `.wav` input** (`scripts/piper-to-psola.mjs`) over synthetic carriers.<br>2. For standalone browser fallback, replace the pulse with a smooth **Rosenberg glottal wave** + parallel **3-formant biquad resonator bank** ($F_1=380\text{ Hz}, F_2=760\text{ Hz}, F_3=2{,}450\text{ Hz}$ with realistic $60\text{--}120\text{ Hz}$ bandwidths) + pink-filtered breath noise. |
| **TD-PSOLA Windowing** | Fixed `winRadius = srcPeriod` causing $4\times$ comb overlap | Scale analysis window radius dynamically to $\min(T_{\text{src}}, T_{\text{tgt}})$ with energy-normalized overlap-add so upward pitch shifts preserve clean vocal clarity. |
| **Cello, Viola & Felt Piano** | Single one-pole filter; static linear bow gain | 1. Add a **4-band parallel biquad wooden-body resonator** modeling Helmholtz air mode + top/back plate formants.<br>2. Implement true **hyperbolic/piecewise stick-slip bow friction** + slow vibrato LFO ($4.5\text{ Hz}$) + subtle bow-noise aspiration.<br>3. Add **allpass string dispersion** and velocity-coupled felt hammer filtering on the piano. |
| **Hall Acoustics** | 4 parallel comb taps (metallic flutter) | Implement a Dattorro / Schroeder series-allpass + 8-tap Feedback Delay Network (FDN) with Hadamard mixing matrix and high-frequency air absorption damping. |

---

## 4. Conclusion

Auditory honesty is the ultimate test of any mathematical model. The v0.1 prototype proved that a zero-dependency Q16.16 pipeline can run deterministically on constrained ARM64 hardware, but it also proved that naive textbook waveguides and synthetic sine-pulse vocoders fail catastrophically as expressive musical instruments. By documenting these failure modes openly and upgrading to multi-mode biquad wood-body resonators, Rosenberg/Piper formant filtering, and Hadamard FDN hall diffusion in v0.2, we honor both mathematical rigor and the sensory safety of the listener.

---

## References (APA 7th Edition)

Dattorro, J. (1997). Effect design, part 1: Reverberator and other filters. Journal of the Audio Engineering Society, 45(9), 660–684.
Hedling, B. S. (2026a). Intimate chamber acoustics as embodied manifold: Why Agnes Obel’s Berlin session is the ideal specimen for deterministic vocal-instrumental synthesis. Chamber-Waveguide-Sanctuary Preprint.
Hedling, B. S. (2026b). Serenity–spectral–pedagogy: Charter v1.0 (CHARTER_v1_0.md). Serenity Spectral Playground Repository. github.com
Karplus, K., & Strong, A. (1983). Digital synthesis of plucked-string and drum timbres. Computer Music Journal, 7(2), 43–55. doi.org
McIntyre, M. E., Schumacher, R. T., & Woodhouse, J. (1983). On the oscillations of musical instruments. The Journal of the Acoustical Society of America, 74(5), 1325–1345. doi.org
Moulines, E., & Charpentier, F. (1990). Pitch-synchronous waveform processing techniques for text-to-speech synthesis using diphones. Speech Communication, 9(5–6), 453–467. doi.org
Rosenberg, A. E. (1971). Effect of glottal pulse shape on the quality of natural vowels. The Journal of the Acoustical Society of America, 49(2B), 583–590. doi.org
Smith, J. O. (1992). Physical modeling using digital waveguides. Computer Music Journal, 16(4), 74–91. doi.org

