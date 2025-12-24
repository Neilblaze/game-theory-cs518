# Evolutionary Game Theory

- **Prerequisites**: **Nash Equilibrium**, **Calculus (Dynamics)**
- **Related Notes**: **ESS** | **Hawk-Dove** | **Replicator Dynamics**
- **Interview priority**: Medium (Unless in Biology or HFT)
- **Tagged Companies**: Hedge Funds, Research Labs
- **Last updated**: 24-12-2025

---

## Overview

**Evolutionary Game Theory (EGT)** applies game theory to populations of players who don't necessarily "choose" their strategies. Instead, strategies are **Inherited** or **Imitated**.
- **The Payoff** = **Fitness** (Survival and Reproduction).
- **The Mechanism** = **Natural Selection**.
- **Key realization**: Success is **frequency-dependent**. A strategy that is great when rare might be terrible when everyone is doing it.

## Evolutionary Stable Strategy (ESS)

An **ESS** is a strategy that, if adopted by most members of a population, cannot be "invaded" by a small group of mutant strategists.
- **Math Condition**: Strategy $S$ is an ESS if, for any mutant strategy $M$:
    1.  $E(S, S) > E(M, S)$ (S is a best response to itself).
    2.  If $E(S, S) = E(M, S)$, then $E(S, M) > E(M, M)$ (S is better against the mutant than the mutant is against itself).

Every ESS is a Nash Equilibrium, but **not every Nash Equilibrium is an ESS.** An ESS is more "robust" to chaos.

## Replicator Dynamics

This is the mathematical model for how strategy frequencies change over time.
$$\frac{dx_i}{dt} = x_i [f_i(x) - \phi(x)]$$
- $x_i$: Frequency of strategy $i$.
- $f_i(x)$: Fitness of strategy $i$.
- $\phi(x)$: Average fitness of the whole population.

**Intuition**: If your strategy is performing better than average, your population share grows. If it's worse than average, it shrinks.

## Classic Example: Hawk-Dove

In a population of birds:
- **Hawks (H)**: Always fight for food. Cost of injury $C$, Value of food $V$.
- **Doves (D)**: Always share or run away. Never get injured.
- **Results**:
    - If $V > C$: Pure Hawk is the ESS.
    - If $C > V$: A mix of Hawks and Doves is the ESS. The population reaches an equilibrium where the "Aggression" and "Cooperation" balance out.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
