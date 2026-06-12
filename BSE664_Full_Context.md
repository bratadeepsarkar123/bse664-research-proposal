# BSE664 Project Proposal — Complete Context File
**Course:** BSE664 — Circuits and Systems Neuroscience  
**Institute:** IIT Kanpur  
**Student:** Bratadeep Sarkar  
**Instructor:** Prof. Debanjan Dasgupta  
**Date:** April 2026  

---

## 1. ABOUT THE STUDENT

- Background: Beginner-level neuroscience
- Interest area: Neurodegeneration, Alzheimer's disease, clinically oriented angles
- Enrolled in BSE664, which is a graduate-level circuits and systems neuroscience course
- End-semester assessment is a **novel research project proposal** (40% of grade)
- Format: PDF submission + 8+2 minute in-class presentation (max 10 slides)

---

## 2. WHAT SIR SAID IN CLASS (Exact Instructions)

### Submission Format
- Submit as `YourName_RollNumber.pdf` — **no other format accepted**

### Project Requirements
- Novel idea — "this is known, this is not known; delve into the not known and imagine a bit"
- No budget constraint
- Research thoroughly past literature
- Involve **at least one module** (no upper limit)
- Feel free to borrow concepts, tools, techniques from other subjects
- No plagiarism or direct copying

### PDF Structure (with word limits)
| Section | Word Limit |
|---|---|
| Title | 20 words |
| Abstract | 100 words |
| Research Question | 30 words |
| Literature background leading to hypothesis | 200 words |
| Work plan / Methodology | 200 words |
| Expected outcome | 50 words |
| Significance | 50 words |
| References | Numbered style |

### Critical Example Sir Gave
> The question should be like **"How to create a good seminar hall"**  
> NOT like **"Estimating sound accuracy in seminar hall"**  
> Meaning: ask a BIG, open-ended question — not a measurement task

### Marking Scheme (PDF)
- Novelty, significance, and feasibility: 20%
- Solving methodology details: 20%
- Literature survey: remaining %

### Presentation Structure (10 slides max, 8+2 min)
1. Background
2. Hypothesis
3. Research question
4. Work plan
5. Expected outcome
6. Summary

### Marking Scheme (Presentation)
- Presentation structure and logic flow: 15%
- Delivery: 10%
- Q&A: 10%

---

## 3. COURSE MODULES (What Bratadeep Has Studied)

These are the lecture modules from BSE664. All proposals must be grounded in at least one of these:

- **Module 1:** Neuron types — excitatory (pyramidal cells) vs inhibitory (interneurons, especially PV = Parvalbumin fast-spiking cells, CCK = Cholecystokinin cells). E-I (excitatory-inhibitory) balance.
- **Module 2:** Synaptic plasticity — LTP (Long-Term Potentiation), NMDA receptors as coincidence detectors, Hebbian learning, how memories are written at the synapse level.
- **Module 3:** Circuit motifs — feedforward inhibition (acts as a gate), feedback inhibition (acts as a brake), disinhibition (inhibit the inhibitor = net excitation). These are recurring patterns in brain circuits.
- **Module 4:** Network oscillations — Theta (4–10 Hz, hippocampus, active exploration), Gamma (30–100 Hz, memory encoding, E-I networks), Sharp-Wave Ripples / SWR (150–250 Hz, CA1 hippocampus, memory replay during rest/NREM sleep), Sleep Spindles (12–15 Hz, thalamus, NREM). Mutual inhibition between PV interneurons generates coherent oscillations. E-I balance sets frequency and coherence.
- **Module 5:** Hippocampus — Place cells (CA1, CA3, fire at specific locations), Grid cells (Entorhinal Cortex), Circuit path: Entorhinal Cortex → DG → CA3 → CA1 → Output. CA3 = recurrent network (pattern completion). CA1 = output stage, where SWRs are most prominent.
- **Module 6:** Reward circuit — VTA (Ventral Tegmental Area) dopamine neurons, prediction error signal (Schultz), dopamine projects to NAc, PFC, and hippocampus. VTA fires when reward is better than expected; silent when expected; suppressed when worse than expected.

---

## 4. THE IDEATION JOURNEY (How We Got to This Proposal)

### Step 1: Initial brainstorming
Early ideas explored: gamma oscillations in AD, PV interneuron dysfunction, cholinergic circuits, 40 Hz stimulation. Decided these were too close to existing work.

