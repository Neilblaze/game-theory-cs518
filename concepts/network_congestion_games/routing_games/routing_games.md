# Routing Games

- **Prerequisites**: `Congestion Games`, `Nash Equilibrium`
- **Related Notes**: `Wardrop Equilibrium` | `Price of Anarchy` | `Potential Games`
- **Interview priority**: High (Network Engineering / Logistics)
- **Tagged Companies**: Google Maps, Waze, Uber, FedEx, Akamai
- **Last updated**: 24-12-2025

---

## Overview

A **Routing Game** is a mathematical model for traffic flow in a network. It is a specific type of **Congestion Game** where a large population of agents (e.g., drivers or data packets) must choose a path from a source to a destination.

The central question in routing games is how "Selfish Routing" (each driver picking the fastest path for themselves) compares to "Socially Optimal Routing" (an traffic controller directing everyone to minimize total travel time).

## Atomic vs. Non-Atomic Games

1.  **Atomic Routing Games**: Each player is a "big" entity (e.g., a shipping company with 50 trucks) whose choices significantly impact the congestion on a link.
2.  **Non-Atomic Routing Games**: There are infinitely many "tiny" players (e.g., individual drivers). One driver's choice has an infinitesimal effect on the total congestion. This leads to the concept of the **Wardrop Equilibrium**.

## Wardrop's Principles (1952)

John Glen Wardrop defined two ways a network can be in equilibrium:
- **First Principle (User Equilibrium)**: The journey times on all the paths actually used are equal, and less than those which would be experienced by a single vehicle on any unused path. (This is exactly the **Nash Equilibrium**).
- **Second Principle (System Optimum)**: The average journey time is a minimum. (This is the **Social Optimum**).

## Existence of Equilibrium

Routing games are **Potential Games**. This means:
- A unique Nash Equilibrium (in terms of edge flows) always exists.
- The equilibrium can be found by solving a convex optimization problem.
- Greedy dynamics (drivers switching to faster paths) will always eventually converge to the equilibrium.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
