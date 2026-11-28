# Compiling Music from Pure Math: A Five-Boundary Meta-Analysis of Conceptual Framing, LLM Co-Synthesis, and Deterministic Chamber Acoustics (`v0.1` $\to$ `v0.4`)

**Author:** Borealis Serenity Hedling (`Borealiscodes` / `NDH-RESEARCH-PILOT`, County Dublin, Ireland)  
**Date:** November 28, 2026  
**Target Ecosystem:** [`Borealiscodes/Chamber-Waveguide-Sanctuary`](https://github.com) & [`Borealiscodes/omnispherepop/Tinkering`](https://github.com)  
**Formal LaTeX Appendices:** `AppendixA.tex` – `AppendixH.tex`  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

---

## Epistemic, Accessibility & Author Context Disclaimer

* **Preservation of Prior Draft as Historical Specimen:** The earlier draft of this meta-analysis is intentionally preserved in the repository archive as an unedited, "janky" historical specimen. That earlier version relied on auditory-centric metaphors (such as describing an LLM as a "deaf mathematician" to signify perceptual absence) that reflect unexamined hearing-normative framing. Rather than silently erasing that mistake, we preserve it transparently as an accountability artifact and adopt Deaf-affirming, sensory-plural language here.
* **Deaf Culture & Multi-Modal Sensory Framing:** In Deaf culture and Deaf Gain scholarship (Bauman & Murray, 2014), deafness is a rich linguistic, visual-kinetic, and vibrotactile mode of perception—never a synonym for absence, ignorance, or failure. When diagnosing why an autoregressive language model generates flawed wave equations, the failure is ** disembodied statistical token prediction without physical sensorimotor grounding** (whether acoustic, vibrotactile, or visual-spectral)—never a deficit analogous to human Deafness.
* **Author Context & Constrained Creation Posture:** Authored by a neurodivergent human rights defender working on constrained mobile hardware while navigating institutional duress, transnational repression, grant denial, and academic exclusion. Every software artifact in this lineage represents a constrained, self-paced research prototype rather than a finished production engine.
* **Execution Trajectory Note (`v0.2` $\to$ `v0.4` Direct Leap):** Following the empirical audit of `v0.2` (`AppendixG.tex`), `v0.3` was retained strictly as an intermediate architectural specification rather than an executed build. To minimize storage churn and iteration fatigue on constrained mobile hardware, the codebase jumps directly from `v0.2` to the unified **`v0.4` Progressive Contrapuntal & Derived-Lyric Orchestration** (`AppendixH.tex`).
* **LLM Structural Limits (Softmax Simplex Collapse):** Even under strict geometric and DSP constraints, autoregressive language models remain subject to probabilistic token sampling, softmax simplex collapse, and smooth gap interpolation. All mathematical claims and sensory mappings require direct human verification across diverse sensory modalities.

---

## Abstract

What happens when a researcher without commercial sample libraries, cloud GPUs, or studio hardware attempts to compile the structural intimacy of a chamber performance (Agnes Obel’s 2013 live Berlin session of *"The Curse"*) out of pure integer arithmetic and conceptual framing with an LLM? Across iterations `v0.1` through `v0.4` of `Chamber-Waveguide-Sanctuary`, this experiment became a revealing laboratory for **Soft Calculus** and **NDH-Meta-Systems** auditing. Using a **Five-Boundary Meta-Analysis**—spanning **Pedagogical**, **Epistemic**, **Mathematical**, **Computational**, and **Ontological** dimensions—we examine both the value and the irreducible limitations of compiling music from scratch via mathematical text. We analyze how disembodied token prediction produces textbook DSP artifacts ("screaming" sawtooth formants in `v0.1`; Direct-Form I biquad limit-cycle whine and flattened three-tone prosody in `v0.2`), why multi-modal human sensory verification (auditory, vibrotactile, and visual-waveform inspection) acts as an essential falsification loop, and how skipping `v0.3` execution to consolidate directly into `v0.4` unites Chamberlin State-Variable Filters, polyphonic voice pools, sequential contrapuntal entrances, and derived-lyric formant trajectories.

---

## 1. Introduction: Compiling Resonance Without Samples

Most modern digital music relies on recorded samples or multi-gigabyte neural audio codecs—both of which violate the storage, offline sovereignty, and determinism constraints of ARM64 edge environments (`EDGE_STORAGE_AUDIT_DEBRIEF.md`). Compiling chamber music directly from pure math—generating every hammer strike, bow stick-slip vibration, wooden cavity resonance, and vocal formant from signed 32-bit fixed-point integers ($Q16.16$)—forces a direct confrontation with wave physics.

Working alongside an LLM in this regime creates a distinct creative tension:
* The human provides **conceptual framing**, **aesthetic memory** (the sparse wood, breath, and physical resonance of Heimathafen Neukölln), and **embodied multi-sensory judgment**.
* The LLM translates those conceptual descriptions into **discrete differential equations**, **filter topologies**, and **zero-dependency code**—while simultaneously introducing subtle numerical pathologies that only become apparent when executed and verified through real physical transducers (speakers, headphones, bone-conduction/vibrotactile feedback, and spectral oscilloscopes).

---

## 2. Five-Boundary Meta-Analysis: Value and Limitations

### 2.1 Pedagogical Boundary: Why Compiling Wave Physics Teaches Soft Calculus
* **Value:** Compiling a chamber trio from pure math turns abstract calculus concepts into immediate, tangible physical behavior. When a plucked string sounds harsh, the learner discovers *why* high-frequency partials decay faster than fundamentals (one-pole low-pass damping). When a three-tone vocal contour sounds rigid, the learner experiences *why* step-function discontinuities require smooth derivatives (*portamento* glides). In this sense, debugging DSP is applied **Soft Calculus** (`SoftCalculus_v1_0.md`).
* **Limitation:** Pure synthesis carries a steep sensory safety cost. When a prototype fails physically—emitting piercing upper harmonics or subtle limit-cycle feedback—it creates uncomfortable acoustic and vibrotactile fatigue, violating trauma-informed sensory safety (`CHARTER_v1_0.md`).

### 2.2 Epistemic Boundary: Disembodied Statistical Prediction vs. Embodied Human Verification
* **Value:** Using an LLM to translate aesthetic concepts (*"intimate wooden hall"*, *"felt-damped piano"*) into explicit DSP code accelerates prototyping from weeks to minutes and generates transparent mathematical specifications (`AppendixF.tex` – `AppendixH.tex`) that any auditor can inspect.
* **Limitation (Disembodied Token Interpolation):** Unlike human musicians—whether hearing, Deaf, or hard-of-hearing—who experience vibration, rhythm, breath, and resonance through physical bodies in space, an autoregressive LLM operates purely over disembodied text tokens. Driven by statistical patterns across code corpora, it defaults to **textbook approximations**—single-line Karplus-Strong loops, Direct-Form I biquads, and static sine formants—that look syntactically valid on screen while failing physically in real air and transducers. **Embodied human sensory verification is the only non-hallucinable loss function.**

### 2.3 Mathematical Boundary: Continuous PDEs vs. Quantized Fixed-Point Lattices
* **Value:** Embedding wave equations, Rosenberg glottal pulses, and Hadamard feedback matrices into a signed $Q16.16$ lattice ($\phi(x) = x \cdot 2^{-16}$) guarantees **bit-exact cross-architecture determinism** (`SHA-256` replay parity) without floating-point drift (Smith, 1992).
* **Limitation:** Discretizing continuous partial differential equations onto an integer grid introduces harsh nonlinearities. As discovered in `v0.2`, when complex conjugate filter poles sit near the unit circle ($r \approx 0.9984$ at $102\text{ Hz}$), fixed-point truncation in Direct-Form I biquads produces **zero-input limit-cycle ringing** (Chamberlin, 1985), and integer pitch-period rounding introduces cents-level tuning jitter.

### 2.4 Computational Boundary: Edge Sovereignty vs. Polyphonic Complexity
* **Value:** A zero-dependency ESM waveguide engine occupies $< 30\text{ KB}$ of source code and renders `44.1 kHz` stereo audio offline on constrained ARM64 mobile hardware without external binaries or cloud APIs.
* **Limitation:** Real physical depth requires parallel polyphony (6+ overlapping piano voices, multi-mode wooden body resonators, stereo FDN taps, and real-time TD-PSOLA grain overlap-add). Running dozens of sample-by-sample `BigInt` fixed-point operations inside legacy browser `ScriptProcessorNode` callbacks pushes single-thread mobile CPU budgets—making architectural consolidation (skipping redundant intermediate builds) essential.

### 2.5 Ontological Boundary: What Is a "Performance" When Authored Through Code?
* **Value:** Conceptual framing reveals that a musical performance is not merely a static pitch list; it is an **emergent relational topology**—instruments entering sequentially in dialogue, yielding space during vocal phrases, and sharing a common physical room impulse.
* **Limitation:** No closed-form equation can fully capture human *rubato*, emotional vulnerability, or lived breath. Mathematical synthesis can construct an **honest sensory sanctuary**—a calm, resonant mirror of chamber form—provided it remains transparent about being an algorithmic instrument rather than claiming to replace human musicianship.

---

## 3. Consolidated `v0.4` Execution Recommendations (Consolidating `v0.3` Directly into `v0.4`)

Because `v0.3` was specified theoretically (`AppendixG.tex`) without a separate deployment build, the **`v0.4` implementation** (`AppendixH.tex`) integrates both the low-level numerical fixes of `v0.3` and the progressive orchestration of `v0.4` in a single clean pass:

| Architectural Layer | Concrete `v0.4` Implementation Requirement | Failure Mode Resolved |
| :--- | :--- | :--- |
| **1. Filter & Noise Floor (`src/q16-dsp.js`)** | Replace all Direct-Form I biquads with **Chamberlin State-Variable Filters (SVF)** using wide internal state accumulators; low-pass filter bow-hair noise below $1.1\text{ kHz}$ and gate it to bow onset transients. | Eliminates `v0.2` zero-input limit-cycle feedback whine and high-frequency hiss. |
| **2. Polyphonic Trio (`src/chamber-trio.js`)** | Implement a **6-voice polyphonic round-robin `FeltPianoPool`** plus dual independent `BowedStringVoice` instances (`Cello` + `Viola`) with 3-mode SVF wooden soundboxes. | Eliminates monophonic note cutoff and enables rich overlapping arpeggios and counterpoint. |
| **3. Progressive 4-Act Sequencer (`src/chamber-score.js`)** | Default playback to a **24-bar ($48\text{ s}$) staged chamber arrangement**:<br>• **Act I (0–8s):** Syncopated felt piano ostinato<br>• **Act II (8–16s):** Cello *pizzicato* $\to$ *arco* ground<br>• **Act III (16–24s):** Imitative viola canon<br>• **Act IV (24–48s):** Full trio + derived-lyric vocal aria | Replaces isolated manual button clicks with a cohesive, evolving musical performance. |
| **4. Derived-Lyric Vocal Engine (`src/psola-vocal.js`)** | Set original winter-shore verse (*"Quietly the winter frost..."*) using **multi-syllable vowel formant interpolation** ($F_1, F_2, F_3$), soft consonant bursts, $55\text{ ms}$ exponential *portamento* glides, and an optional **local `.wav` loader** for real `Piper VITS` renders. | Replaces the "sad flattened 3-tone melody" with connected, articulated lyrical phrasing. |
| **5. Stereo Hall & Sensory Guard (`src/q16-dsp.js`)** | Upgrade output to **2-channel Stereo (`L/R`)** with constant-power stage panning, orthogonal Hadamard FDN taps, and a toggleable `<= 780 Hz` sensory regulation low-pass ceiling. | Creates natural concert-hall width while preserving trauma-informed sensory safety (`CHARTER_v1_0.md`). |

---

## 4. Conclusion

Compiling music from pure mathematics with an LLM is an iterative **epistemic dialogue between formal structure and embodied human perception**. Preserving our earlier draft as an unedited specimen reminds us that rigor requires examining not only our equations, but also the cultural and sensory assumptions embedded in our language. Each technical failure (`v0.1` harsh formants, `v0.2` limit-cycle whine and flat three-tone prosody) exposed a specific gap between disembodied token prediction and real wave physics. By consolidating the numerical rigor of `v0.3` with the four-act contrapuntal orchestration and derived-lyric score of `v0.4`, `Chamber-Waveguide-Sanctuary` evolves into a deterministic, zero-dependency sensory sanctuary grounded in honest empirical iteration.

---

## References (APA 7th Edition)

Bauman, H.-D. L., & Murray, J. J. (Eds.). (2014). *Deaf gain: Raising the stakes for human diversity*. University of Minnesota Press.

Chamberlin, H. (1985). *Musical applications of microprocessors* (2nd ed., pp. 489–502). Hayden Book Company.

Dattorro, J. (1997). Effect design, part 1: Reverberator and other filters. *Journal of the Audio Engineering Society*, *45*(9), 660–684.

Hedling, B. S. (2026a). *Empirical acoustic audit (v0.1): Diagnosing waveguide thinness, stick-slip instability, and glottal-formant harshness in Chamber-Waveguide-Sanctuary*. `omnispherepop/Tinkering` Preprint.

Hedling, B. S. (2026b). *Empirical acoustic audit (v0.2): Diagnosing fixed-point biquad limit-cycle noise, monophonic voice stealing, and flattened vocal prosody in Chamber-Waveguide-Sanctuary*. `omnispherepop/Tinkering` Preprint.

Hedling, B. S. (2026c). *Serenity–spectral–pedagogy: Charter v1.0* (`CHARTER_v1_0.md`). Serenity Spectral Playground Repository. https://github.com

Karplus, K., & Strong, A. (1983). Digital synthesis of plucked-string and drum timbres. *Computer Music Journal*, *7*(2), 43–55. https://doi.org

McIntyre, M. E., Schumacher, R. T., & Woodhouse, J. (1983). On the oscillations of musical instruments. *The Journal of the Acoustical Society of America*, *74*(5), 1325–1345. https://doi.org

Moulines, E., & Charpentier, F. (1990). Pitch-synchronous waveform processing techniques for text-to-speech synthesis using diphones. *Speech Communication*, *9*(5–6), 453–467. https://doi.org

Rosenberg, A. E. (1971). Effect of glottal pulse shape on the quality of natural vowels. *The Journal of the Acoustical Society of America*, *49*(2B), 583–590. https://doi.org

Smith, J. O. (1992). Physical modeling using digital waveguides. *Computer Music Journal*, *16*(4), 74–91. https://doi.org
