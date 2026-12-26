---
cssclasses: [ps]
tags: [lic, problems, log, antilog]
aliases: [Problem set 1]
---
# Problem Set 1 · Log and antilog

> [!note] From classroom notes. Take $\eta=1$, $V_T=26\,\text{mV}$
> Try each one before opening the solution.

## 1 · Basic transistor log amp
$R_i=10\,\text{k}\Omega$, $I_o=10^{-13}\,\text{A}$. Find $V_o$ for $V_i$ = 10 mV, 100 mV, 1 V, 10 V and comment.

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}
\node[op amp] (A) at (0,0) {};
\node[npn] (Q) at (2,2.2) {};
\node[right] at (2.7,2.2) {$Q$};
\draw (A.-) -- (-2,0.49) node[circ]{};
\draw (-5.2,0.49) node[left]{$V_s$} to[R=$R_1$, i_=$I_1$, o-] (-2,0.49);
\draw (-2,0.49) -- (-2,3.9) -- (2,3.9) -- (Q.C);
\draw (Q.E) -- (2,0) node[circ]{};
\draw (Q.B) -- ++(-0.7,0) node[ground]{};
\draw (A.out) to[short, -o] (3.8,0) node[right]{$V_o$};
\draw (A.+) -- ++(-0.8,0) node[ground]{};
\end{circuitikz}
\end{document}
```

> [!derive]- Solution
> $I_C=V_i/R_i$ and $V_o=-V_{BE}$:
> $$V_o=-V_T\ln\frac{V_i}{I_oR_i}=-0.026\ln\frac{V_i}{10^{-9}}$$
>
> | $V_i$ | $I_C$ | $V_o$ |
> |---|---|---|
> | 10 mV | 1 µA | −0.419 V |
> | 100 mV | 10 µA | −0.479 V |
> | 1 V | 100 µA | −0.539 V |
> | 10 V | 1 mA | −0.599 V |
>
> The input changes ×1000 but $V_o$ only by 180 mV (≈60 mV per decade): the signal is **compressed**.

## 2 · Basic transistor antilog amp
$R_f=10\,\text{k}\Omega$, $I_o=10^{-13}\,\text{A}$. Find $V_o$ for $V_i$ = 0.4 V, 0.5 V, 0.6 mV and comment.

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}
\node[op amp] (A) at (0,0) {};
\node[pnp, rotate=90] (Q) at (-3.4,0.49) {};
\draw (-5.6,0.49) node[left]{$V_i$} to[short, o-] (Q.E);
\draw (Q.C) -- (A.-);
\draw (Q.B) -- ++(0,-0.6) node[ground]{};
\node[above] at (-3.4,0.9) {$Q$};
\draw (-2,0.49) node[circ]{} -- (-2,2.2) to[R=$R_f$] (2,2.2) -- (2,0) node[circ]{};
\draw (A.out) to[short, -o] (3.6,0) node[right]{$V_o$};
\draw (A.+) -- ++(-0.6,0) node[ground]{};
\end{circuitikz}
\end{document}
```

> [!derive]- Solution
> $$V_o=-I_oR_f\left(e^{V_i/V_T}-1\right)=-10^{-9}\left(e^{V_i/0.026}-1\right)$$
>
> | $V_i$ | $V_o$ |
> |---|---|
> | 0.4 V | −4.80 mV |
> | 0.5 V | −0.225 V |
> | 0.6 mV (as printed) | −23.3 pV |
> | 0.6 V (likely intended) | −10.52 V |
>
> Each extra 100 mV multiplies $V_o$ by ≈47: the signal is **expanded**. At 0.6 mV the approximation $e^{V_i/V_T}\gg1$ fails.

