# Evolutionarily Stable Strategies

- **Prerequisites**: `Evolutionary Games`, `Mixed Strategy Equilibrium`
- **Related Notes**: `Nash Equilibrium` | `Hawk-Dove Game` | `Mutations`
- **Interview priority**: High (Game Design / AI Research)
- **Tagged Companies**: DeepMind, OpenAI, EA Sports
- **Last updated**: 24-12-2025

---

## Overview

An **Evolutionarily Stable Strategy (ESS)** is a strategy which, if adopted by a population in a given environment, is impenetrable, meaning that it cannot be invaded by any alternative strategy that is initially rare.

While every **ESS** is a **Nash Equilibrium**, not every Nash Equilibrium is an ESS. An ESS must be stronger: it must be a best response to itself AND it must be better at handling rare "mutant" invaders than those mutants are at handling themselves or the original population.

## Formal Definition

A strategy $S$ is an **ESS** if for every possible "invading" strategy $m$:
1.  **Condition 1 (Nash)**: $u(S, S) \geq u(m, S)$
2.  **Condition 2 (Stability)**: If $u(S, S) = u(m, S)$, then $u(S, m) > u(m, m)$

## Core Intuition: The Resistance Test

Imagine a forest where every bird has a strategy "Be Peaceful."
- A "Mutant" bird arrives with the strategy "Be Aggressive."
- Does the "Aggressive" bird do better than the "Peaceful" birds?
- If yes, the mutant will reproduce more, and soon the forest will be full of aggressive birds. "Peaceful" was not an ESS.
- If no, the mutant will die off without offspring. "Peaceful" is stable.

## ESS vs. Nash

- **Nash Equilibrium**: "No one wants to change their mind."
- **ESS**: "No one wants to change their mind, **and** no small group of crazy people can mess up the system."

ESS is a "Refinement" of Nash. It specifically filters out Nash equilibria that are "Weak"—where a small perturbation leads the whole system to collapse.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
