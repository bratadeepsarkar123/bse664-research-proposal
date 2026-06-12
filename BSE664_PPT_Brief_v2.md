# PPT Generation Brief — BSE664 End-Sem Project (Revised v2)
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

> **Key implication:** Structure and Q&A together = 30% of the 40% project grade. Every slide must be logically tight, internally consistent, and Q&A-ready with clear, defensible claims. The falsification design on Slide 7 is the single strongest Q&A asset — make it visually unmissable.

---

## 4. MANDATORY SLIDE ORDER (Professor-specified)

Sir's exact required sections, in order:
1. Background
2. Hypothesis
3. Research Question
4. Work Plan
5. Expected Outcome
6. Summary

**Slide mapping across 10 slides:**
- Slide 1: Title
- Slides 2–3: Background (Part 1: 4 pillars of what is known; Part 2: The Gap)
- Slide 4: Hypothesis
- Slide 5: Research Question
- Slides 6–7: Work Plan (Aims 1 & 2; Aim 3 separately)
- Slide 8: Expected Outcome
- Slide 9: Significance & AD Link ← **added section, not replacing any required section; placed before Summary as clinical payoff**
- Slide 10: Summary

---

## 5. SLIDE CONTENT (Source material — distill to fit density limits, do NOT copy verbatim)

> **Content density rules (non-negotiable):** Max 5 bullets per slide. Max 20 words per bullet. Max 3 cards per row. Max 4 lines per card. If content exceeds limits, cut — never shrink font.

---

### Slide 1 — Title

**Display title (use this shortened version on slide):**
> Dopaminergic Gating of Memory Replay via CCK Interneurons During Sleep

**Formal full title (small text below):**
> Dopaminergic Gating of Hippocampal Sharp-Wave Ripple Content via CCK Interneurons During NREM Sleep: A Circuit Mechanism for Selective Memory Consolidation

**Subtitle line:** A Circuit Mechanism for Selective Memory Consolidation

**Presenter line:** Bratadeep Sarkar · Roll No. 240285 · BSE664 · IIT Kanpur · Prof. Debanjan Dasgupta

**Hook line (display prominently, italicised):** *"Sleep is not rest. It is selection."*

---

### Slide 2 — Background Part 1: What We Know

**Heading:** What We Know

**Module badge:** `Module 4` (top-right corner, small pill)

**5 bullets — bold key term, then one-line explanation with reference:**

1. **SWRs drive memory consolidation:** Hippocampal sharp-wave ripples (150–250 Hz, CA1) replay episodic memory traces to neocortex during sleep. [Buzsáki 2015]
2. **PV interneurons generate the ripple:** Fast-spiking PV cells produce the 150–250 Hz oscillation via mutual inhibition — the Module 4 E-I network motif.
3. **CCK interneurons act as tonic erasers:** Unlike PV cells, CCK cells fire asynchronously and directly suppress CA1 pyramidal output — default "eraser" of low-salience replay. [Klausberger 2008; Kohus 2016]
4. **Reward tags ensembles during waking:** Awake SWRs at reward delivery mark specific place cell ensembles for preferential sleep replay. [Yang et al. 2024]
5. **VTA dopamine fires during NREM sleep:** VTA dopaminergic neurons (Module 6 reward circuit) coordinate with cortical spindles during NREM to support consolidation. [Sulaman et al. 2025]

---

### Slide 3 — Background Part 2: The Gap

**Heading:** The Gap — What Is Not Known

**Module badge:** `Module 5` (top-right corner, small pill)

**Layout:** Two-column split. Left column = 4 numbered gap statements. Right column = hippocampal circuit diagram (CSS boxes + arrows, see Section 8).

**Left column — gap statements:**

1. The **local circuit mechanism** linking VTA dopamine to selective SWR replay content during sleep is unmapped.
2. It is unknown whether **CCK interneurons** are the specific cellular target through which VTA DA disinhibits reward-tagged ensembles.
3. No study has tested whether **transient CCK suppression** during SWRs is causally necessary for value-weighted memory selection.
4. The relationship between **VTA-CCK gating** and prefrontal top-down suppression of replay (Shin & Jadhav 2024) is unexplored.

**Right column — hippocampal circuit diagram (render as CSS boxes with arrows):**
```
Entorhinal Cortex
  (Grid cells · Input)
        ↓
       DG
  (Pattern separation)
        ↓
       CA3
  (Pattern completion · Recurrent)
        ↓
       CA1  ← SWR origin · Output layer
  (CA3 → CA1 via Schaffer collaterals)
```

