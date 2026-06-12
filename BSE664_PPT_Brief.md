# PPT Generation Brief — BSE664 End-Sem Project
## For: AI Agent tasked with building the final presentation slides

---

## 1. CONTEXT

- **Student:** Bratadeep Sarkar (Roll No. 240285)
- **Course:** BSE664 — Circuits and Systems Neuroscience, IIT Kanpur
- **Instructor:** Prof. Debanjan Dasgupta
- **Task:** Build the end-semester project presentation (worth 40% of total course score)
- **Submission deadline:** 23rd April 2026 (PDF or PPTX)
- **Presentation date:** 25th April 2026, MFCEM Seminar Hall, IIT Kanpur

---

## 2. HARD CONSTRAINTS (NON-NEGOTIABLE)

| Rule | Value |
|------|-------|
| Maximum slides | **10** (including title slide) |
| Presentation time | **8 minutes** + 2 min Q&A |
| Output format | `.slides.html` + `.pptx` |
| Slide order | Fixed by professor (see Section 4) |
| Style | **Aurora Borealis** dark theme (deep indigo bg, violet + cyan accents) |
| Font | Instrument Serif (display) + Inter (body) |

---

## 3. MARKING SCHEME (Presentation Component)

| Criterion | Weight |
|-----------|--------|
| Presentation structure & logical flow | 15% |
| Delivery | 10% |
| Q&A | 15% |

> **Key implication:** Structure and Q&A together = 30%. Every slide must be logically tight and QA-ready with clear, defensible claims.

---

## 4. MANDATORY SLIDE ORDER (Professor-specified)

Build slides in **exactly this order:**

1. Title slide
2. Background
3. Hypothesis
4. Research Question
5. Work Plan
6. Expected Outcome
7. Summary

> You have 10 slides total. Expand Background into 2 slides and Work Plan into 2 slides to fill the count appropriately. Do NOT deviate from this order.

**Slide count suggestion:**
- Slide 1: Title
- Slides 2–3: Background (Part 1: what is known; Part 2: the gap)
- Slide 4: Hypothesis
- Slide 5: Research Question
- Slides 6–7: Work Plan (Aims 1–2 and Aim 3 separately)
- Slide 8: Expected Outcome
- Slide 9: Significance & AD Link
- Slide 10: Summary

---

## 5. FULL PROPOSAL CONTENT (Use this verbatim for slide content)

### 5.1 Title
> Dopaminergic Gating of Hippocampal Sharp-Wave Ripple Content via CCK Interneurons During NREM Sleep: A Circuit Mechanism for Selective Consolidation

**Presenter line:** Bratadeep Sarkar | Roll No. 240285 | BSE664 | IIT Kanpur

---

### 5.2 Background — What Is Known (Slide 2)

Use these as the key points. Each bullet should be one crisp line on the slide, with brief annotation:

- **SWRs are the vehicle of memory consolidation:** Hippocampal sharp-wave ripples (SWRs, 150–250 Hz, CA1) are the electrophysiological events during which episodic memory traces are replayed to the neocortex [Buzsáki 2015]
- **PV interneurons generate the SWR rhythm:** Fast-spiking parvalbumin (PV) interneurons create the 150–250 Hz ripple via mutual inhibition — this is the Module 4 circuit motif (E-I network oscillations)
- **CCK interneurons act as asynchronous suppressors:** Unlike PV cells, CCK interneurons fire asynchronously and directly suppress CA1 pyramidal cell output — acting as a tonic "eraser" of replay [Klausberger & Somogyi 2008; Kohus et al. 2016]
- **Reward tags specific ensembles during waking:** Awake SWRs at reward delivery mark specific place cell ensembles for preferential sleep replay [Yang et al. 2024]
- **VTA dopamine fires during NREM sleep:** VTA dopaminergic neurons — central to the reward circuit (Module 6) — fire during NREM sleep and coordinate with cortical spindles to support consolidation [Sulaman et al. 2025]
- **DA can suppress interneuron-mediated inhibition in CA1:** Dopaminergic fibers inhibit the direct cortical pathway to CA1 pyramidal cells via interneuron-mediated mechanisms [Otmakhova & Lisman 1999]

---

### 5.3 Background — The Gap (Slide 3)

**What is NOT known (this is the gap the proposal fills):**

