# Price of Anarchy

- **Prerequisites**: `Nash Equilibrium`, `Congestion Games`
- **Related Notes**: `Price of Stability` | `Braess Paradox` | `Efficiency`
- **Interview priority**: High (Distributed Systems/Infra)
- **Tagged Companies**: Google (Network infra), Uber (Dispatch), Cloudflare
- **Last updated**: 24-12-2025

---

## Overview

The **Price of Anarchy (PoA)** is a measure of how the efficiency of a system degrades due to the selfish behavior of its agents. It is the ratio between the worst-case social cost in a **Nash Equilibrium** (where everyone acts selfishly) and the social cost in an **Optimal Centralized Solution** (where a "benevolent dictator" directs everyone's actions to minimize total cost).

$PoA = \frac{\text{Cost of Worst Nash Equilibrium}}{\text{Cost of Social Optimum}}$

## Core Intuition

In a perfect world, everyone would coordinate to achieve the best outcome for the group. In the real world, people choose what's best for *them*. 
- If $PoA = 1$, the selfish outcome is perfectly efficient.
- If $PoA = 2$, the selfish behavior makes the system **twice as expensive** (or slow) as it could be.

The goal of many system designers is to design mechanisms (like taxes or tolls) that bring the $PoA$ as close to 1 as possible.

## Key Result: The 4/3 Rule

In a routing network with **linear latency functions** (e.g., delay = $x$), the Price of Anarchy is exactly **4/3**. This means that no matter how complex the road network is, selfish driving can never make things more than 33% worse than a perfect controller would. 

However, if the latency functions are highly non-linear (e.g., delay = $x^{10}$), the PoA can be much higher, leading to massive total waste.

## Price of Anarchy vs. Price of Stability

- **Price of Anarchy**: Compares the *worst* Nash Equilibrium to the optimum. It assumes agents are both selfish and unlucky.
- **Price of Stability (PoS)**: Compares the *best* Nash Equilibrium to the optimum. It assumes that if there are multiple stable states, the agents can be nudged into the most efficient one.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