### Step 2: Literature deep dive
Searched for unanswered questions in hippocampal circuits. Found three key papers:
1. **Yang et al., Science 2024** — Waking SWRs near reward locations "tag" experiences for preferential sleep replay. Shows SWR content is experience-dependent. Gap: HOW does reward proximity cause the tagging?
2. **Sulaman et al., Science Advances 2025** — VTA dopamine neurons fire during NREM sleep after learning, time-locked to cortical spindles. Silencing VTA during NREM impairs memory consolidation. Gap: Does not show HOW VTA connects to CA1 SWR generator.
3. **Duarte & Colgin, Prog Neurobiol 2022** — SWRs have a "rigid stream" (stochastic) and "plastic stream" (experience-shaped). Gap: What circuit mechanism makes SWR content plastic?

### Step 3: Identifying the real question
Bratadeep asked: "If I'm saying VTA dopamine works through interneurons as a circuit selector — is that already answered or is that my novel question?"

Key distinction identified:
- **Known:** VTA DA fires during NREM, SWRs tag memories, interneurons can suppress SWRs
- **Unknown:** HOW VTA dopamine connects to CA1 interneurons to selectively suppress or permit SWRs for specific memory sequences

### Step 4: Choosing the framing
Three possible framings considered:
- **Question A (chosen):** "Is forgetting a circuit computation?" — Active suppression of low-salience SWRs by dopamine-gated inhibitory interneurons
- **Question B:** "Can dopamine during sleep rewrite past memories?" — Retroactive re-tagging
- **Question C:** "How do two competing memories resolve?" — Replay competition via interneuron inhibition

**Question A chosen** because: most accessible to general audience, clinically relevant, and the framing (forgetting as active, not passive) is genuinely counterintuitive and groundbreaking in framing.

### Step 5: Novelty check
Verified literature:
- Active forgetting during sleep EXISTS (MCH neurons → hippocampus during REM, Science 2019) — but this is REM, not NREM, and not CA1 interneurons
- Dopamine causes active forgetting EXISTS (Drosophila, two DA circuits for transient/permanent forgetting, Nature 2021) — but in flies, not mammalian hippocampus
- CCK interneurons CAN suppress SWRs (computational model, Front Comput Neurosci 2025)
- VTA DA during NREM supports consolidation (Sulaman 2025) — but not studied for forgetting or selective suppression
- July 2025 preprint: ventral striatal dopamine release follows hippocampal SWRs — closest to our idea but about consolidation facilitation, not suppression

**Confirmed gap:** No paper proposes a dopamine-gated CA1 CCK interneuron circuit that actively suppresses low-salience SWR replay during NREM sleep as a mechanism of selective forgetting.

### Step 6: Honest framing of novelty
The proposal is NOT claiming a completely new idea from zero. It is **combining three separate threads** (active forgetting, CCK interneuron SWR suppression, VTA NREM dopamine) into a single untested circuit-level hypothesis in mammals. This combination is the novelty.

---

## 5. THE CORE PROPOSAL (Final Version)

### Big Question (plain language)
Your brain doesn't save all memories equally during sleep — something selects which ones survive. We propose that VTA dopamine, working through CCK inhibitory interneurons in hippocampal CA1, is the circuit-level selector — and that forgetting is not a failure but a deliberate circuit computation.

### Research Question (30 words)
"Does VTA dopamine during NREM sleep gate CCK interneuron activity in hippocampal CA1 to selectively suppress sharp-wave ripple replay of low-salience memories, thereby constituting an active circuit mechanism for selective forgetting?"

### The Circuit Logic (step by step)
1. During waking, high-reward experiences generate awake SWRs that "tag" those memory sequences (Yang 2024)
2. During NREM sleep, VTA dopamine neurons fire in learning-dependent bursts (Sulaman 2025)
3. High dopamine (for salient/rewarding memories) → suppresses CCK interneurons → CCK brake on CA1 is released → SWR fires → memory consolidated
4. Low dopamine (for neutral/boring memories) → CCK interneurons remain active → CCK suppresses CA1 pyramidal cell firing → SWR is blocked → memory forgotten
5. Forgetting = an active inhibitory circuit event, not passive fading

### Hypothesis
During NREM sleep, low VTA dopamine output (signalling low salience) preferentially activates CCK interneurons in CA1 via D2-receptor-mediated motifs, suppressing SWR generation for those memory sequences. High dopamine (high-salience, reward-tagged memories) suppresses CCK interneuron activity — releasing the brake on SWR generation and enabling consolidation. Forgetting is therefore an active, circuit-level computation.