- The **local circuit mechanism** linking the VTA dopamine "reward tag" to selective replay content during sleep is unmapped
- It is unknown whether CCK interneurons are the specific cellular target through which VTA DA acts to disinhibit reward-tagged ensembles
- No study has tested whether transient suppression of CCK cells during SWRs is **causally necessary** for value-weighted memory selection
- The relationship between VTA-CCK gating and prefrontal top-down suppression of replay is unexplored

> **Frame this as:** "This is known. This is NOT known. We propose to test the not-known."

---

### 5.4 Hypothesis (Slide 4)

> VTA dopamine released during NREM sleep **selectively disinhibits** high-salience place cell ensembles in CA1 by transiently reducing CCK interneuron inhibitory tone. This permits replay of reward-tagged sequences while baseline CCK activity actively suppresses low-salience traces — forming a **value-weighted memory selection circuit** operating orthogonally to prefrontal top-down suppression.

**Circuit logic to visualize on this slide (text description for diagram):**
```
VTA dopamine (NREM) 
    → suppresses CCK interneuron 
        → disinhibits CA1 pyramidal cell (reward-tagged)
            → SWR replay of high-salience sequence ✓

No VTA dopamine
    → CCK active 
        → suppresses CA1 pyramidal cell (low-salience)
            → SWR replay blocked ✗  (active forgetting)
```

**Course modules embedded here:** Module 3 (disinhibition motif), Module 4 (SWR oscillations), Module 6 (VTA-DA reward circuit)

---

### 5.5 Research Question (Slide 5)

> How does VTA dopaminergic activity during NREM sleep bias CA1 sharp-wave ripple replay content, and does transient suppression of CCK interneurons serve as the **local circuit mechanism** for this bias?

**Sub-questions (for bullet points):**
- Does VTA DA fire in coordination with CA1 SWRs during sleep?
- Does DA receptor activation reduce CCK-mediated inhibition of CA1 pyramidal cells?
- Is CCK suppression **causally necessary** for reward-biased SWR replay?
- Does this VTA-CCK axis operate independently of prefrontal suppression?

---

### 5.6 Work Plan — Aims 1 & 2 (Slide 6)

**Aim 1 — Computational Proof-of-Concept**
- Build a CA1 E-I network in **Brian2** (Python)
- Cell types: pyramidal cells + fast-spiking PV (mutual inhibition) + asynchronous CCK
- Apply transient SWR-locked "dopamine" parameter that reduces CCK synaptic weight
- Measure: does intermediate DA selectively increase SWR participation of strongly LTP-potentiated (rewarded) ensembles?
- Module link: Module 2 (LTP/Hebbian plasticity sets ensemble "strength"), Module 4 (E-I oscillations)

**Aim 2 — In Vitro Pharmacology**
- Acute hippocampal slices from **CCK-IRES-Cre mice**
- Apply D1 and D2 receptor agonists targeting CCK-expressing interneurons
- Record whole-cell **IPSCs** from CA1 pyramidal cells at Schaffer collateral synapses
- Confirm: does DA receptor activation shift pyramidal cell excitability by reducing CCK-mediated inhibition?
- This validates the molecular switch before moving to in vivo

---

### 5.7 Work Plan — Aim 3 (Slide 7)

**Aim 3 — In Vivo Closed-Loop Optogenetics**
- Freely sleeping mice trained on a **differential reward track** (high vs. low reward zones)
- Online detection of CA1 SWRs → triggers **VTA ChR2** (channelrhodopsin-2) stimulation
- **Bayesian decoder** quantifies: does VTA activation bias replay toward reward-associated sequences?
- Simultaneous cohort: **optogenetic silencing of CA1 CCK interneurons** (eNpHR3.0)
  - If VTA bias is abolished → CCK suppression is causally necessary ✓
  - If VTA bias persists despite CCK silencing → falsifies local model; implicates direct DA on PV/pyramidal cells

**Key tools to name on slide:**
- SWR online detection algorithm (closed-loop system)
- ChR2 (VTA activation), eNpHR3.0 (CCK silencing)
- Bayesian sequence decoder
- CCK-IRES-Cre × DAT-Cre dual transgenic mice

---

### 5.8 Expected Outcome (Slide 8)

