---
cssclasses: [ch5]
tags: [lic, regulators, chapter]
aliases: [Voltage regulators]
---
# 5 · Voltage regulators

> [!abstract] Big idea
> A regulator holds its d.c. output constant despite changes in **input voltage, load current and temperature**: sample the output, compare with a reference, correct the error.

```tikz
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}[font=\small, thick, >=Latex,
 b/.style={draw, rounded corners=5pt, minimum width=2.6cm, minimum height=1.1cm, align=center, fill=#1}]
\node[b=orange!20] (c) at (4,2.4) {\textbf{Control element}};
\node[b=blue!12] (e) at (4,0) {\textbf{Error amplifier}};
\node[b=teal!15] (r) at (0,0) {\textbf{Reference}\\$V_{ref}$};
\node[b=gray!15] (s) at (8,0) {\textbf{Sampling}\\$R_1,R_2$};
\draw[->] (0,2.4) node[left]{$V_i$} -- (c);
\draw[->] (c) -- (9.8,2.4) node[right]{$V_o$};
\draw[->] (8,2.4) -- (s);
\fill (8,2.4) circle (2pt);
\draw[->] (s) -- node[above]{$V_{fb}$} (e);
\draw[->] (r) -- (e);
\draw[->] (e) -- node[right]{error} (c);
\end{tikzpicture}
\end{document}
```

> [!example] Typical uses
> Electroplating, electrolysis, chemical purification · arc welding (≈47–67 V at 100–250 A) · computers (12 V drives, 5 V logic, ≤3.3 V processors) · lab supplies, oscilloscopes, TVs, DVD players

A control scheme is chosen on feasibility (suitability, portability), efficiency, mechanical construction, speed of response and cost of protection. For accuracy, **closed-loop** control is normal.

## A.C. vs D.C. regulation

| | A.C. regulation | D.C. regulation |
|---|---|---|
| Control element | a.c. side of the main rectifier | d.c. side |
| Devices | SCRs, line transformers, relays | SCR/GTO (high power), BJT/MOSFET (medium, low) |
| Note | Slow response | Linear (series, shunt) or switched-mode |

## In this chapter
- [[5.1 Reference, Sampling and Error Amplifier]]
- [[5.2 Series, Shunt and Switching Control]]
- [[5.3 Practical Series Regulator]]
- [[Problem Set 2 - Regulators]]

<div class="nav"><a class="internal-link prev" data-href="4.7 Choosing a Filter" href="4.7 Choosing a Filter">← 4.7 Choosing a Filter</a><a class="internal-link home-link" data-href="00 Home" href="00 Home">Home</a><a class="internal-link next" data-href="5.1 Reference, Sampling and Error Amplifier" href="5.1 Reference, Sampling and Error Amplifier">5.1 Reference, Sampling and Error Amplifier →</a></div>