---

### Slide 4 — Hypothesis

**Heading:** Proposed Circuit Mechanism

**Module badge:** `Module 3` (top-right corner — disinhibition motif)

**Layout:** Full-width hypothesis statement (italic, large) at top. Three equal glass cards in a row below. CSS circuit diagram at bottom.

**Hypothesis statement (display large, italic):**
> *VTA dopamine released during NREM sleep selectively disinhibits high-salience CA1 ensembles by transiently reducing CCK interneuron inhibitory tone — forming a value-weighted memory selection circuit.*

**Three cards (equal width, accent left border):**
- Card 1 — **CCK as the Eraser:** CCK interneurons tonically suppress CA1 pyramidal cells during NREM, preventing low-salience (unrewarded) sequence replay.
- Card 2 — **VTA as the Disinhibitor:** VTA dopamine suppresses CCK interneurons, disinhibiting reward-tagged pyramidal ensembles — a Module 3 disinhibition motif.
- Card 3 — **Value-Weighted Selection:** Result: high-salience traces replay preferentially. The brain actively selects what to consolidate during sleep.

**Circuit logic diagram (MANDATORY — render as a proper CSS visual with labelled boxes and arrows, NOT as plain text):**

Render TWO horizontal rows of labelled boxes connected by arrows:

Row 1 (WITH DA — label in green/cyan ✓):
`[VTA dopamine]` → `[↓ CCK interneuron]` → `[CA1 pyramidal (reward-tagged) disinhibited]` → `[SWR replay ✓]`

Row 2 (NO DA — label in muted/red ✗):
`[No DA]` → `[CCK tonically active]` → `[CA1 pyramidal (low-salience) suppressed]` → `[replay blocked — active forgetting ✗]`

Each box should be a styled rounded rectangle. Arrows between boxes. Rows clearly separated. Row 1 uses accent-2 (cyan) colour. Row 2 uses muted/desaturated colour.

---

### Slide 5 — Research Question

**Heading:** The Central Question

**Layout:** Full-width large glass card at top containing the main question. Below: 2×2 grid of equal glass cards (one sub-question per card). Do NOT use "glass pills" — use proper equal-sized cards in a 2×2 CSS grid to handle variable text length cleanly.

**Main question (display large, bold italic inside top card):**
> *How does VTA dopaminergic activity during NREM sleep bias CA1 sharp-wave ripple replay content, and does transient suppression of CCK interneurons serve as the local circuit mechanism for this bias?*

**2×2 sub-question cards:**
- ① Does VTA dopamine fire in coordination with CA1 SWRs during NREM sleep?
- ② Does DA receptor activation reduce CCK-mediated inhibition of CA1 pyramidal cells?
- ③ Is CCK suppression causally necessary for reward-biased SWR replay?
- ④ Does this VTA-CCK axis operate independently of prefrontal top-down suppression?

---

### Slide 6 — Work Plan: Aims 1 & 2

**Heading:** Computational & Pharmacological Validation

**Module badges:** `Module 2` + `Module 4` (top-right)

**Layout:** Two equal glass cards side by side.

**Left card — 🖥 Aim 1: Computational Model:**
- Build CA1 E-I network in Brian2 (Python): pyramidal + PV (mutual inhibition) + CCK (asynchronous)
- Apply SWR-locked dopamine parameter: transiently reduces CCK synaptic weight
- Measure: does intermediate DA selectively amplify SWR participation of LTP-potentiated (rewarded) ensembles?
- Module 2 link: LTP/Hebbian plasticity sets ensemble "strength"; NMDAR as coincidence detector
- Module 4 link: E-I oscillations generate the SWR; frequency set by E-I balance

**Right card — 🧪 Aim 2: In Vitro Pharmacology:**
- Acute hippocampal slices from CCK-IRES-Cre mice
- Apply D1 and D2 receptor agonists targeting CCK-expressing interneurons specifically
- Record whole-cell IPSCs from CA1 pyramidal cells at Schaffer collateral synapses
- Confirm: does DA receptor activation reduce CCK-mediated inhibition and shift pyramidal excitability?
- Validates the molecular switch before moving to in vivo work

---

### Slide 7 — Work Plan: Aim 3