**Positive result (hypothesis confirmed):**
- Computationally: DA parameter selectively amplifies replay of LTP-potentiated ensembles
- In vitro: D1/D2 agonists reduce CCK-mediated IPSCs onto pyramidal cells
- In vivo: VTA ChR2 stimulation biases replay toward reward sequences; effect **abolished** by CCK silencing

**Falsification (built-in):**
- If VTA stimulation biases replay **despite** CCK silencing → direct DA action on PV cells or pyramidal cells; CCK is not the gate
- This is a strength of the proposal — it is falsifiable by design

> Emphasize: the proposal is structured around a **testable, falsifiable hypothesis** — this is what Sir rewards.

---

### 5.9 Significance & AD Link (Slide 9)

- **Two orthogonal forgetting mechanisms:** VTA-CCK gating (value-based, bottom-up) operates alongside prefrontal top-down suppression — together forming a dual-axis active forgetting system
- **Novel circuit mechanism:** Defines CCK interneurons as a dopamine-sensitive memory gate — not previously established
- **Alzheimer's disease link:** In AD, both the VTA dopaminergic system and hippocampal interneuron populations degrade early. If this VTA-CCK circuit fails, the brain may pathologically "forget the right things" — losing the ability to consolidate salient experiences while retaining noise
- **Therapeutic implication:** Targeting D1/D2 receptor modulation of CCK cells during sleep could be a novel intervention to preserve memory consolidation in early-stage AD
- **Clinical framing:** This moves the AD conversation from "synaptic plaques" to **circuit-level gating failures** — consistent with the course's Module 9 emphasis on circuit dysfunction in neurodegeneration

---

### 5.10 Summary (Slide 10)

**One-line per point:**
- Memory consolidation during sleep is **active and selective**, not passive
- CA1 CCK interneurons form a tonic "eraser" of low-salience SWR replay
- VTA dopamine during NREM sleep may act as a **selective disinhibitor** via CCK suppression
- Three-aim proposal: computational model → pharmacology → in vivo optogenetics
- Falsifiable by design: CCK silencing as the critical causal test
- If VTA-CCK gating degrades in AD → circuit mechanism for pathological forgetting → new drug target

**Closing line on slide:**
> "The brain does not remember everything — it selects. We propose to find the switch."

---

## 6. COURSE MODULE CONNECTIONS (Mandatory — mention explicitly)

| Module | Connection in this proposal |
|--------|-----------------------------|
| Module 2 | LTP/Hebbian plasticity sets "ensemble strength" of reward-tagged cells; NMDAR as coincidence detector |
| Module 3 | **Disinhibition circuit motif**: VTA → suppresses CCK → disinhibits pyramidal = net excitation |
| Module 4 | SWR oscillations (150–250 Hz), PV mutual inhibition generates ripple rhythm; E-I balance sets frequency |
| Module 5 | CA1 as SWR origin; CA3→CA1 Schaffer collateral pathway; place cells as memory trace substrate |
| Module 6 | VTA dopamine, reward prediction, VTA→hippocampus projection; dopamine as neuromodulator of consolidation |
| Module 9 | Neurodegeneration in AD; circuit-level failure; cholinergic + dopaminergic system degradation |

---

## 7. REFERENCES (For citations on slides)

1. Yang et al. (2024). Selection of experience for memory by hippocampal sharp wave ripples. *Science*, 383(6690), 1478–1483.
2. Buzsáki, G. (2015). Hippocampal sharp wave-ripple: A cognitive biomarker. *Hippocampus*, 25(10), 1073–1188.
3. Sulaman et al. (2025). VTA dopaminergic activity during NREM sleep facilitates motor memory consolidation. *Science Advances*, 11(49), eadw7427.
4. Otmakhova & Lisman (1999). Dopamine selectively inhibits the direct cortical pathway to CA1. *J. Neuroscience*, 19(4), 1437–1445.
5. Lisman & Grace (2005). The hippocampal-VTA loop. *Neuron*, 46(5), 703–713.
6. Shin & Jadhav (2024). Prefrontal cortical ripples mediate top-down suppression of hippocampal reactivation. *Current Biology*, 34(13), 2801–2811.
7. Klausberger & Somogyi (2008). Neuronal diversity and temporal dynamics. *Science*, 321(5885), 53–57.
8. Kohus et al. (2016). Properties of inhibitory synaptic communication in CA3. *J. Physiology*, 594(13), 3745–3773.

