---
cssclasses: [ch4]
tags: [lic, filters, chapter]
---
# 4 · Active filters

> [!abstract] Big idea
> A filter passes some frequencies and attenuates others. Active filters use R, C and op amps: no inductors, gain available, and stages cascade without loading. Limits: op-amp bandwidth, noise and supply rails.

## The language

With $s=j\omega$, a filter is $H(s)=V_o/V_i$. A specification gives a passband edge $\omega_p$ with maximum loss $A_p$ and a stopband edge $\omega_s$ with minimum loss $A_s$. Every second-order section has the denominator

$$D(s)=s^2+\frac{\omega_0}{Q}s+\omega_0^2$$

and the **numerator decides the type**:

| Low-pass | High-pass | Band-pass | Notch |
|---|---|---|---|
| $K\omega_0^2/D$ | $Ks^2/D$ | $K(\omega_0/Q)s/D$ | $K(s^2+\omega_0^2)/D$ |

$\omega_0$ is the distance of the poles from the origin; $Q$ says how close they are to the $j\omega$ axis.

```tikz
\usepackage{pgfplots}
\pgfplotsset{compat=1.16}
\begin{document}
\begin{tikzpicture}
\begin{semilogxaxis}[width=12cm, height=7cm, grid=both, ymin=-40, ymax=18, xlabel={$\omega/\omega_0$}, ylabel={gain (dB)}, domain=0.1:10, samples=250, legend pos=south west, title={Second-order low-pass: what $Q$ does}]
\addplot[thick, gray] {-10*log10((1-x^2)^2+(x/0.5)^2)};
\addplot[very thick, blue!70!black] {-10*log10((1-x^2)^2+(x/0.7071)^2)};
\addplot[thick, teal] {-10*log10((1-x^2)^2+(x/1.3066)^2)};
\addplot[thick, red!75!black] {-10*log10((1-x^2)^2+(x/5)^2)};
\legend{$Q=0.5$, $Q=0.707$, $Q=1.31$, $Q=5$}
\end{semilogxaxis}
\end{tikzpicture}
\end{document}
```

> [!formula] Peak (low-pass, only if $Q>1/\sqrt2$)
> $$x_{pk}=\sqrt{1-\frac{1}{2Q^2}},\qquad |H|_{pk}=\frac{|K|Q}{\sqrt{1-1/4Q^2}}$$
> where $x=\omega/\omega_0$.

## Route through the chapter
[[4.1 Butterworth and Chebyshev]] → [[4.2 First and Second-Order Low-Pass]] → [[4.3.1 Sallen-Key]] → [[4.3.2 Multiple Feedback]] → [[4.4 State-Variable Filter]] → [[4.5 High-Pass and Band-Pass]] → [[4.6 Switched-Capacitor Filters]] → [[4.7 Choosing a Filter]]

<div class="nav"><a class="internal-link prev" data-href="Problem Set 1 - Log and Antilog" href="Problem Set 1 - Log and Antilog">← Problem Set 1 - Log and Antilog</a><a class="internal-link home-link" data-href="00 Home" href="00 Home">Home</a><a class="internal-link next" data-href="4.1 Butterworth and Chebyshev" href="4.1 Butterworth and Chebyshev">4.1 Butterworth and Chebyshev →</a></div>
