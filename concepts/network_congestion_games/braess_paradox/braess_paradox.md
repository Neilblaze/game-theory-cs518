# Braess's Paradox

- **Prerequisites**: `Congestion Games`, `Nash Equilibrium`
- **Related Notes**: `Price of Anarchy` | `Routing Games` | `Network Design`
- **Interview priority**: High (Logical thinking / Systems)
- **Tagged Companies**: Google (Maps), Uber, Cisco
- **Last updated**: 24-12-2025

---

## Overview

**Braess's Paradox** is a counter-intuitive observation that adding a new road to a traffic network can actually **increase** the total travel time for everyone. 

This happens because the new road creates a "Shortest Path" that attracts so many selfish drivers that it becomes a bottleneck, making the overall network state worse than it was without the extra capacity.

## The Logic of the Paradox

In a standard road network, drivers choose the path that is best for *them* (Nash Equilibrium). 
1.  Initially, the traffic is split between two independent paths.
2.  A new "Shortcut" is built connecting the two paths.
3.  Every driver sees the shortcut as a way to save time and switches to it.
4.  The shortcut and the connected segments become so congested that the new travel time is higher than the original time on the two independent paths.
5.  **Critically**, no driver can improve their time by switching back *alone*, so everyone stays stuck in the slower traffic.

## Core Intuition: The Prisoner's Dilemma of the Road

Braess's Paradox is essentially a spatial version of the **Prisoner's Dilemma**. 
- Coordination (using the original paths) would be better for everyone.
- But for any individual driver, "Taking the shortcut" is a dominant or better strategy given what everyone else is doing.
- Selfishness leads to a socially inferior outcome.

## Real-World Examples

*   **Seoul, South Korea**: In 2003, a 6-lane highway (Cheonggyecheon) was removed and replaced with a park. Traffic flow actually **improved** because the removal broke a Braess-style bottleneck.
*   **New York City**: In 1990, 42nd Street was closed for Earth Day. Planners expected a gridlock, but traffic actually flowed more smoothly in the surrounding areas.
*   **Stuttgart, Germany**: After adding several new roads to improve traffic, the situation got worse until one of the new roads was closed again.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