---

## 8. DESIGN SPECIFICATION

### Theme: Aurora Borealis (Dark Neural)
| Token | Value |
|-------|-------|
| Background | Deep indigo `#0f0a2a` → dark teal `#0a192f` |
| Accent 1 | Electric violet `#7C3AED` |
| Accent 2 | Cyan `#06B6D4` |
| Accent 3 | Soft purple `#A78BFA` |
| Font (display) | Instrument Serif |
| Font (body) | Inter |
| Glass bg | `rgba(255,255,255,0.06)`, blur 12px |
| Vignette | `rgba(0,0,0,0.4)` |

### Slide-by-Slide Design Notes

| Slide | Template Type | Notes |
|-------|--------------|-------|
| 1 — Title | Animated Hero | Brain/neuron emoji (🧠) or floating circuit emoji; gradient text title; subtitle = "BSE664 · Bratadeep Sarkar · 240285" |
| 2 — Background Pt 1 | Bullet List | Max 5 bullets, each with reference tag; heading = "What We Know" |
| 3 — Background Pt 2 | Two-Column Split | Left: "The Gap" bullets; Right: large circuit diagram as text/CSS art showing EC→DG→CA3→CA1 path |
| 4 — Hypothesis | Executive Summary (stacked cards) | 3 cards with gradient left border: (1) CCK as eraser, (2) VTA as disinhibitor, (3) result = value-weighted selection. Include the circuit logic arrows as styled text block |
| 5 — Research Question | Big stat / single focal slide | Large gradient question text; 4 sub-questions in glass pills below |
| 6 — Work Plan Aims 1&2 | Two-Column Glass Cards | Left card = Aim 1 (Computational), Right card = Aim 2 (Pharmacology); emoji icons 🖥️ and 🧪 |
| 7 — Work Plan Aim 3 | Fact List with Emoji | Aim 3 with 🐭 mouse icon; 4-5 bullet steps; falsification condition highlighted in accent color |
| 8 — Expected Outcome | Stat Callout | 3 outcome cards (Computational / In Vitro / In Vivo); falsification condition as a separate warning-style card |
| 9 — Significance | Three-Card Grid | Card 1: Novel circuit; Card 2: AD connection; Card 3: Therapeutic target |
| 10 — Summary | Thank You / Cinematic | Closing quote "The brain does not remember everything — it selects. We propose to find the switch." + 6 summary bullets |

---

## 9. WHAT TO OUTPUT

1. A single `.slides.html` file (full animated deck, zero dependencies)
2. A `.pptx` file (converted from the HTML via `python ~/skills/slides/scripts/convert_to_pptx.py`)
3. Share both files as downloadable artifacts

---

## 10. ATTACHMENTS TO PROVIDE THIS AGENT

When handing this brief to another AI agent, attach the following files:

| # | File | Why |
|---|------|-----|
| 1 | `BSE664_PPT_Brief.md` | **This file** — the full generation brief |
| 2 | `Bratadeep_Sarkar_240285.pdf` | Original proposal — ground truth for all content |
| 3 | `BSE664_Sir_Instructions.md` | Professor's exact requirements, deadlines, marking scheme |
| 4 | `BSE664-End-Sem-Project-GUIDELINES.pdf` | Official course handout with presentation rules |

> **No other files are needed.** The agent does NOT need the course module PDFs — all relevant circuit concepts have been extracted and written into this brief above.

---

## 11. AGENT INSTRUCTIONS (Copy-paste prompt)

> "You are a presentation design agent. Read the attached `BSE664_PPT_Brief.md` carefully and in full before doing anything else. Then generate a complete, production-quality HTML slide deck (`.slides.html`) following the slides skill instructions, based entirely on the content, design spec, and slide-by-slide notes in the brief. Also export a `.pptx`. The presentation is for a neuroscience research proposal at IIT Kanpur — it must be academically rigorous, visually impressive, and follow the exact slide order and count specified. Share both output files when done."

---

*Brief compiled by Perplexity AI — April 2026*
*Content source: Bratadeep_Sarkar_240285.pdf (submitted proposal)*
*Course: BSE664, IIT Kanpur*
