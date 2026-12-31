<picture>
  <source media="(max-width: 600px)" srcset="assets/readme/hero-narrow.svg">
  <img src="assets/readme/hero-wide.svg" width="100%" alt="Linear Integrated Circuits study notes, with computed fourth-order Butterworth and Chebyshev filter responses.">
</picture>

<div align="center">

# Linear Integrated Circuits

*LIC notes 4.1, v1: an Obsidian vault of derivations, circuits and worked problems*

<img src="https://img.shields.io/badge/vault-Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white" alt="vault: Obsidian"> <img src="https://img.shields.io/badge/circuits-TikZJax-232020?style=flat-square" alt="circuits: TikZJax"> <img src="https://img.shields.io/badge/subject-analog%20electronics-1D4E89?style=flat-square" alt="subject: analog electronics">

</div>

Start at **[Home](00%20Home.md)**, the **[course outline](01%20Course%20Outline.md)** or the **[formula sheet](02%20Formula%20Sheet.md)**.

## The chapters

<table>
<tr><th align="left">Chapter</th><th align="left">Read</th></tr>
<tr><td valign="top"><b>1. The op amp</b></td><td>

[Overview](1%20The%20Op%20Amp/1%20The%20Op%20Amp.md) · [First stage](1%20The%20Op%20Amp/1.1%20First%20Stage.md) · [Current mirrors](1%20The%20Op%20Amp/1.2%20Current%20Mirrors.md) · [Second stage](1%20The%20Op%20Amp/1.3%20Second%20Stage.md) · [Output stage](1%20The%20Op%20Amp/1.4%20Output%20Stage.md) · [Applications](1%20The%20Op%20Amp/1.5%20Applications.md) · [Ideal and real](1%20The%20Op%20Amp/1.6%20Ideal%20vs%20Real%20Op%20Amp.md) · [Slew rate](1%20The%20Op%20Amp/1.7%20Slew%20Rate.md)

</td></tr>
<tr><td valign="top"><b>2. Linear and non-linear amplifiers</b></td><td>

[Overview](2%20Linear%20and%20Non-linear%20Amplifiers/2%20Linear%20and%20Non-linear%20Amplifiers.md) · [Inverting](2%20Linear%20and%20Non-linear%20Amplifiers/2.1%20Inverting%20Amplifier.md) · [Non-inverting](2%20Linear%20and%20Non-linear%20Amplifiers/2.2%20Non-inverting%20Amplifier.md) · [Follower](2%20Linear%20and%20Non-linear%20Amplifiers/2.3%20Voltage%20Follower.md) · [Differentiator](2%20Linear%20and%20Non-linear%20Amplifiers/2.4%20Differentiator.md) · [Integrator](2%20Linear%20and%20Non-linear%20Amplifiers/2.5%20Integrator.md) · [Differential](2%20Linear%20and%20Non-linear%20Amplifiers/2.6%20Differential%20Amplifier.md) · [Summing](2%20Linear%20and%20Non-linear%20Amplifiers/2.7%20Summing%20Amplifier.md) · [Instrumentation](2%20Linear%20and%20Non-linear%20Amplifiers/2.10%20Instrumentation%20Amplifier.md) · [Logarithmic](2%20Linear%20and%20Non-linear%20Amplifiers/2.8%20Logarithmic%20Amplifier.md) · [Antilog](2%20Linear%20and%20Non-linear%20Amplifiers/2.11%20Antilog%20Amplifier.md)

</td></tr>
<tr><td valign="top"><b>4. Active filters</b></td><td>

[Overview](4%20Active%20Filters/4%20Active%20Filters.md) · [Butterworth and Chebyshev](4%20Active%20Filters/4.1%20Butterworth%20and%20Chebyshev.md) · [Low-pass](4%20Active%20Filters/4.2%20First%20and%20Second-Order%20Low-Pass.md) · [Sallen-Key](4%20Active%20Filters/4.3.1%20Sallen-Key.md) · [Multiple feedback](4%20Active%20Filters/4.3.2%20Multiple%20Feedback.md) · [State variable](4%20Active%20Filters/4.4%20State-Variable%20Filter.md) · [High-pass and band-pass](4%20Active%20Filters/4.5%20High-Pass%20and%20Band-Pass.md) · [Switched capacitor](4%20Active%20Filters/4.6%20Switched-Capacitor%20Filters.md) · [Choosing](4%20Active%20Filters/4.7%20Choosing%20a%20Filter.md)

</td></tr>
<tr><td valign="top"><b>5. Voltage regulators</b></td><td>

[Overview](5%20Voltage%20Regulators/5%20Voltage%20Regulators.md) · [Reference, sampling, error amplifier](5%20Voltage%20Regulators/5.1%20Reference%2C%20Sampling%20and%20Error%20Amplifier.md) · [Series, shunt, switching](5%20Voltage%20Regulators/5.2%20Series%2C%20Shunt%20and%20Switching%20Control.md) · [Practical series regulator](5%20Voltage%20Regulators/5.3%20Practical%20Series%20Regulator.md)

</td></tr>
<tr><td valign="top"><b>Problem sets</b></td><td>

[1: Log and antilog](Problem%20Sets/Problem%20Set%201%20-%20Log%20and%20Antilog.md) · [2: Regulators](Problem%20Sets/Problem%20Set%202%20-%20Regulators.md)

</td></tr>
</table>

## Signal path of the 741

```mermaid
flowchart LR
    IN(["V+ , V−"]) --> A["Differential<br/>input stage"]
    A --> B["Gain stage<br/>+ Miller C1"]
    B --> C["Class-AB<br/>output"]
    C --> OUT(["Vout"])
    BIAS[("Current mirrors")] -.-> A
    BIAS -.-> B
    BIAS -.-> C
    OUT -. feedback .-> IN
```

| Input tail current | Reference current | Second-stage gain | Dominant pole | Output gain | Short-circuit limit |
|:--:|:--:|:--:|:--:|:--:|:--:|
| 2.04 mA | 0.733 mA | −600 | 4 Hz | 0.88 | 24 mA |

## Three results to keep

$$A_{inv} = -\frac{R_f}{R_1} \qquad A_{noninv} = 1 + \frac{R_f}{R_1} \qquad A_{inst} = \left(1 + \frac{2R_B}{R_A}\right)\frac{R_2}{R_1}$$

## Open the vault

```sh
git clone https://github.com/blacfangs/obsidian-lic-notes.git
```

1. Open the cloned folder as a vault in Obsidian.
2. Go to **Settings → Community plugins** and turn community plugins on. The **TikZJax** plugin is included; make sure it is enabled.
3. Open **00 Home**. Circuits render the first time you view a note.

The notes use Obsidian links, callouts and TikZ circuits, so they look best in Obsidian rather than on GitHub. More in [About this vault](03%20About%20this%20vault.md).

## Coverage

> [!NOTE]
> **Wave generation and shaping circuits** is not covered yet. It may be added later, depending on the lecturer. Filters and slew rate were not taught in class but are included: they were set as self-study, with the TI handbook given as a source.

The [course outline](01%20Course%20Outline.md) marks which topics have notes and which are still to come.
   