## 3(a) · Log-ratio amplifier
Determine the transfer function.

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}
\node[npn, xscale=-1] (Q1) at (2,2) {};
\node[npn, xscale=-1] (Q2) at (5.6,2) {};
\node[op amp] (A1) at (-2,0.6) {};
\node[op amp] (A2) at (9,3.3) {};
\node at (-2.1,0.6) {$A_1$};\node at (9.1,3.3) {$A_2$};
\node[left] at (1.8,2.4) {$Q_1$};\node[left] at (5.4,2.4) {$Q_2$};
\draw (A1.out) to[R, l=$R$] (1.4,0.6) -- (2,0.6) node[circ]{} -- (6.44,0.6);
\draw (Q1.E) -- (2,0.6); \draw (Q2.E) -- (5.6,0.6) node[circ]{};
\draw (2.84,0.6) node[circ]{} to[D] (2.84,2) node[circ]{};
\draw (6.44,0.6) to[D] (6.44,2) node[circ]{};
\node[below] at (4.8,0.6) {$b$};
\draw (A1.+) -- ++(-0.5,0) node[ground]{};
\draw (A1.-) -- (-3.8,1.09) -- (-3.8,3.3) node[circ]{} -- (2,3.3) -- (Q1.C);
\draw (-6.2,3.3) node[left]{$V_{s1}$} to[R, l=$R_1$, o-] (-3.8,3.3);
\draw (Q1.B) -- (3.9,2) node[circ]{} to[R, l_=$R_T$] (3.9,-1.6) node[ground]{};
\node[above right] at (3.9,2) {$V$};
\draw (3.9,2) -- (3.9,6.2) to[R, l=$R_3$] (10.8,6.2) -- (10.8,3.3) node[circ]{};
\draw (-6.2,5) node[left]{$V_{s2}$} to[R, l=$R_2$, o-] (-3.8,5) -- (5.6,5) -- (5.6,3.79) node[circ]{};
\draw (Q2.C) -- (5.6,3.79) -- (A2.-);
\draw (Q2.B) -- (7.2,2) node[circ]{} node[ground]{};
\node[above] at (6.7,2) {$a$};
\draw (A2.+) -- (7.2,2.81) -- (7.2,2);
\draw (A2.out) to[short, -o] (11.8,3.3) node[right]{$V_o$};
\end{circuitikz}
\end{document}
```

> [!derive]- Solution
> $I_{C1}=V_{s1}/R_1$, $I_{C2}=V_{s2}/R_2$, and $V=V_oR_T/(R_3+R_T)$. With $V=V_{BE1}-V_{BE2}=V_T\ln(I_{C1}/I_{C2})$:
> $$V_o=\left(1+\frac{R_3}{R_T}\right)V_T\ln\!\left(\frac{R_2}{R_1}\cdot\frac{V_{s1}}{V_{s2}}\right),\qquad V_{s1},V_{s2}>0$$

## 3(b) · Temperature-compensated log amp

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}
\node[op amp] (A1) at (0,0) {};
\node[op amp, noinv input up] (A2) at (9.5,1.51) {};
\node at (0,0) {$A_1$};\node at (9.6,1.51) {$A_2$};
\draw (A1.-) -- (-2,0.49) node[circ]{};
\draw (-5,0.49) node[left]{$V_s$} to[R, l=$R_i$, o-] (-2,0.49);
\draw (A1.+) -- ++(-0.8,0) node[ground]{};
\draw (-2,0.49) -- (-2,2) to[D, l=$D_1$] (2,2) -- (2,0) node[circ]{};
\draw (A1.out) -- (2,0);
\draw (3.8,2) node[circ]{} to[D, l=$D_2$] (3.8,0) -- (2,0);
\draw (5.4,-1.6) node[ground]{} to[american current source, l_=$I_2$] (5.4,2) node[circ]{};
\draw (3.8,2) -- (A2.+);
\node[above] at (3.8,2) {$V$};
\draw (A2.-) -- (7.9,1.02) node[circ]{} -- (7,1.02) to[R, l=$R_1$] (7,-0.8) to[R, l=$R_T$] (7,-2.6) node[ground]{};
\draw (7.9,1.02) -- (7.9,0.1) to[R, l=$R_f$] (11.2,0.1) -- (11.2,1.51) node[circ]{};
\draw (A2.out) to[short, -o] (12.2,1.51) node[right]{$V_o$};
\end{circuitikz}
\end{document}
```

> [!derive]- Solution
> $A_1$ gives $V_{A1}=-V_T\ln\dfrac{V_s}{R_iI_o}$ and $D_2$ carries $I_2$:
> $$V=V_{A1}+V_T\ln\frac{I_2}{I_o}=V_T\ln\frac{I_2R_i}{V_s}$$
> $A_2$ is non-inverting:
> $$V_o=\left(1+\frac{R_f}{R_1+R_T}\right)V_T\ln\frac{I_2R_i}{V_s}$$