**Heading:** In Vivo Closed-Loop Optogenetics

**Module badge:** `Module 6` (top-right — VTA/dopamine reward circuit)

**Layout:** One large glass card (full width) with protocol bullets. Below: a clearly separated falsification design box in a distinct accent colour (amber/warning tone).

**Protocol bullets (🐭 icon on heading):**
- Freely sleeping mice trained on a differential reward track (high vs. low reward zones)
- Online CA1 SWR detection triggers VTA ChR2 (channelrhodopsin-2) stimulation in real time
- Bayesian decoder quantifies: does VTA activation bias SWR replay toward reward sequences?
- Simultaneous cohort: optogenetic silencing of CA1 CCK interneurons (eNpHR3.0)
- Tools: SWR detection algorithm · ChR2 · eNpHR3.0 · Bayesian decoder · CCK-IRES-Cre × DAT-Cre mice

**Falsification design box (render as visually distinct card, accent border, ⚗ icon):**
- ✓ VTA bias **abolished** by CCK silencing → CCK suppression is causally necessary
- ✗ VTA bias **persists** despite CCK silencing → falsifies local model; implicates direct DA on PV/pyramidal cells

---

### Slide 8 — Expected Outcome

**Heading:** Predicted Results Across All Three Aims

**Layout:** Three equal glass cards in a row (one per aim). Below: a full-width falsifiability warning box.

**Card 1 — 🖥 Computational:**
DA parameter selectively amplifies SWR participation of LTP-potentiated (reward-tagged) ensembles; low-salience ensembles remain tonically suppressed.

**Card 2 — 🧪 In Vitro:**
D1/D2 receptor agonists significantly reduce CCK-mediated IPSCs onto CA1 pyramidal cells, shifting excitability toward replay threshold.

**Card 3 — 🐭 In Vivo:**
VTA ChR2 stimulation biases replay toward reward sequences; this effect is abolished by concurrent CCK silencing with eNpHR3.0.

**Falsifiability box (⚠ icon, full width, visually distinct):**
> If VTA stimulation biases replay **despite** CCK silencing → CCK is not the gate → direct DA action on PV cells or pyramidal cells is implicated. This falsifiable design is a core scientific strength of the proposal.

---

### Slide 9 — Significance

**Heading:** Why This Matters

**Module badge:** `Module 9` (top-right — neurodegeneration/AD)

**Layout:** Three equal glass cards in a row. Below: one full-width accent bar with the dual-axis forgetting statement.

**Card 1 — 🔬 Novel Circuit Mechanism:**
Defines CCK interneurons as a dopamine-sensitive memory gate — not previously established in the literature. Reveals a new layer of sleep-dependent consolidation control.

**Card 2 — 🧠 Alzheimer's Disease Link:**
In AD, both VTA dopaminergic neurons and hippocampal CCK interneuron populations degrade early. VTA-CCK circuit failure may cause pathological "forgetting the right things" — retaining noise while losing salient memories.

**Card 3 — 💊 Therapeutic Target:**
D1/D2 modulation of CCK cells during sleep as a novel intervention to preserve consolidation in early-stage AD. Moves AD treatment from "synaptic plaques" to circuit-level gating failures (Module 9).

**Bottom accent bar (full width):**
> **Dual-axis forgetting system:** VTA-CCK gating (value-based, bottom-up) + prefrontal ripple suppression (content-based, top-down) — two orthogonal mechanisms. [Shin & Jadhav 2024]

---

### Slide 10 — Summary

**Heading:** none (let the quote dominate)

**Layout:** Full-width quote card at top (large, italic, centred). Below: 2×3 grid of 6 numbered summary cards (equal size, alternating left-border accent colours).

**Closing quote (large, italic, centred, gradient text):**
> *"The brain does not remember everything — it selects. We propose to find the switch."*

**6 summary cards (2 columns × 3 rows):**
1. Memory consolidation during sleep is active and selective — not passive
2. CA1 CCK interneurons form a tonic "eraser" of low-salience SWR replay
3. VTA dopamine during NREM may selectively disinhibit via CCK suppression
4. Three-aim proposal: computational model → pharmacology → in vivo optogenetics
5. Falsifiable by design: CCK silencing as the critical causal test
6. VTA-CCK failure in AD → circuit mechanism for pathological forgetting → drug target

