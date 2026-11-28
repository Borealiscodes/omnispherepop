## Epistemic & AI-Synthesis Disclaimer

**Nature of This Document (Rapid Research Scaffolding):**  
This preprint was synthesized collaboratively with Google's Gemini large language model as a rapid architectural and mathematical scaffolding artifact for open-source prototypes across the `Borealiscodes` and `8b-is` ecosystems. It is intended as an exploratory design blueprint and formal specification draft—**not** a peer-reviewed empirical study or a definitive source of truth.

**Approximated Failure Modes vs. Live Playtesting:**  
Several architectural friction points and failure modes examined in this text (including aspects of the `v1.0` $\to$ `v2.0` refactor analysis) represent theoretical extrapolations, structural code audits, and design approximations rather than failure modes observed exclusively during live human playtesting with children, blind/low-vision learners, or neurodivergent participants. Empirical validation with real human learners and assistive technologies remains essential.

**Structural Limitations of LLM Synthesis (Softmax Simplex Collapse & Gap Interpolation):**  
Even when constrained by strict geometric framing, formal LaTeX notation, and explicit repository context, autoregressive language models such as Gemini remain subject to probabilistic token sampling, softmax simplex collapse, and smooth gap interpolation—meaning the model can still fabricate subtle connections, over-regularize edge cases, or fill conceptual voids with plausible-sounding formalism.

**Human Review & Governance Requirement:**  
All mathematical claims, fixed-point invariants, accessibility mappings, and code specifications in this preprint and its accompanying LaTeX appendices (`AppendixA.tex` – `AppendixE.tex`) must be independently verified, tested, and reviewed by human researchers, engineers, and community stakeholders prior to deployment or reliance.

---

# Painting with Math: Embodied Perceptual Unity, Deterministic Fixed-Point Substrates, and Soft Calculus as a Teachable Language

