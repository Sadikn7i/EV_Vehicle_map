# OECD Electric Vehicle Readiness & Policy Orientation Maps

This repository features two visually polished Python maps created with PCA—that capture the structural and policy drivers of electric vehicle (EV) adoption across OECD countries.

---

## 🌎 Map 1: Economic Capacity & Technological Readiness (PC1)



**Description:**  
PC1 reflects each country’s underlying **economic capacity and EV infrastructure readiness**.  
- **High PC1 scores** (e.g. USA, Netherlands, Germany, South Korea) mean abundant economic resources and technical infrastructure for fast EV adoption.
- **Low PC1 scores** (e.g. Turkey, Mexico, Poland, Portugal) highlight limited wealth and infrastructure, indicating substantial barriers to EV uptake.  
- Each country is represented by a glowing, data-driven point, with hue and intensity encoding its PC1 (standardized) score.

---

## 🍃 Map 2: Environmental Policy Orientation & Demographics (PC2)



**Description:**  
PC2 highlights **variation in renewable energy, policy ambition, and related structural factors**:
- **High PC2** (e.g. Norway, Switzerland, Denmark, New Zealand): advanced policies, strong renewables, or distinctive “green” national models.
- **Low PC2** (e.g. South Korea, Japan, Mexico, Poland) indicates a less ambitious policy context—environmentally or structurally, sometimes despite technical capacity.
- The stylized visualization makes it easy to spot leaders and laggards at a glance.

---

## Methodology

- **Principal Component Analysis (PCA):** Used to reveal latent dimensions in economic, demographic, and energy/infrastructure data.
- **Visualization:** Built in Python with `matplotlib` and `geopandas`, leveraging advanced custom gradients, multi-layer glows, and elegant labeling.
- **Colorbars:** Encode PC1/PC2 with a continuous palette; annotations clarify “low” to “high” scores.

---

## Interpretation

- **PC1 answers:** “Who’s best equipped (economically, technically) for EV transition?”
- **PC2 answers:** “Who’s leading on environmental and demographic policy, regardless of affluence?”
- When viewed together, these maps show EV leadership is shaped by both foundational economic capacity and proactive policy ambition, two related but distinct axes.

---

## Usage

- Maps may be used freely in presentations, research, and policy reports.  
- Cite the repository and note PCA-based methodology in reuse.

---

> **For details, see the full code and raw data in this repository.**
>  
> Feedback and contributions are welcome—file issues or pull requests!