**Footer line:** Bratadeep Sarkar · 240285 · BSE664 · IIT Kanpur · Prof. Debanjan Dasgupta

---

## 6. COURSE MODULE CONNECTIONS (Mandatory — show as visible badge/pill on relevant slides)

| Module | Slide | Connection |
|--------|-------|------------|
| Module 2 | 6 | LTP/Hebbian plasticity sets ensemble "strength"; NMDAR as coincidence detector |
| Module 3 | 4 | Disinhibition circuit motif: VTA → suppresses CCK → disinhibits pyramidal = net excitation |
| Module 4 | 2, 6 | SWR oscillations (150–250 Hz); PV mutual inhibition generates ripple; E-I balance sets frequency |
| Module 5 | 3 | CA1 as SWR origin; CA3→CA1 Schaffer collateral pathway; place cells as memory trace substrate |
| Module 6 | 7 | VTA dopamine, reward prediction, VTA→hippocampus projection; dopamine as neuromodulator |
| Module 9 | 9 | Neurodegeneration in AD; circuit-level failure; dopaminergic + interneuron degradation |

---

## 7. REFERENCES (Cite on relevant slides as small italic tags)

1. Yang et al. (2024). *Science*, 383(6690), 1478–1483.
2. Buzsáki, G. (2015). *Hippocampus*, 25(10), 1073–1188.
3. Sulaman et al. (2025). *Science Advances*, 11(49), eadw7427.
4. Otmakhova & Lisman (1999). *J. Neuroscience*, 19(4), 1437–1445.
5. Lisman & Grace (2005). *Neuron*, 46(5), 703–713.
6. Shin & Jadhav (2024). *Current Biology*, 34(13), 2801–2811.
7. Klausberger & Somogyi (2008). *Science*, 321(5885), 53–57.
8. Kohus et al. (2016). *J. Physiology*, 594(13), 3745–3773.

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

### Per-Slide Design Notes

| Slide | Template Type | Key Visual Requirement |
|-------|--------------|----------------------|
| 1 | Animated Hero | 🧠 emoji float animation; gradient text on display title; hook line italicised below |
| 2 | Bullet List (5 items) | `Module 4` badge top-right; bold key term + one-line description per bullet; reference tags in small italic |
| 3 | Two-Column Split | Left: 4 gap statements; Right: **CSS hippocampal circuit diagram** (EC→DG→CA3→CA1, boxes + arrows) |
| 4 | Three Cards + Circuit | `Module 3` badge; hypothesis quote at top; 3 cards; **MANDATORY: CSS box-arrow circuit diagram** (2 rows, labelled boxes, coloured) |
| 5 | Main Question + 2×2 Grid | Large question card top; 2×2 CSS grid of 4 equal glass cards below — NOT pills |
| 6 | Two-Column Glass Cards | `Module 2` + `Module 4` badges; equal-height cards via CSS Grid; icon + heading per card |
| 7 | Fact List + Falsification Box | `Module 6` badge; protocol bullets in main card; **falsification box visually distinct** (amber/warning tone) |
| 8 | Three Cards + Warning Box | 3 equal outcome cards; ⚠ falsification box full width below |
| 9 | Three Cards + Accent Bar | `Module 9` badge; 3 equal significance cards; dual-axis statement in bottom accent bar |
| 10 | Quote + 2×3 Summary Grid | Large centred quote (gradient text); 2×3 grid of 6 numbered cards below; footer line |

### Circuit Diagram Spec (Slides 3 and 4 — CRITICAL)

Both slides require CSS-rendered circuit diagrams. These are not text with arrows — they are styled HTML elements.

**Structure for each box:**
```css
.circuit-box {
  border: 1px solid rgba(6, 182, 212, 0.5);   /* cyan border */
  border-radius: 8px;
  padding: 8px 16px;
  background: rgba(255,255,255,0.06);
  font-family: Inter, sans-serif;
  font-size: 0.85rem;
  text-align: center;
  white-space: nowrap;
}
.circuit-arrow {
  color: #06B6D4;
  font-size: 1.2rem;
  margin: 0 8px;
}
```

**Slide 3 right column:** Vertical flow (EC → DG → CA3 → CA1), each box labelled with region name + subtitle in smaller text.

**Slide 4 bottom section:** Two horizontal rows. Row 1 (WITH DA) uses cyan colour scheme. Row 2 (NO DA) uses desaturated/muted colour scheme. Each row: 4 boxes with arrows between them. Row label on left (✓ WITH DA / ✗ NO DA).

