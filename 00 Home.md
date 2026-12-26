---
tags: [lic, index]
cssclasses: [home]
---
<div class="hero">
<div class="kicker">From the online lessons</div>
<div class="title">LIC</div>
<div class="sub">Linear Integrated Circuits: inside the op amp, and everything you can build with it</div>
</div>

<div class="cards">
<a class="internal-link card c1" data-href="1 The Op Amp" href="1 The Op Amp"><span class="num">01</span><span class="name">The Op Amp</span><span class="desc">741 internals · current mirrors · gain and output stages</span></a>
<a class="internal-link card c2" data-href="2 Linear and Non-linear Amplifiers" href="2 Linear and Non-linear Amplifiers"><span class="num">02</span><span class="name">Linear amplifiers</span><span class="desc">inverting to instrumentation, from two golden rules</span></a>
<a class="internal-link card c3" data-href="2.8 Logarithmic Amplifier" href="2.8 Logarithmic Amplifier"><span class="num">02</span><span class="name">Log &amp; antilog</span><span class="desc">logs, antilogs and the fight against temperature</span></a>
<a class="internal-link card c4" data-href="4 Active Filters" href="4 Active Filters"><span class="num">04</span><span class="name">Active filters</span><span class="desc">Butterworth, Chebyshev, Sallen–Key, MFB, switched capacitor</span></a>
<a class="internal-link card c5" data-href="5 Voltage Regulators" href="5 Voltage Regulators"><span class="num">05</span><span class="name">Regulators</span><span class="desc">reference · sample · compare · correct</span></a>
<a class="internal-link card cp" data-href="Problem Set 1 - Log and Antilog" href="Problem Set 1 - Log and Antilog"><span class="num">PS1</span><span class="name">Log &amp; antilog problems</span><span class="desc">worked solutions, hidden until you ask</span></a>
<a class="internal-link card cp" data-href="Problem Set 2 - Regulators" href="Problem Set 2 - Regulators"><span class="num">PS2</span><span class="name">Regulator problems</span><span class="desc">output, efficiency, stability, protection</span></a>
</div>

## Pick your question

| I need to… | Go to |
|---|---|
| know how fast a 741 can swing | [[1.7 Slew Rate]] |
| build a log amp that ignores temperature | [[2.9 Improved Log Amp]] |
| choose a filter | [[4.7 Choosing a Filter]] |
| design a regulator | [[5.3 Practical Series Regulator]] |

## Numbers worth knowing

<div class="stats">
<div><b>2.04 mA</b><span>input tail current</span></div>
<div><b>0.733 mA</b><span>741 reference current</span></div>
<div><b>−600</b><span>second-stage gain</span></div>
<div><b>4 Hz</b><span>dominant pole</span></div>
<div><b>0.88</b><span>output-stage gain</span></div>
<div><b>24 mA</b><span>short-circuit limit</span></div>
</div>

## Signal path of the 741

```mermaid
flowchart LR
    IN([V+ , V−]) --> A[Differential<br/>input stage]
    A --> B[Gain stage<br/>+ Miller C1]
    B --> C[Class-AB<br/>output]
    C --> OUT([Vout])
    BIAS[(Current mirrors)] -.-> A
    BIAS -.-> B
    BIAS -.-> C
    OUT -. feedback .-> IN
```

## Revision desk

| Open | For |
|---|---|
| [[02 Formula Sheet]] | every result on one page |
| [[Op Amp Map.canvas\|Op Amp Map]] | how the topics connect |
| [[01 Course Outline]] | what's covered and what isn't yet |
| [[03 About this vault]] | setup and change log |

## Can you…

- [ ] sketch the 741 block diagram and say what each block does?
- [ ] derive all three current-mirror errors?
- [ ] derive inverting, non-inverting and differential gain from the two golden rules?
- [ ] derive the log and antilog amps from Shockley's equation?
- [ ] explain how $R_T$ cancels the temperature drift?
- [ ] design a series regulator with current limiting?