**Author:** Borealis Serenity Hedling (`Borealiscodes` / `NDH-RESEARCH-PILOT`, County Dublin, Ireland)  
**Date:** November 28, 2026  
**Status:** Architectural, Mathematical & Pedagogical Preprint (`v2.0` Synthesis)  
**Formal LaTeX Appendices:** [`Borealiscodes/omnispherepop/Tinkering/Appendices/AppendixA.tex` – `AppendixE.tex`](https://github.com)  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)

---

## Abstract

A persistent myth in educational technology assumes that making mathematics accessible to children, neurodivergent learners, and blind or low-vision explorers requires diluting its mathematical structure into vague poetic metaphors. Empirical engineering across the `Borealiscodes` ecosystem reveals the exact opposite: **achieving effortless, trauma-informed, embodied perceptual unity (*rasa-darśan*) demands substantially greater mathematical and computational rigor beneath the surface.** Drawing on architectural refactors across `NDH-Pocket-World-Kidz`, *Zen Parable Embodied Voice Edition*, *Cosmic Ballet Traversal*, *Yi Sun-sin: Brush & Tide Q16.16*, and the zero-unsafe `omnispherepop` (`ospop`) weight-programming engine, this preprint formalizes **Soft Calculus** as a discrete exterior calculus (DEC) realized on signed $Q16.16$ fixed-point cellular complexes. We examine the technical friction encountered when eliminating dualist screen-reader telemetry and cramped viewports (`v1.0` $\to$ `v2.0`), demonstrate how differential operators become primary artistic brushes for light, cloth, and low-pass acoustic synthesis ($\le 780\text{ Hz}$), and establish an altitude-stratified safety architecture (`A0–A1` $\leftrightarrow$ `A7` $\leftrightarrow$ `Geometrist`) backed by bitmask quarantine and 1.58-bit verifiable language model patches.

---

## 1. Introduction: The Paradox of Gentle Mathematics

Western mathematical pedagogy has historically confused intimidation with rigor, wrapping intuitive ideas about change, slope, and accumulation in gatekeeping notation and timed performance hurdles (Hedling, 2026c). Yet removing formal structure without replacing it with an honest computational substrate produces a second failure mode: **epistemic dishonesty**, in which learners are given comforting stories that collapse the moment they encounter real analysis or numerical computation.

Soft Calculus resolves this false dichotomy by inverting where complexity lives. In a traditional classroom, the interface is hostile (static symbols on white paper) while the underlying pedagogical model is simplistic (memorize symbolic rules before feeling physical behavior). In an embodied pocket world, **the human interface is calm, non-punitive, and multi-sensory, while the engine beneath it is a bit-exact, zero-float algebraic-topological simulation.**

When a learner sweeps a lantern across a weathered brick wall, draws an ink-brush curve across a tidal strait, or tugs a ribbon scarf in the wind, they are not interacting with canned animations. They are directly manipulating discrete differential operators over a signed $Q16.16$ fixed-point lattice—literally **painting with mathematics**, which is the exact craft Soft Calculus teaches.

---

## 2. Architectural Friction: Why Embodied Perceptual Unity Is Computationally Complex

Transitioning from a visual-first prototype (`v1.0`) to an embodied, blind- and low-vision-accessible sanctuary (`v2.0`) exposes four deep engineering frictions (documented formally in `AppendixE.tex`). Solving them requires replacing ad-hoc UI patches with unified mathematical invariants:

### 2.1 Viewport Compression vs. Deterministic Kernel Resolution
In `v1.0`, centering a fixed `720px` canvas inside a browser card forced low-vision learners to squint and compressed touch gestures. Simply resizing the simulation grid to arbitrary CSS window dimensions, however, destroys replay determinism across devices because boundary conditions and pixel strides shift with every monitor.

The `v2.0` architecture decouples **presentation geometry** from **simulation topology**. The outer sanctuary expands to a full-bleed viewport (`100vw` $\times$ `100dvh` with native Fullscreen API support and $\ge 48\text{ px}$ high-contrast controls), while the kernel executes strictly inside a fixed $480 \times 272$ integer lattice scaled via nearest-neighbor projection (`image-rendering: pixelated`).

### 2.2 Dualist Coordinate Telemetry vs. Perceptual-Cognitive Unity (*Rasa-Darśan*)
Early prototypes in *Zen-Parable-Audio-Sanctuary* revealed that bolting an `aria-live` coordinate announcer onto a 2D pixel grid severs perception from meaning: hearing *"lantern at x equals 243, y equals 118"* floods working memory without conveying shape (Hedling, 2026a). Drawing from **RNIB and London Roundhouse** sensory-darkness storytelling and Bharata Muni's aesthetic theory of *Rasa* (Bharata Muni, c. 200 BCE–200 CE/1951; Abhinavagupta, c. 1000 CE/1992), perceptual unity requires sight, physical gesture, soundscape, and spoken meaning to arise from a single kernel event.

Computationally, this requires a **throttled topological state-transition observer**: raw $(x, y)$ coordinate changes are suppressed from the assistive DOM stream, and spoken `aria-live="polite"` cues fire only when the underlying discrete gradient crosses a qualitative regime boundary (e.g., *flat stone* $\to$ *gentle slope* $\to$ *steep mortar ridge*), subject to a strict temporal debounce ($\Delta t_{\text{aria}} \ge 650\text{ ms}$).

### 2.3 Monophonic Pitch Sweeps vs. Nuanced Multi-Timbral Differential Sonification
Mapping slope magnitude to a single continuous sine oscillator (`v1.0`) blurs together two distinct mathematical concepts: **local rate of change** ($\nabla_h H$) and **discretization step width** ($h = \Delta x$). To make both audible without sensory overload, `v2.0` enforces a strict **Ledger 1 / Ledger 2** separation and synthesizes three orthogonal WebAudio voices beneath a second-order Butterworth low-pass ceiling ($f_c \le 780\text{ Hz}$):
1. **Continuous Breath Pad (*Shakuhachi* Drone, $196.0\text{ Hz}$):** Anchors nervous-system regulation (*Śānta* equilibrium) with zero startle transients.
2. **Slope-Quantized Pentatonic Chimes (*Gayageum* / C-Major Pentatonic):** Maps discrete gradient magnitude $\|\nabla_h H\|$ onto harmonic intervals $\{261.63, 293.66, 329.63, 392.00, 440.00, 523.25, 587.33, 659.25, 783.99\}\text{ Hz}$ (Karplus & Strong, 1983).
3. **Grid-Crossing Membrane Pulse (*Buk* Drum, $110\text{ Hz} \to 52\text{ Hz}$ over $90\text{ ms}$):** Fires whenever the cursor crosses a quantized step boundary ($x \equiv 0 \pmod h$ or $y \equiv 0 \pmod h$), rendering numerical discretization directly audible.

### 2.4 Constitutional Non-Activation & Altitude Stratification
Under the *Serenity–Spectral–Pedagogy Charter* (`CHARTER_v1_0.md`), kid-accessible play surfaces (`Altitude A0–A1`) must remain strictly **NDH-External**: they may *describe* geometric structures through play, but may never invoke operational solvers, timers, or punitive failure states (Hedling, 2026d). Mathematical formalism (`Altitude A7` and the `Geometrist` tier) is isolated behind an opt-in **Experience Parallel** commit seam (`AppendixD.tex`).

---

## 3. Painting with Math: Formalizing Soft Calculus

To prevent metaphor drift, **Soft Calculus** is formally defined as a **discrete exterior calculus (DEC)** realized on finite cellular complexes over the signed $Q16.16$ fixed-point lattice $\mathbb{L}_{16}$ (Desbrun et al., 2005; Appendix A & Appendix B).

### 3.1 The $Q16.16$ Algebraic Substrate (`AppendixA.tex`)
Let $\mathbb{Z}_{32} = [-2^{31}, 2^{31}-1] \cap \mathbb{Z}$ denote signed 32-bit two's-complement integers. Every continuous quantity is embedded into $\mathbb{L}_{16} \subset \mathbb{Q}$ via the bijective scaling isomorphism $\phi: \mathbb{Z}_{32} \to \mathbb{L}_{16}$:

$$\phi(x) = x \cdot 2^{-16} = \frac{x}{65{,}536}, \qquad \epsilon_Q = 2^{-16} \approx 1.5258789 \times 10^{-5}$$

Multiplication and division lift operands into exact 64-bit integer intermediates ($\mathbb{Z}_{64}$ / `BigInt`) before truncating back to $\mathbb{Z}_{32}$:

$$x \otimes_{16} y = \operatorname{trunc}_{32}\!\left( \left\lfloor \frac{x \cdot_{\mathbb{Z}_{64}} y}{2^{16}} \right\rfloor \right), \qquad x \oslash_{16} y = \operatorname{trunc}_{32}\!\left( \operatorname{sgn}(x \cdot y) \left\lfloor \frac{|x| \cdot_{\mathbb{Z}_{64}} 2^{16}}{|y|} \right\rfloor \right)$$

Because no IEEE-754 floating-point instructions or hardware rounding flags are used, any finite sequence of transitions $S_{t+1} = \mathcal{T}(S_t, u_t)$ executes with **bit-exact determinism** across ARM64, x86\_64, and browser engines.

### 3.2 The Soft Derivative & Step-Size Honesty (`AppendixB.tex`)
In *Soft Calculus v1.0*, the derivative asks: *"How does this slope feel right here?"* Given a scalar height-relief 0-cochain $H: V \to \{0, \dots, 255\}$ on a 2D pixel complex with spatial stride $h \in \mathbb{N}_{>0}$, the **Soft Derivative** $(\nabla_h H)(x, y)$ is the central finite-difference coboundary:

$$(\nabla_h H)(x, y) = \left( \frac{H(x+h, y) - H(x-h, y)}{2h},\; \frac{H(x, y+h) - H(x, y-h)}{2h} \right)$$

In `LanternNormalLitSurface`, unnormalized surface normals $n_x = H(x-1,y) - H(x+1,y)$ and $n_y = H(x,y-1) - H(x,y+1)$ take an integer dot product against lantern vector $\vec{L} = (dx, dy)$ to index warm amber highlights in an 8-bit Color Lookup Table (`CLUT8` Bank 1, indices $64\dots 127$):

$$I_{\text{bump}}(x, y) = \operatorname{clamp}_{}\!\left( I_{\text{atten}}(r^2) + \left\lfloor \frac{n_x \cdot dx + n_y \cdot dy}{2^{10}} \right\rfloor \right)$$

When $H$ samples a $C^3$-smooth terrain manifold $\tilde{H}$, Taylor expansion yields the explicit second-order truncation bound:

$$\left| (\nabla_h H)(x, y) - \nabla \tilde{H}(x, y) \right|{\infty} \leq \frac{h^2}{6} \max{|\alpha|=3} \left| D^\alpha \tilde{H} \right|_{\infty}$$
Exposing $h \in {1, 2, 4, 8, 16}\text{ px}$ as an interactive Grain Zoom Slider turns numerical analysis into direct visual and acoustic art: learners see coarse blocks alias a curve and hear the Buk drum pulse slow down as $h$ widens, experiencing $O(h^2)$ convergence without a single intimidating equation.

### 3.3 The Soft Integral: Temporal & Sheaf Accumulation

In Soft Calculus v1.0, the integral asks: "What happens if we gather everything gently?" Over discrete ticks $\Delta t_{Q16} = \lfloor 65{,}536 / 60 \rfloor = 1{,}092$ of DeterministicWorldClock, temporal accumulation is the exact symplectic sum:
$$\mathcal{I}{[a, b]}(v) = \sum{n=a}^{b-1} \left( v_n \otimes_{16} \Delta t_{Q16} \right)$$
Spatially, across a township or ecological graph $G = (V, E)$ with local reputation or tide stalks $s_v \in [-100, 100]$ (TownshipSpatialSheaf), local actions propagate across $k$-hop neighborhoods via the truncated cellular sheaf coboundary operator $\delta^0$ (Hansen & Ghrist, 2019):
$$s_v^{(m+1)} = \operatorname{clamp}{[-100, 100]}!\left( s_v^{(m)} + \sum{(u, v) \in E} \operatorname{trunc}{\mathbb{Z}}!\left( \phi!\left( q_u^{(m)} \otimes{16} w_{uv} \right) \right) \right)$$

### 3.4 The Soft Limit: Damped Verlet Contraction

In Soft Calculus v1.0, a limit asks: "What happens as we get closer?" Rather than invoking uncomputable infinite sequences, VerletScarf models a 14-segment ribbon pinned at $p_0^{(t)} = p_{\text{anchor}}^{(t)}$ evolving under fixed-point damping $\gamma_{Q16} = 60{,}293$ ($\phi(\gamma_{Q16}) \approx 0.92$) and $M = 3$ Gauss–Seidel distance projections $\Pi_\ell$:
$$p_i^{(t+1)} = \Pi_{\ell}^{(M)}!\left( p_i^{(t)} \oplus_{16} \left( \gamma_{Q16} \otimes_{16} \left(p_i^{(t)} \ominus_{16} p_i^{(t-1)}\right) \right) \oplus_{16} g_{Q16} \right)$$
Because $0 < \phi(\gamma_{Q16}) < 1$ and $\Pi_\ell$ is non-expansive, discrete kinetic energy decays geometrically into an $\epsilon_Q$-ball around static catenary equilibrium $p^$ ($\lim_{t \to \infty} |\phi(p^{(t)}) - \phi(p^)|_2 \le C\epsilon_Q$), letting learners feel asymptotic convergence as a ribbon settling calmly into stillness.

### 3.5 Discrete Holonomy: Path-Dependent Loop Transport

Around a closed cycle $\gamma = (e_1, \dots, e_L)$ on a manifold graph $G = (V, E)$ (such as flyby loops in Europa Kid Accessibility Manifold), the ordered product of discrete connection rotations $\mathcal{H}{e_j} \in SO(2){Q16}$ defines the loop holonomy:
$$\operatorname{Hol}(\gamma) = \prod_{j=1}^{L} \mathcal{H}_{e_j} \neq I \iff \kappa(\gamma) \neq 0$$
When a child explores a closed loop and sees their magnetometer needle return rotated, they have discovered intrinsic Gaussian curvature $\kappa(\gamma)$ directly through path memory.

---

## 4. Backend Epistemic Safety: Uniting Play with omnispherepop (AppendixC.tex)

When an offline edge language model (such as quantized Qwen2.5-0.5B) is embedded as a Socratic companion inside a pocket world, unconstrained generation poses severe pedagogical risks: spoiling undiscovered concepts, hallucinating mathematical claims, or flattering the learner. Coupling the play runtime to the zero-unsafe Rust omnispherepop (ospop) engine enforces four formal guardrails:
1. 16-Bit Clue Bitmask Quarantine (ClueQuarantineGate): Discovered empirical interactions are encoded monotonically in a 16-bit bitmask $M_{\text{clue}}^{(t+1)} = M_{\text{clue}}^{(t)} \lor b_i \in \mathcal{B}{16}$. Any proposition $(p_j, r_j)$ whose prerequisite bits are unset ($(M{\text{clue}} \land r_j) \neq r_j$) is tagged [REFUSE:UNESTABLISHED] prior to tokenization, mathematically barring the model from lecturing on concepts the learner has not yet touched.
2. Evidence-First Directional Surgery (ospop dwm / DWMIP): Sycophantic flattery directions $\hat{d}$ ($|\hat{d}|2 = 1$) are projected out of linear weight matrices $W \in \mathbb{R}^{d{\text{out}} \times d_{\text{in}}}$ in FP64 accumulation via rank-one projection:
$$W' = W - \alpha , \hat{d}!\left(\hat{d}^\top W\right)$$
verified by independent replay (replay_ok = true) and fail-closed policy gates (--strict-gate).
3. Orthogonal 1.58-Bit Skill Patches (.ospop.safetensors): Pedagogical fine-tuning deltas $\Delta W$ are quantized to ternary trits $t_i \in {-1, 0, +1}$ and packed 5 trits per byte ($B = \sum_{m=0}^4 (t_m + 1)\cdot 3^m \in {0, \dots, 242}$, $1.6\text{ bits/weight}$), allowing domain skills to stack additively without interference.
4. Cryptographic Replay Provenance (ReplayTape): Every 60 Hz session records a compact 16-bit input bitmask stream $\mathcal{U}T \in (\mathcal{B}{16})^T$ ($< 32\text{ KB/hour}$ compressed) sealed with a SHA-256 manifest digest $H_{256}(\sigma_0 ,|, \mathcal{U}_T ,|, S_T)$ for bit-exact pedagogical diagnostics.

---

## 5. Stratified Altitude Crosswalk (AppendixD.tex)

The Soft Calculus framework scales across three conceptual altitudes—from sensory play (A0–A1) to deterministic \(Q16.16\) kernels (A7) and formal mathematical analysis (Geometrist)—linking each primitive to its operational implementation:
* Comfort Anchor: Regulates the nervous system via zero punitive timers, a \(\le 780\text{ Hz}\) low-pass WebAudio floor, and debounced \(\ge 650\text{ ms}\) aria-live state cues (A0–A1 / A7), culminating in a trauma-informed attractor basin \(\mathcal{B}_{\text{safe}} \subset \mathcal{M}\) (Geometrist) [Hedling, 2026a, 2026d].
* Soft Derivative: Maps surface slope and grain through lantern relief highlights and pentatonic/drum sonification (A0–A1), evaluated via central finite-difference coboundaries \(\nabla _{h}H\) on integer grids with stride \(h \in \{1, 2, 4, 8, 16\}\text{ px}\) (A7) and continuous exterior derivatives \(d\tilde{H} \in \Omega^1(\mathcal{M})\) with \(O(h^2)\) truncation bounds (Geometrist) [Desbrun et al., 2005].
* Soft Integral: Accumulates action gently across tidal curves and cooperative township stalls (A0–A1), computed through symplectic tick sums \(\sum v_n \otimes_{16} \Delta t_{Q16}\) and \(k\)-hop cellular sheaf diffusion \(\delta ^{0}\) (A7), alongside classical Riemann–Stieltjes integrals \(\int_a^b v(t)\,dt\) (Geometrist) [Hansen & Ghrist, 2019].
* Soft Limit: Models asymptotic settling through a wind-swayed 14-segment ribbon scarf (A0–A1), governed by damped fixed-point Verlet relaxation \(\gamma_{Q16} = 60{,}293 / 65{,}536\) with \(M=3\) projections \(\Pi _{\ell }\) (A7) and Banach contraction mappings \(T: \mathcal{X} \to \mathcal{X}\) converging to equilibrium \(p^{*}\) (Geometrist).
* Discrete Holonomy: Explores path-dependent memory via Europa ice-cave flyby loops where magnetometer needles return rotated (A0–A1), formalized via ordered products of \(Q16.16\) edge rotations \(\operatorname{Hol}(\gamma) = \prod_{j=1}^L \mathcal{H}_{e_j}\) (A7) and parallel transport holonomy measuring intrinsic curvature \(\kappa(\gamma)\) (Geometrist) [Hedling, 2026b].

---

## 6. Conclusion

When mathematics is treated as a gatekeeping credential, rigor and accessibility appear to be enemies. When mathematics is treated as an embodied perceptual medium, they become inseparable: every gentle sensory affordance—a warm lantern highlight, a pentatonic harmonic interval, a softly settling ribbon, a calm acoustic floor—is sustained by exact discrete exterior calculus and bit-exact integer invariants underneath. By uniting NDH-Pocket-World-Kidz with the omnispherepop verification architecture, Soft Calculus becomes both a humane entry point for every nervous system and an honest foundation for computational mathematics.

--- 

## References (APA 7th Edition)

Abhinavagupta. (1992). *Abhinavabhāratī* [Commentary on Bharata Muni's *Nāṭyaśāstra*] (R. Gnoli, Ed. & Trans., *The aesthetic experience according to Abhinavagupta*, 3rd ed.). Chowkhamba Sanskrit Series Office. (Original work composed c. 1000 CE)

Bharata Muni. (1951). *The Nāṭyaśāstra: A treatise on ancient Indian dramaturgy and histrionics* (M. Ghosh, Trans., Vol. 1, Chaps. 6–7). Asiatic Society of Bengal. (Original work composed c. 200 BCE–200 CE)

Desbrun, M., Hirani, A. N., Leok, M., & Marsden, J. E. (2005). *Discrete exterior calculus* (arXiv:math/0508341). arXiv. https://doi.org/10.48550/arXiv.math/0508341

Hansen, J., & Ghrist, R. (2019). Toward a spectral theory of cellular sheaves. *Journal of Applied and Computational Topology*, *3*(4), 315–358. https://doi.org/10.1007/s41468-019-00038-7

Hedling, B. S. (2026a). *Beyond bolted-on screen readers: Narrative phenomenology, the RNIB Roundhouse sensory dark, and perceptual-cognitive unity (Rasa-Darśan)*. Zenodo. https://doi.org

Hedling, B. S. (2026b). *Europa kid accessibility manifold: Roadmap overview* (`Europa-Accessibility-Manifold-RawData.md`). Trauma-Informed Systems Design Repository. https://github.com

Hedling, B. S. (2026c). *Soft calculus: A gentle micro-interpretation (v1.0)* (`SoftCalculus_v1_0.md`). Zen-AI-Design-Architecture Repository. https://github.com

Hedling, B. S. (2026d). *Serenity–spectral–pedagogy: Charter v1.0* (`CHARTER_v1_0.md`). Serenity Spectral Playground Repository. https://github.com

Hedling, B. S. (2026e). *Deterministic pocket worlds: Unifying $Q16.16$ fixed-point dioramas, cellular sheaf faction memory, and clue-gated edge language models (`ndh-pocket-world`)*. Working Architectural Preprint (Synthesis of *RI-Haunted-Township* v2.0 & *ndh-mimeograph-engine*).

Karplus, K., & Strong, A. (1983). Digital synthesis of plucked-string and drum timbres. *Computer Music Journal*, *7*(2), 43–55. https://doi.org
