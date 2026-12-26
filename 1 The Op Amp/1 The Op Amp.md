---
cssclasses: [ch1]
tags: [lic, op-amp, chapter]
aliases: [The op amp, Op amp, 741]
---
# 1 · The Op Amp

> [!abstract] In this chapter
> What an op amp is, how the **LM741** is built inside (input stage → gain stage → output stage), the current mirrors that bias it, and how far the real device is from the ideal one.

> [!info] Major references
> Online lessons · Wikipedia · Texas Instruments *Op Amps For Everyone* handbook

## Symbol

An op amp has two inputs, one output and two supply pins.

```tikz
\usepackage{circuitikz}
\begin{document}
\begin{circuitikz}
\node[op amp] (A) at (0,0) {};
\draw (A.-) -- ++(-1.6,0) coordinate(i1) node[left]{$V_-$};
\draw (A.+) -- ++(-1.6,0) coordinate(i2) node[left]{$V_+$};
\node[above, font=\footnotesize] at ([xshift=-0.8cm]A.-) {Inverting};
\node[below, font=\footnotesize] at ([xshift=-0.8cm]A.+) {Non-inverting};
\draw (A.up) -- ++(0,0.6) node[above]{$+V_S$};
\draw (A.down) -- ++(0,-0.6) node[below]{$-V_S$};
\draw (A.out) to[short, -o] ++(1.4,0) node[right]{$V_{out}$};
\node[above, font=\footnotesize] at ([xshift=0.7cm]A.out) {Output};
\end{circuitikz}
\end{document}
```

| Pin | Name | Role |
|---|---|---|
| $V_-$ | Inverting input | Output moves *opposite* to this input |
| $V_+$ | Non-inverting input | Output moves *with* this input |
| $V_{out}$ | Output | Low impedance |
| $\pm V_S$ | Supply rails | Limit the output swing |

## The 741 inside

![[741-schematic.svg|900]]
*Internal schematic of the LM741 (your original figure, kept as vector art).*

> [!tip] You may be required to memorise this circuit 😄
> Don't memorise the wires — memorise the **blocks** and what each does:

```tikz
\usetikzlibrary{arrows.meta}
\begin{document}
\begin{tikzpicture}[font=\small,
 blk/.style={draw, rounded corners=4pt, thick, minimum width=3.1cm, minimum height=1.7cm, align=center, fill=#1},
 arr/.style={-{Latex[length=2.6mm]}, thick}]
\node[blk=blue!10] (in) at (0,0) {\textbf{Input stage}\\diff. pair $Q_1$--$Q_4$\\load $Q_5$--$Q_7$};
\node[blk=teal!15] (gain) at (4.8,0) {\textbf{Gain stage}\\$Q_{16}$, $Q_{17}$, load $Q_{13}$\\$C_1$ = 30\,pF (Miller)};
\node[blk=orange!15] (out) at (9.6,0) {\textbf{Output stage}\\$Q_{14}$, $Q_{20}$\\$Q_{18}$, $Q_{15}$};
\node[blk=gray!15, minimum width=10cm, minimum height=1.1cm] (bias) at (4.8,-2.8) {\textbf{Bias network}\\$Q_8$--$Q_{13}$, $R_4$, $R_5$};
\draw[arr] (-2.8,0.45) node[left]{$V_+$} -- (-1.55,0.45);
\draw[arr] (-2.8,-0.45) node[left]{$V_-$} -- (-1.55,-0.45);
\draw[arr] (in) -- node[above]{$A_1$} (gain);
\draw[arr] (gain) -- node[above]{$A_2$} (out);
\draw[arr] (out) -- node[above]{$A_3\approx 1$} (12.4,0) node[right]{$V_{out}$};
\draw[arr] (in |- bias.north) -- (in);
\draw[arr] (gain |- bias.north) -- (gain);
\draw[arr] (out |- bias.north) -- (out);
\end{tikzpicture}
\end{document}
```

| Block | Transistors | Job | Where |
|---|---|---|---|
| Input stage | $Q_1$–$Q_4$ with active load $Q_5$–$Q_7$ ($R_1,R_2,R_3$) | Differential amplification, high $R_{in}$ | [[1.1 First Stage]] |
| Bias network | $Q_8$–$Q_{13}$, $R_4$, $R_5$ | Current mirrors set every stage current | [[1.2 Current Mirrors]] |
| Gain stage | $Q_{16}$, $Q_{17}$, load $Q_{13}$, $C_1$ | Most of the voltage gain + Miller compensation | [[1.3 Second Stage]] |
| Output stage | $Q_{14}$, $Q_{20}$, $Q_{18}$, $Q_{15}$, $R_7$–$R_{10}$ | Class-AB, low $R_{out}$, current limit | [[1.4 Output Stage]] |
| Protection | $Q_{22}$ | Input-overdrive protection (not analysed in these notes) | — |

## Sections

- [[1.1 First Stage]] — simplified input stage and its tail current
- [[1.2 Current Mirrors]] — basic, base-current-compensated, Wilson
- [[1.3 Second Stage]] — bias, gain, Miller pole
- [[1.4 Output Stage]] — class-AB, $V_{BE}$ multiplier, limits
- [[1.5 Applications]]
- [[1.6 Ideal vs Real Op Amp]] — plus the 741 pinout
- [[1.7 Slew Rate]]

<div class="nav"><a class="internal-link prev" data-href="00 Home" href="00 Home">← 00 Home</a><a class="internal-link home-link" data-href="00 Home" href="00 Home">Home</a><a class="internal-link next" data-href="1.1 First Stage" href="1.1 First Stage">1.1 First Stage →</a></div>
