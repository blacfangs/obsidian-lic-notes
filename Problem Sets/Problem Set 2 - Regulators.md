---
cssclasses: [ps]
tags: [lic, problems, regulators]
aliases: [Problem set 2]
---
# Problem Set 2 · Regulators

## Question 1

> [!question] (a) Schemes for d.c. regulation and (b) principle of operation
> > [!derive]- Answer
> > **Linear series, linear shunt, switched-mode.** All sample the output, compare with a reference and let the error drive the control element to oppose the change. Series: element between supply and load, its drop varies. Shunt: element across the load, diverted current varies. Switching: a switch with varying duty cycle followed by an LC filter.

### The circuit

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}
\node[op amp, noinv input up] (A) at (3.8,2.5) {};
\node[npn] (Q2) at (5.9,2.5) {};
\node[npn] (Q1) at (7.4,3.7) {};
\node[below] at (5.7,1.4) {$Q_2$};
\node[right] at (7.9,3.7) {$Q_1$};
\draw (-0.6,5.2) node[left]{$V_i$: 15--40 V} to[short, o-] (1,5.2) node[circ]{} -- (5.9,5.2) node[circ]{} -- (7.4,5.2) -- (Q1.C);
\draw (Q2.C) -- (5.9,5.2);
\draw (1,5.2) to[R={$6.8\,\mathrm{k\Omega}$}] (1,2.99) node[circ]{} -- (A.+);
\draw (1,0) node[ground]{} to[zD, l={4.7 V}] (1,2.99);
\draw (A.out) -- (Q2.B);
\draw (Q2.E) -- (5.9,1.5) -- (6.56,1.5) -- (Q1.B);
\draw (Q1.E) -- (7.4,2.3) -- (9.4,2.3) node[circ]{} to[R={$12\,\mathrm{k\Omega}$}] (9.4,0.8) node[circ]{} to[R={$12\,\mathrm{k\Omega}$}] (9.4,-0.9) node[ground]{};
\draw (A.-) -- (2.2,2.01) -- (2.2,0.8) -- (9.4,0.8);
\draw (9.4,2.3) to[short, -o] (10.6,2.3) node[right]{$V_o$};
\end{circuitikz}
\end{document}
```

> [!derive]- (c) Output voltage, dissipation, efficiency
> $\beta=12/(12+12)=0.5$, $A_d=10^5$, $2V_{BE}=1.3\,\text{V}$:
> $$V_o=\frac{10^5(4.7)-1.3}{1+10^5(0.5)}=\frac{469\,998.7}{50\,001}\approx\mathbf{9.40\,V}$$
> At 2 A the worst-case dissipation is $(40-9.4)(2)\approx61\,\text{W}$; efficiency runs from 63 % at 15 V to 24 % at 40 V.

```tikz
\usepackage{pgfplots}
\pgfplotsset{compat=1.16}
\begin{document}
\begin{tikzpicture}
\begin{axis}[width=10cm, height=6cm, grid=major, xlabel={$V_i$ (V)}, ylabel={\% (solid) / W (dashed)}, domain=15:40, samples=40, ymin=0, ymax=105, title={Linear regulator, $V_o=9.4$ V, $I_L=2$ A}]
\addplot[very thick, blue!70!black] {940/x};
\addplot[very thick, red!75!black, dashed] {2*(x-9.4)};
\legend{efficiency (\%), pass-element dissipation (W)}
\end{axis}
\end{tikzpicture}
\end{document}
```

> [!derive]- (d) Sources of error
> $V_Z$ varies with Zener current (1.5 to 5.2 mA over the input range) and temperature · resistor tolerances · op-amp offset, bias current and finite gain · $V_{BE}$ differing from 0.65 V at high current (small effect, inside the loop).

## Question 2

### (a) Closed-loop shunt regulator

```tikz
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}[font=\small, thick, >=Latex,
 b/.style={draw, rounded corners=5pt, minimum width=2.4cm, minimum height=1.1cm, align=center, fill=#1}]
\node[b=orange!20] (rs) at (2,3) {Series\\resistor};
\node[b=orange!20] (sh) at (4.5,0.8) {Shunt\\element};
\node[b=blue!12] (e) at (7.5,0.8) {Error\\amplifier};
\node[b=gray!15] (s) at (10.5,0.8) {Sampling\\element};
\node[b=teal!15] (r) at (7.5,-1.2) {Reference};
\draw[->] (-0.6,3) node[left]{$V_i$} -- (rs);
\draw[->] (rs) -- (12,3) node[right]{$V_o$};
\fill (4.5,3) circle (2pt) (10.5,3) circle (2pt);
\draw[->] (4.5,3) -- (sh);
\draw[->] (10.5,3) -- (s);
\draw[->] (s) -- (e);
\draw[->] (r) -- (e);
\draw[->] (e) -- (sh);
\end{tikzpicture}
\end{document}
```

> [!derive]- Explanation
> The series resistor drops $V_i-V_o$. If $V_o$ tends to rise, the amplifier makes the shunt element draw more current, increasing that drop; the reverse if $V_o$ falls.

### (b) Output voltage and stability factor

> [!note]
> The circuit given is actually a **series** regulator with current limiting.

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}
\node[op amp, noinv input up] (A) at (3.8,2.5) {};
\node[npn] (Q2) at (6.2,2.5) {};
\node[npn] (Q1) at (7.7,3.7) {};
\node[npn] (Q3) at (11,3.9) {};
\node[below] at (6,1.4) {$Q_2$};
\node[left] at (7.3,4.2) {$Q_1$};
\node[right] at (11.5,3.9) {$Q_3$};
\draw (-0.6,5.2) node[left]{$V_i$: 20--30 V} to[short, o-] (1,5.2) node[circ]{} -- (6.2,5.2) node[circ]{} -- (7.7,5.2) -- (Q1.C);
\draw (Q2.C) -- (6.2,5.2);
\draw (1,5.2) to[R={$4.7\,\mathrm{k\Omega}$}] (1,2.99) node[circ]{} -- (A.+);
\draw (1,0) node[ground]{} to[zD, l={4.7 V}] (1,2.99);
\draw (A.out) -- (5.2,2.5) node[circ]{} -- (Q2.B);
\draw (Q2.E) -- (6.2,1.5) -- (6.86,1.5) -- (Q1.B);
\draw (Q1.E) -- (7.7,2.3) -- (8.4,2.3) node[circ]{} to[R=$R_{CS}$] (11,2.3) node[circ]{} -- (12,2.3) node[circ]{};
\draw (8.4,2.3) |- (Q3.B);
\draw (Q3.E) -- (11,2.3);
\draw (Q3.C) -- (11,6) -- (5.2,6) -- (5.2,2.5);
\draw (12,2.3) to[R={$10\,\mathrm{k\Omega}$}] (12,0.8) node[circ]{} to[R={$5\,\mathrm{k\Omega}$}] (12,-0.9) node[ground]{};
\draw (A.-) -- (2.2,2.01) -- (2.2,0.8) -- (12,0.8);
\draw (12,2.3) to[short, -o] (13.2,2.3) node[right]{$V_o$};
\end{circuitikz}
\end{document}
```

> [!derive]- Solution
> $\beta=5/15=1/3$, and $R_{CS}$ is inside the loop:
> $$V_o\approx\frac{V_Z}{\beta}=3(4.7)=14.1\,\text{V}$$
> Ideal $V_Z$ and op amp give $S_V=\Delta V_o/\Delta V_i\approx0$. With Zener resistance $r_z$:
> $$S_V=\left(1+\frac{R_1}{R_2}\right)\frac{r_z}{R_A+r_z},\qquad R_A=4.7\,\text{k}\Omega$$
> $r_z$ is not given; **assuming** $10\,\Omega$: $S_V=3(10/4710)\approx6.4\times10^{-3}$, about 64 mV over the 10 V input range.

### (c) Transistors and protection

> [!derive]- Solution
> - Gain: $\beta_1\beta_2\ge2\,\text{A}/20\,\text{mA}=100$ (minimum values at 2 A).
> - Voltage: $V_{CEO}>30\,\text{V}$ with margin (≥45 V).
> - Current: comfortably above the limit (≥3 A for $Q_1$).
> - Power: normal worst case $(30-14.1-0.6)(2)\approx31\,\text{W}$; shorted output $(30-0.65)(2.17)\approx64\,\text{W}$.
> - Short circuit: $Q_3$ conducts when $I_LR_{CS}\approx0.65\,\text{V}$ and diverts base drive from $Q_2$:
>   $$R_{CS}\approx\frac{0.65}{I_{lim}},\qquad R_{CS}=0.30\,\Omega\ (\ge2\,\text{W})\Rightarrow I_{lim}\approx2.17\,\text{A}$$
> - Foldback limiting would cut short-circuit dissipation further.

<div class="nav"><a class="internal-link prev" data-href="5.3 Practical Series Regulator" href="5.3 Practical Series Regulator">← 5.3 Practical Series Regulator</a><a class="internal-link home-link" data-href="00 Home" href="00 Home">Home</a><span></span></div>
