# Congestion Games

- **Prerequisites**: **Nash Equilibrium**, **Potential Games**
- **Related Notes**: **Routing Games** | **Braess Paradox** | **Price of Anarchy**
- **Interview priority**: High (Systems/Ops roles)
- **Tagged Companies**: Google Maps, Uber, Cloudflare, Akamai
- **Last updated**: 24-12-2025

---

## Overview

A **Congestion Game** is a game where multiple players compete for a set of shared resources. The key feature is that the **cost** (or delay) of using a resource increases as more players choose it.

This models everything from traffic jams on highways to server latency in a data center.

## Main Characteristics

1.  **Shared Resources**: A finite set of resources (e.g., road segments, CPU cores).
2.  **Strategies**: Each player chooses a subset of resources (e.g., a specific path from A to B).
3.  **Congestion Cost**: For each resource, there is a function $c(n)$ that describes the cost based on the number of users $n$. Usually, $c(n)$ is non-decreasing.
4.  **Total Cost**: A player's total cost is the sum of the costs of all resources in their chosen subset.

## Potential Games

A remarkable property of congestion games is that they are all **Potential Games**.
- This means there exists a single global function (The **Potential Function**) such that whenever any player improves their own payoff by switching strategies, the potential function also improves.
- **Consequence**: Every congestion game is guaranteed to have at least one **Pure Strategy Nash Equilibrium**. You can find it by just letting players "selfishly optimize" until no one can move.

## Efficiency: The Price of Anarchy

In a congestion game, the Nash Equilibrium (where everyone is selfish) is rarely the **Social Optimum** (where total travel time is minimized).
- **Price of Anarchy (PoA)**: The ratio between the total cost of the "Selfish" outcome and the "Ideal" centralized outcome.
- For many simple routing games, the PoA is **4/3** (the selfish outcome is ~33% worse than the ideal).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
