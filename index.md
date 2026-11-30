---
layout: default
title: LU ZIYI — Data Science Portfolio
---

# LU ZIYI

**Data Science and Data Visualization · University of Macau**
Student ID MC652428 · CISC7204 / CISC7201 (2026/2027 Semester 1)

I study data science and data visualisation. I am most interested in the step that comes
before drawing: deciding what a chart is allowed to claim. This page is my portfolio, and
the project below is the one I would show first.

---

## What I work with

These are the tools I actually used in this course, in submitted work — not a wish list.

| Area | Tools |
|---|---|
| Data handling | Python, pandas, NumPy, Jupyter |
| Static visualisation | Matplotlib, Seaborn |
| Interactive / geographic | Plotly, Folium, Dash |
| Reproducibility | versioned scripts with a fixed run order, `requirements.txt`, checksummed raw data |

---

## Project: Mapping the World's Languages

**Where linguistic diversity and endangerment concentrate — a data-visualization study of
8,304 documented languages.**

Team project, Class L — Team 01 (six members). My role: **Developer (Visualization)** —
all figures, the map layers, the dashboard views, and the visual standard.

### The research question

> How are the world's documented languages distributed across macro-areas, and where do
> endangered languages concentrate when the count is expressed as a share of *each area's
> own languages* rather than of the world total?

The question is split into three sub-questions, each answered by exactly one core figure:
distribution by area and family; word-order shares and their coverage limit; and the
endangered share of each area.

### One figure

![Endangered share of each area's own documented languages](figures/fig3_endangerment_share.png)

### What it shows

Ranked by **share of their own languages**, South America leads at 56% (373 of 671) and
Africa is last at 13% (296 of 2,336). Ranked by **raw count**, Eurasia leads with 750.
Same data, same six areas, two different rankings — and neither is wrong. A count answers
*where most endangered languages are*; a share answers *how much of an area is at risk*.

### The limitation I would state first

The endangerment list is a **community mirror** of the third edition of the UNESCO Atlas,
not the Atlas itself. The five degrees were collapsed to one endangered / not-endangered
flag, which bounds the damage of a single mislabelled degree. There is no speaker-level
data, so this cannot rank how close a language is to disappearing — only how many of an
area's documented languages are classified as at risk.

A second limit belongs to the visuals: word order is recorded for 1,375 of the 8,304
languages (16.6%), so that layer is a **separate figure** and is never laid over the full
map. Overlaid, 16.6% would have read as 100%.

### How it was built, and how to check it

Three open sources joined on Glottocode (ISO 639-3 as fallback): Glottolog CLDF, WALS
parameter 81A, and the UNESCO Atlas mirror. 8,304 language-level records carry coordinates,
8,296 of them a macro-area; the word-order join rate is 96.2% (1,323 of 1,375), and the 52
unmatched records are counted and logged rather than dropped.

```
python pipeline/01_integrate.py   # rebuilds the table, prints the quality table
python pipeline/02_figures.py     # redraws the figures
python pipeline/03_dashboard.py   # serves the interactive dashboard on :8050
```

If the numbers printed by step 01 do not match the report, the report is wrong — not the
script.

**Repository:** [github.com/ZIY428/cisc7204-language-project](https://github.com/ZIY428/cisc7204-language-project)
· **Status:** complete; figures and pipeline reproduce from raw files with no manual step.

---

## What I learned

*I decide what not to draw before I decide how to draw it.* Colour and scale are arguments:
a truncated axis or a full-map overlay changes what a reader concludes more than any caption
does. The hardest work in this project was not the join or the charts — it was deciding what
the figures were allowed to say, and then writing those limits into the figures themselves,
where they cost visual space.

---

## Contact

- University of Macau email: `mc65242@um.edu.mo`
- Repository: [cisc7204-language-project](https://github.com/ZIY428/cisc7204-language-project)
- Course portfolio, 2026/2027 Semester 1

<sub>Figures generated from Glottolog CLDF (CC BY 4.0), WALS Online (CC BY 4.0) and a
community mirror of the UNESCO Atlas of the World's Languages in Danger. Base map: Natural
Earth.</sub>