---

## 9. WHAT TO OUTPUT

1. A single `.slides.html` file (full animated deck, zero external dependencies)
2. A `.pptx` file (run: `python ~/skills/slides/scripts/convert_to_pptx.py [filename].slides.html`)
3. Share both files as downloadable artifacts via `share_files`

---

## 10. ATTACHMENTS TO PROVIDE THIS AGENT

| # | File | Purpose |
|---|------|---------|
| 1 | `BSE664_PPT_Brief_v2.md` | This file — full generation brief |
| 2 | `Bratadeep_Sarkar_240285.pdf` | Original submitted proposal — source of all content |
| 3 | `BSE664_Sir_Instructions.md` | Professor's exact requirements, deadlines, marking scheme |
| 4 | `BSE664-End-Sem-Project-GUIDELINES.pdf` | Official course handout with presentation rules |

> The agent does NOT need course module PDFs — all relevant circuit concepts are extracted into this brief.

---

## 11. AGENT INSTRUCTIONS (Copy-paste prompt)

> "You are a presentation design agent with access to the slides skill. Read the attached `BSE664_PPT_Brief_v2.md` fully before doing anything. Then generate a complete, production-quality HTML slide deck (`.slides.html`) based on the content, design spec, and per-slide notes in the brief. Export a `.pptx` as well. Critical requirements: (1) render the circuit diagrams on Slides 3 and 4 as actual CSS box-arrow visuals, not plain text; (2) place module badges on the slides specified; (3) use 2×2 CSS grid on Slide 5, not pills; (4) make the falsification box on Slides 7 and 8 visually distinct. The presentation is for a neuroscience research proposal at IIT Kanpur — it must be academically rigorous and Q&A-ready. Share both output files when done."

---

## 12. ANTICIPATED Q&A — PER SLIDE (Prepare for these)

| Slide | Likely Question | Prepared Answer |
|-------|----------------|-----------------|
| 2 | "How exactly do CCK and PV interneurons differ functionally?" | PV cells fire in synchrony with pyramidal cells and generate the fast oscillation via mutual inhibition (Module 4). CCK cells fire asynchronously and suppress pyramidal output tonically — they are modulatory, not rhythmic. |
| 3 | "Why is the local circuit gap significant when VTA-hippocampus projections are known?" | VTA projections to hippocampus are established (Lisman & Grace 2005), but the specific interneuron subtype mediating this effect on SWR content has never been identified. That is the gap. |
| 4 | "Is this disinhibition mechanism well-established in other circuits?" | Yes — disinhibition (inhibit the inhibitor → net excitation) is a canonical Module 3 circuit motif seen in cortical, cerebellar, and basal ganglia circuits. We are applying it to the hippocampal CCK-pyramidal axis. |
| 5 | "Why focus on CCK specifically and not other interneuron subtypes?" | CCK cells are anatomically positioned to receive dopaminergic input (D1/D2 receptors expressed on CCK cells) and are known to suppress pyramidal output asynchronously — making them the most plausible molecular target. |
| 6 | "How will you validate the computational model is biologically realistic?" | The model is constrained by known parameters — PV mutual inhibition frequency, CCK synaptic kinetics from patch-clamp data, ensemble size from place cell literature. Aim 2 then validates the molecular switch in actual tissue. |
| 7 | "What if the Bayesian decoder cannot distinguish reward-biased replay reliably?" | The decoder is based on established methods (Shin & Jadhav lab). If decoding accuracy is insufficient, we would use a simpler metric: co-activation index of reward-place cells during detected SWRs. |
| 8 | "If CCK silencing falsifies your model, does the entire proposal fail?" | No — it is a productive failure. Direct DA action on PV cells or pyramidal cells would still be a novel finding and would redirect the field toward a different local mechanism. |
| 9 | "What is the specific evidence that CCK interneurons degrade in AD?" | Post-mortem AD hippocampi show selective loss of CCK-expressing interneurons alongside VTA dopaminergic neuron atrophy — both occur early, in prodromal stages, before amyloid burden is severe. |

---

*Brief compiled by Perplexity AI — Revised v2, April 2026*
*Content source: Bratadeep_Sarkar_240285.pdf (submitted proposal)*
*Course: BSE664, IIT Kanpur*