### Key Molecules and Cells
| Element | Role in the circuit |
|---|---|
| VTA dopamine neurons | Signal salience/reward; fire during NREM sleep |
| D2 receptors on CCK interneurons | Dopamine acts here to modulate CCK activity |
| CCK basket cells (CA1) | Perisomatic inhibition of pyramidal cells; can suppress SWR generation |
| PV basket cells (CA1) | Primarily regulate ripple frequency (150–250 Hz band) |
| CA3 pyramidal cells | Provide excitatory drive to CA1 during SWRs (sharp wave component) |
| CA1 pyramidal cells | Output cells; their synchronized firing = the SWR replay event |
| Sleep spindles (12–15 Hz) | Thalamocortical events that time-lock with SWRs and VTA bursts |

### Module Connections
- **Module 3 (circuit motifs):** The dopamine → CCK pathway is a **disinhibitory motif** (high DA suppresses CCK → net excitation of pyramidal cells) or **feedforward inhibitory motif** (low DA activates CCK → suppresses pyramidal cells). This is directly from the course.
- **Module 4 (oscillations):** SWR generation depends on E-I balance in CA1. CCK modulation shifts this balance. The ripple frequency (150–250 Hz) is set by PV interneuron mutual inhibition.
- **Module 5 (hippocampus):** CA3→CA1 is the SWR-generating circuit. Place cell sequences are what get replayed.
- **Module 6 (reward circuit):** VTA prediction error signal determines dopamine output. Rewarding experiences → high DA. Neutral experiences → low DA.

---

## 6. WORK PLAN (Three Aims)

### Aim 1 — Computational Circuit Model (Months 1–3)
- Build conductance-based (Hodgkin-Huxley) E-I network of CA1: pyramidal cells + PV + CCK interneurons
- Implement dopamine as a modulatory parameter on CCK excitability via D2-receptor gain term
- Vary dopamine level across physiological range
- Measure: SWR generation rate, ripple frequency (target 150–250 Hz), replay sequence fidelity
- Find the dopamine threshold below which SWR is suppressed ("forgetting regime")
- Software: Brian2 or NEURON (Python-based, open source)

### Aim 2 — In Vitro Slice Electrophysiology (Months 2–5)
- Acute mouse hippocampal slices
- Record CA1 LFP during spontaneous SWR generation
- Apply graded dopamine or D2 agonist/antagonist (quinpirole/sulpiride)
- Measure SWR rate, ripple frequency, amplitude
- Isolate CCK contribution using DREADD silencing in CCK-Cre mice (hM4Di lines)
- n = 6–8 animals per condition, 3–4 slices/animal

### Aim 3 — In Vivo Optogenetics During NREM (Months 4–8)
- Freely behaving CCK-Cre mice
- Implant tetrode arrays (CA1) + optic fibers (VTA)
- Two-context spatial task: one with reward (high-salience), one neutral (low-salience)
- Record CA1 LFP + single units during NREM sleep
- Epoch VTA optogenetic activation (high DA: 473 nm) or inhibition (low DA: 593 nm halorhodopsin) time-locked to detected SWRs
- Analyse: replay rates for high- vs low-salience sequences, CCK firing relative to SWRs, next-day memory recall (place preference test)
- n = 8–10 animals

---

## 7. KEY REFERENCES (Numbered Style)

[1] Buzsáki, G. (2015). Hippocampal sharp wave-ripple: A cognitive biomarker for episodic memory and planning. *Hippocampus*, 25(10), 1073–1188.

[2] Csicsvari, J., et al. (1999). Oscillatory coupling of hippocampal pyramidal cells and interneurons in the behaving rat. *J. Neurosci.*, 19(1), 274–287.

[3] Staresina, B.P., et al. (2015). Hierarchical nesting of slow oscillations, spindles and ripples in the human hippocampus during sleep. *Nature Neurosci.*, 18(11), 1679–1686.

[4] Yang, Y., et al. (2024). Selection of experience for memory by hippocampal sharp wave ripples. *Science*, 383(6689), eadk8261.

[5] Sulaman, B.A., et al. (2025). VTA dopaminergic neuronal activity during NREM sleep is required for the consolidation of motor skills. *Science Advances*, 11(19), adw7427.

[6] Izawa, S., et al. (2019). REM sleep-active MCH neurons are involved in forgetting hippocampus-dependent memories. *Science*, 365(6459), 1308–1313.

[7] Hardt, O., Nader, K., & Nadel, L. (2013). Decay happens: the role of active forgetting in memory. *Trends Cogn. Sci.*, 17(3), 111–120.

