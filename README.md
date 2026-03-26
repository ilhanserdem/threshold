# THRESHOLD — A Molecular Self-Portrait

> *Seven molecules that define an identity, rendered as interactive data art.*

**SHIFTA 2026 · Creative Computing · Final Project — Data Portrait**

🔗 **[Live Demo](https://KULLANICIADINI-YAZ.github.io/threshold/)** ← *GitHub Pages aktif edince buraya kendi kullanıcı adını yaz*

---

## About the Piece

THRESHOLD is a data portrait built from olfactory chemistry. It asks the question: *what if identity could be measured not in pixels or words, but in the molecules the nose already knows how to find?*

Seven molecules — Linalool, Eugenol, Ambroxan, Hedione, Iso E Super, Galaxolide, and Khusimol — were selected from the **Pyrfume open olfactory database** and cross-referenced with the **Leffingwell & Associates odor threshold dataset** and **PubChem** molecular records. Each molecule carries a personal narrative: scents that mark morning routines, seasonal rituals, architectural transitions, and the invisible architecture of intimate space.

The visualization unfolds across five acts:

1. **The Gallery** — An interactive 3D molecular constellation (Three.js), where each molecule floats as an explorable atomic structure
2. **The Specimens** — Scroll-driven deep dives into each molecule's data, chemistry, and personal meaning
3. **The Dataset Manifesto** — A raw data grid showing thresholds, molecular weights, boiling points, and atom counts — the numbers behind the nose
4. **Compound Identity** — An interactive waveform artwork where each molecule becomes a sine-composite wave, amplitude mapped to olfactory potency (log-inverse threshold). Molecules can be soloed, muted, and frozen
5. **The Broken Vessel** — An interactive installation where a perfume bottle shatters, releasing its molecules into a six-phase generative art transformation: Chaos → Gathering → Constellation → Sacred Bloom → Golden Spiral → Breathing. The golden ratio (φ) governs the spiral and bloom formations. Web Audio API synthesizes molecular frequencies that crack, shatter, and reform with the visual

The central metaphor is the *threshold* itself — the minimum concentration at which a molecule becomes perceptible. Ambroxan's threshold is 0.002 parts per billion; Iso E Super's is 18 ppb. The piece argues that identity operates the same way: some things about a person are detected before they enter a room; others require sustained attention before they appear at all.

## Dataset

| Source | Data Used | URL |
|--------|-----------|-----|
| **Pyrfume** | Odor descriptors, molecular identifiers, threshold values | [pyrfume.org](https://pyrfume.org) |
| **Leffingwell & Associates** | Odor detection thresholds (ppb), olfactory classification | [leffingwell.com](https://www.leffingwell.com) |
| **PubChem (NIH)** | Molecular formulas, weights, boiling points, IUPAC names, CAS numbers, atomic structures | [pubchem.ncbi.nlm.nih.gov](https://pubchem.ncbi.nlm.nih.gov) |

### The Seven Molecules

| # | Name | Threshold | Descriptor | CAS |
|---|------|-----------|------------|-----|
| I | Linalool | 0.8 ppb | Lavender · Floral · Green | 78-70-6 |
| II | Eugenol | 6 ppb | Clove · Spice · Warm | 97-53-0 |
| III | Ambroxan | 0.002 ppb | Amber · Skin · Warm | 6790-58-5 |
| IV | Hedione | 7 ppb | Jasmine · Transparent · Airy | 24851-98-7 |
| V | Iso E Super | 18 ppb | Cedar · Woody · Abstract | 54464-57-2 |
| VI | Galaxolide | 1.5 ppb | Clean Musk · Soft · Intimate | 1222-05-5 |
| VII | Khusimol | 0.5 ppb | Vetiver · Earth · Smoke | 20126-76-5 |

## Visualization Approach

- **3D Molecular Gallery**: Three.js with custom atom/bond rendering, point lights per molecule, interactive raycasting
- **Waveform Synthesis**: Each molecule's olfactory potency (log-inverse of detection threshold) maps to wave amplitude. Atom count maps to frequency. Composite waves are rendered on Canvas 2D with real-time interaction
- **Generative Art Formation**: After the bottle shatters, molecules pass through six generative phases using golden ratio (φ = 1.618...) positioning, sacred geometry (Flower of Life), Fibonacci spiral paths, and organic breathing animations with particle trails
- **Sonification**: Web Audio API oscillators tuned to a pentatonic scale (C4–D5), with biquad filters. Crack → detune + crescendo. Shatter → frequency burst + exponential decay. Reform → harmonic convergence
- **Data Grid**: Animated threshold bars with staggered reveal, normalized to maximum values

## Tech Stack

- **Three.js** (r128) — 3D molecular rendering
- **Canvas 2D API** — Waveform artwork, bottle installation, data visualization
- **Web Audio API** — Molecular sonification
- **Vanilla JS** — No frameworks, single-file architecture
- **CSS** — Responsive design (768px, 480px breakpoints), custom properties, backdrop-filter

## How to Run

```bash
# Clone the repository
git clone https://github.com/KULLANICIADINI-YAZ/threshold.git

# Open in browser (no build step needed)
open index.html
```

Or simply open `index.html` in any modern browser. No server or build tools required.

## Interaction Guide

| Action | Effect |
|--------|--------|
| Click molecule (gallery) | Open detail panel with chemistry data |
| ← → arrows / nav buttons | Navigate between molecules |
| Scroll down | Enter specimen stories + data sections |
| Hover waveform band | Highlight individual molecule wave |
| Click waveform band | Solo/mute molecule |
| Freeze button | Pause waveform animation |
| Hover bottle | Crack appears progressively |
| Click bottle | Shatter → 6-phase art transformation |
| Move mouse (breathing phase) | Gently push the living art form |
| Click (breathing phase) | Reform bottle |
| ♪ Sound toggle | Enable/disable molecular sonification |

## Inspiration

- [Multiplicity](http://multiplicity.okfn.de/) by Moritz Stefaner
- [Quotidien Record](http://brianhouse.net/works/quotidian_record/) by Brian House
- [Stress Inventory](http://www.lauriefrick.com/stress-inventory/) by Laurie Frick
- [Dear Data](http://www.dear-data.com/) by Giorgia Lupi & Stefanie Posavec

## Artist Statement

> What data do you embody? I chose the data the body already knows how to read — not steps counted or emails sent, but the molecular signatures the olfactory system has been calibrated to detect for longer than civilization has existed. Seven molecules, drawn from the Pyrfume and Leffingwell databases, form this portrait: each one selected because it marks a specific moment, season, or transition in my life. The threshold — the minimum concentration at which a molecule becomes perceptible — is the most intimate metric in this dataset. It measures not what exists, but what the body is already searching for. The interactive bottle installation extends this metaphor: identity cannot be contained, and when released, it self-organizes into formations governed by the golden ratio — the same mathematics that structures sunflowers, galaxies, and the proportions of the human face. I hope viewers take away the idea that a portrait need not resemble its subject to be deeply personal, and that the invisible — scent, chemistry, the space between detection and recognition — can be the most truthful medium of all.

---

*SHIFTA 2026 · Creative Computing · Prof. Greg Hoffman*
