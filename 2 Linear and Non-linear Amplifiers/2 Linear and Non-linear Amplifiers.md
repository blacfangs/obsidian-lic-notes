---
cssclasses: [ch2]
tags: [lic, amplifiers, chapter]
aliases: [Linear and non-linear amplifiers]
---
# 2 · Linear and non-linear amplifiers

> [!abstract] In this chapter
> An analog IC is **linear** if there is a linear relation between its voltage and current. Op amps (LM741, LM358, LM324, TL072) have a linear operating region (with negative feedback): the output scales proportionally with the differential input, $v_{out}\propto v_+-v_-$, and stage currents track linear signal swings. Put a non-linear element (diode, BJT) in the feedback path and you get the **non-linear** amplifiers: log and antilog.

## Linear region vs saturation

```tikz
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}[>=Stealth, font=\small]
\draw[->] (-4.2,0) -- (4.4,0) node[right]{$V_d = V_+ - V_-$};
\draw[->] (0,-2.4) -- (0,2.4) node[above]{$V_o$};
\draw[very thick, teal] (-4,-1.6) -- (-0.45,-1.6) -- (0.45,1.6) -- (4,1.6);
\draw[dashed, gray] (0.45,0) -- (0.45,1.6) -- (0,1.6);
\draw[dashed, gray] (-0.45,0) -- (-0.45,-1.6) -- (0,-1.6);
\node[left] at (0,1.6) {$+V_{sat}$};
\node[right] at (0,-1.6) {$-V_{sat}$};
\node[above] at (2.6,1.65) {Saturation};
\node[below] at (-2.6,-1.65) {Saturation};
\node[font=\small, align=left, right] at (0.7,-0.6) {Linear region\\slope $=A_{OL}$};
\end{tikzpicture}
\end{document}
```

> [!note]
> Inside the linear region the op amp is a voltage amplifier of gain $A_{OL}$. It is **not** a current–voltage relationship, because of the high input impedance of the 741.

## Map

| Linear | Non-linear |
|---|---|
| [[2.1 Inverting Amplifier]] | [[2.8 Logarithmic Amplifier]] |
| [[2.2 Non-inverting Amplifier]] | [[2.8.2 Transistor Log Amp]] |
| [[2.3 Voltage Follower]] | [[2.8.3 Matched Transistor Log Amp]] |
| [[2.4 Differentiator]] | [[2.8.4 Practical Log Amp]] |
| [[2.5 Integrator]] | [[2.11 Antilog Amplifier]] |
| [[2.6 Differential Amplifier]] | [[2.11.1 Matched Diode Antilog Amplifier]] |
| [[2.7 Summing Amplifier]] | |
| [[2.10 Instrumentation Amplifier]] | |

<div class="nav"><a class="internal-link prev" data-href="1.7 Slew Rate" href="1.7 Slew Rate">← 1.7 Slew Rate</a><a class="internal-link home-link" data-href="00 Home" href="00 Home">Home</a><a class="internal-link next" data-href="2.1 Inverting Amplifier" href="2.1 Inverting Amplifier">2.1 Inverting Amplifier →</a></div>
