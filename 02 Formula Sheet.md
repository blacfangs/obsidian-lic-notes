---
cssclasses: [ref]
tags: [lic, formulas, revision]
---
# Formula sheet

## Constants used throughout
$V_T=kT/q\approx25\,\text{mV}$ (300 K) · $V_{BE}\approx0.7\,\text{V}$ · $\beta=200$ in the 741 analysis · $\ln x\approx2.303\log_{10}x$

## Op-amp analysis rules
1. No current into the inputs.
2. $V_+=V_-$ (negative feedback). → [[2.1 Inverting Amplifier#The two golden rules]]

## Current mirrors → [[1.2 Current Mirrors]]
| Mirror | $I_O$ |
|---|---|
| Basic | $\dfrac{I_{REF}}{1+2/\beta}$ |
| Base-current compensated | $\dfrac{I_{REF}}{1+\frac{2}{\beta(\beta+1)}}$ |
| Wilson | $\dfrac{I_{REF}}{\frac{\beta+1}{\beta+2}+\frac1\beta}$ |

## 741 stages
| Stage | Key results | Note |
|---|---|---|
| Tail current | $I=\dfrac{30-1.4}{14\,\text{k}}\approx2.04\,\text{mA}$ | [[1.1 First Stage]] |
| Gain stage | $G_{m2}=9.3\,\text{mS}$, $R_{o2}=76\,\text{k}\Omega$, $A_{v2}\approx-600$ | [[1.3 Second Stage]] |
| Miller | $C_M=C_1(1+\|A_{v2}\|)\approx18\,\text{nF}$, $f_p\approx4\,\text{Hz}$ | [[1.3 Second Stage]] |
| $V_{BE}$ multiplier | $V_{BB}=V_{BE}(1+R_7/R_8)=1.12\,\text{V}$ | [[1.4 Output Stage]] |
| Output stage | $A_{v3}=\dfrac{R_L}{R_L+r_a\parallel r_b}=0.88$, $I_{SC}=V_{BE15}/R_9=24\,\text{mA}$ | [[1.4 Output Stage]] |

## Linear amplifiers
| Circuit | Gain / output |
|---|---|
| Inverting | $-R_f/R_1$ |
| Non-inverting | $1+R_f/R_1$ |
| Follower | $1$ |
| Differentiator | $V_o=-RC\,dV_{in}/dt$ |
| Integrator | $V_o=-\frac1{RC}\int V_{in}\,dt+V_{o,0}$ |
| Differential | $V_o=\dfrac{R_g}{R_2+R_g}\left(1+\dfrac{R_f}{R_1}\right)V_2-\dfrac{R_f}{R_1}V_1$ → $\dfrac{R_f}{R_1}(V_2-V_1)$ |
| Summing | $V_o=-R_f\sum V_k/R_k$ |
| Instrumentation | $\left(1+\dfrac{2R_B}{R_A}\right)\dfrac{R_2}{R_1}$ |

## Log / antilog
| Circuit | Output |
|---|---|
| Diode log | $-nV_T\ln\dfrac{V_s}{RI_s}$ |
| BJT log | $-\eta V_T\ln\dfrac{V_s}{I_oR_1}$ |
| Matched BJT log | $A\,V_T\ln\dfrac{V_{s1}}{V_{s2}}$ |
| Practical log | $-\left(1+\dfrac{R_4}{R_3}\right)V_T\ln\dfrac{R_2V_s}{R_1V_R}$ |
| Antilog | $-R_fI_s\,e^{V_s/nV_T}$ |
| Matched diode antilog | $R_3I_f\,e^{-V_1/\eta V_T}$, $V_1=V_sR_1/(R_1+R_2)$ |
| Matched BJT antilog | $\dfrac{R_1V_R}{R_2}e^{-V_1/\eta V_T}$, $V_1=V_sR_3/(R_3+R_4)$ |
| Log ratio | $\left(1+\dfrac{R_3}{R_T}\right)V_T\ln\dfrac{R_2V_{s1}}{R_1V_{s2}}$ |
| Multiplier / divider | $\dfrac{R_oR_z}{R_xR_y}\cdot\dfrac{V_xV_y}{V_z}$ |

## Regulators → [[5 Voltage Regulators]]
| Quantity | Formula |
|---|---|
| Output | $V_o=V_{ref}(1+R_1/R_2)$ |
| With finite gain | $V_o=\dfrac{A_dV_Z-2V_{BE}}{1+A_d\beta}$ |
| Buck | $V_o=DV_1$ |
| Dissipation, efficiency | $P_D=(V_1-V_o)I_L$, $\eta\approx V_o/V_1$ |
| Stability factor | $S_V=(1+R_1/R_2)\dfrac{r_z}{R_A+r_z}$ |
| Current limit | $I_{lim}\approx0.65/R_{CS}$ |
| Line / load regulation | $\Delta V_o/\Delta V_1$ , $\Delta V_o/\Delta I_L$ |

## Filters → [[4 Active Filters]]
| Quantity | Formula |
|---|---|
| Section | $s^2+(\omega_0/Q)s+\omega_0^2$ |
| Butterworth order | $n\ge\dfrac{\log_{10}[(10^{A_s/10}-1)/(10^{A_p/10}-1)]}{2\log_{10}\Omega_s}$ |
| Sallen–Key, equal parts | $\omega_0=1/RC$, $Q=1/(3-K)$ |
| MFB low-pass d.c. gain | $-R_2/R_1$ |
| State variable | $Q=\tfrac12(1+R_4/R_3)$ |
| Switched capacitor | $R_{eq}=1/f_{clk}C$ |

## Also
| Quantity | Formula |
|---|---|
| Slew limit | $SR\ge2\pi fV_{pk}$ |
| Improved log amp | $-\left(1+\frac{R_3}{R_T+R_4}\right)\frac{kT}{q}\ln\frac{V_sR_5}{R_1V_Z}$ |