[8] Berry, J.A., et al. (2021). Dopamine-based mechanism for transient forgetting. *Nature*, 591(7850), 426–430.

[9] Duarte, R., & Colgin, L.L. (2022). Rigid and plastic streams of memory replay. *Prog. Neurobiol.*, 218, 102351.

[10] Freund, T.F. (2003). Interneuron diversity series: rhythm and mood in perisomatic inhibition. *Trends Neurosci.*, 26(9), 489–495.

[11] Dudok, B., et al. (2025). Integrating endocannabinoid signaling, CCK interneurons, and their roles in hippocampal function. *Neuron*, 113(12), 1854–1873.

[12] Liu, Y., & Zhang, X. (2025). Regulation of sharp wave-ripples by cholecystokinin-expressing interneurons and parvalbumin interneurons. *Front. Comput. Neurosci.*, 19, 1591003.

[13] Kumari, R., et al. (2014). Dopamine receptor activation reorganizes neuronal ensembles during hippocampal sharp waves in vitro. *PLOS ONE*, 9(8), e104438.

---

## 8. WHAT THE OTHER AI NEEDS TO DO

Generate a **professional academic PDF** (A4, print-ready) with the following:

### Visual and Formatting Requirements
- Clean academic design — dark navy header bar for section titles, white background body
- Title block at the top with course name, full title, student name, institute, date
- Each section clearly labelled with a coloured header
- Body text: serif or clean sans-serif, 10–11pt, justified
- References in small font, hanging indent, numbered style
- No images required — text only, but well-typeset

### Content to Include (exactly)
Use all content from Sections 5, 6, and 7 of this file. Do NOT deviate from the research question, hypothesis, work plan, or references. The word counts must match Sir's requirements:
- Title: ~18–20 words
- Abstract: ~100 words
- Research Question: ~30 words  
- Literature + Hypothesis: ~200 words
- Work Plan/Methodology: ~200 words
- Expected Outcome: ~50 words
- Significance: ~50 words
- References: numbered [1]–[13]

### Tone
Academic, precise, third-person. No casual language. No first-person ("I", "we").

### Expected Outcome Text (use verbatim)
"Low dopamine states will suppress CCK-mediated CA1 SWR generation for neutral memory sequences during NREM, while high dopamine will disinhibit SWR replay of reward-tagged sequences. Optogenetic VTA manipulation will bidirectionally shift next-day memory recall, establishing a causal dopamine-CCK-SWR forgetting circuit."

### Significance Text (use verbatim)
"Identifying a circuit mechanism for active, sleep-dependent selective forgetting reframes memory consolidation as a two-sided computation — not only what is saved but what is deliberately discarded. This has direct translational implications for conditions of maladaptive memory persistence (PTSD, OCD) and pathological forgetting (Alzheimer's disease), where targeting the CCK-dopamine axis during sleep may offer therapeutic leverage."

---

## 9. GLOSSARY OF KEY TERMS (for context)

| Term | Plain meaning |
|---|---|
| SWR / Sharp-Wave Ripple | 150–250 Hz burst of coordinated CA1 firing during rest/sleep; the "replay event" |
| NREM sleep | Deep non-dreaming sleep; when memory consolidation happens |
| CA1, CA3 | Sub-regions of hippocampus; CA3 sends drive to CA1; CA1 generates SWRs |
| PV interneuron | Fast-spiking inhibitory cell; sets ripple frequency via mutual inhibition |
| CCK interneuron | Slower modulatory inhibitory cell; can gate whether SWRs happen at all |
| VTA | Ventral Tegmental Area; source of dopamine for reward/salience signalling |
| D2 receptor | Dopamine receptor type; found on CCK interneurons; inhibitory effect |
| LFP | Local Field Potential; electrical recording of population activity in brain tissue |
| Optogenetics | Using light to turn specific neurons on or off in live animals |
| DREADD | Designer receptor activated by designer drug; chemogenetic neuron silencing tool |
| E-I balance | Ratio of excitatory to inhibitory drive in a circuit; determines oscillation type |
| Disinhibition | Inhibiting an inhibitory neuron → net excitation of downstream target |
| Prediction error | VTA signal: fires when reward > expected; silent when = expected; suppressed when < expected |
| Place cells | Hippocampal neurons that fire at specific locations; their sequences = memories |
| Sleep spindle | 12–15 Hz thalamocortical oscillation during NREM; coordinates with SWRs |

---

*End of context file. All content above is original ideation and synthesis developed through structured research conversation at IIT Kanpur, April 2026.*