## 3(c) · One-quadrant multiplier / divider

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}
\node[op amp] (AX) at (0,8) {};
\node[op amp] (AY) at (0,4) {};
\node[op amp] (AZ) at (0,0) {};
\node[op amp] (AO) at (8.5,4) {};
\node[npn] (QX) at (2,9.6) {};
\node[npn, xscale=-1] (QY) at (2,5.6) {};
\node[npn] (QZ) at (2,1.6) {};
\node[npn] (QO) at (6,3) {};
\node at (0,8) {$A_x$};
\node at (0,4) {$A_y$};
\node at (0,0) {$A_z$};
\node at (8.6,4) {$A_o$};
\node[right] at (2.7,9.6) {$Q_x$};
\node[left] at (1.4,5.6) {$Q_y$};
\node[right] at (2.7,1.6) {$Q_z$};
\node[left] at (6,3.6) {$Q_o$};
\draw (AX.-) -- (-2,8.49) node[circ]{};
\draw (-5,8.49) node[left]{$V_x$} to[R=$R_x$, o-] (-2,8.49);
\draw (-2,8.49) -- (-2,10.9) -- (2,10.9) -- (QX.C);
\draw (QX.E) -- (2,8) node[circ]{};
\draw (QX.B) -- ++(-0.5,0) node[ground]{};
\draw (AX.out) -- (2,8) -- (3.8,8) -- (3.8,5.6) -- (QY.B);
\draw (AY.-) -- (-2,4.49) node[circ]{};
\draw (-5,4.49) node[left]{$V_y$} to[R=$R_y$, o-] (-2,4.49);
\draw (-2,4.49) -- (-2,6.9) -- (2,6.9) -- (QY.C);
\draw (QY.E) -- (2,4) node[circ]{};
\draw (AY.out) -- (2,4) -- (4.6,4) -- (4.6,1.6) -- (6,1.6) -- (QO.E);
\draw (AZ.-) -- (-2,0.49) node[circ]{};
\draw (-5,0.49) node[left]{$V_z$} to[R=$R_z$, o-] (-2,0.49);
\draw (-2,0.49) -- (-2,2.9) -- (2,2.9) -- (QZ.C);
\draw (QZ.E) -- (2,0) node[circ]{};
\draw (QZ.B) -- ++(-0.5,0) node[ground]{};
\draw (AZ.out) -- (2,0) -- (5,0) -- (5,3) -- (QO.B);
\draw (QO.C) -- (6,4.49) -- (AO.-);
\draw (6.6,4.49) node[circ]{} -- (6.6,6) to[R=$R_o$] (10.5,6) -- (10.5,4) node[circ]{};
\draw (AO.out) to[short, -o] (11.6,4) node[right]{$V_o$};
\draw (AX.+) -- ++(-0.6,0) node[ground]{};
\draw (AY.+) -- ++(-0.6,0) node[ground]{};
\draw (AZ.+) -- ++(-0.6,0) node[ground]{};
\draw (AO.+) -- ++(-0.6,0) node[ground]{};
\end{circuitikz}
\end{document}
```

> [!derive]- Solution
> Three log stages give $V_{Ax}=-V_{BEx}$, $V_{Ay}=-(V_{BEx}+V_{BEy})$, $V_{Az}=-V_{BEz}$. For the output transistor
> $$V_{BEo}=V_{Az}-V_{Ay}=V_{BEx}+V_{BEy}-V_{BEz}\;\Rightarrow\;I_{Co}=\frac{I_{Cx}I_{Cy}}{I_{Cz}}$$
> With matched transistors and $V_o=I_{Co}R_o$:
> $$V_o=\frac{R_oR_z}{R_xR_y}\cdot\frac{V_xV_y}{V_z},\qquad V_x,V_y,V_z>0$$
> Independent of both $V_T$ and $I_o$.

<div class="nav"><a class="internal-link prev" data-href="2.13 Improved Matched Transistor Antilog" href="2.13 Improved Matched Transistor Antilog">← 2.13 Improved Matched Transistor Antilog</a><a class="internal-link home-link" data-href="00 Home" href="00 Home">Home</a><a class="internal-link next" data-href="4 Active Filters" href="4 Active Filters">4 Active Filters →</a></div>
