# Traffic Assignment Games

- **Prerequisites**: **Routing Games**, **Nash Equilibrium**, **Wardrop Equilibrium**
- **Related Notes**: **Congestion Pricing** | **Braess Paradox** | **Origin-Destination (OD) Matrix**
- **Interview priority**: Medium (Urban Planning / Logistics / Optimization)
- **Tagged Companies**: Waze, Google Maps, Uber, FedEx, City Governments
- **Last updated**: 24-12-2025

---

## Overview

**Traffic Assignment** is the process of allocating trip demands (from an Origin-Destination matrix) to specific routes in a transportation network. In game theory, this is analyzed as a **Non-Atomic Congestion Game** where individual drivers choose paths to minimize their own travel time.

It is the final stage of the classic "Four-Step Model" in transportation planning, and it is used to predict how traffic will flow once a new bridge is built or a lane is closed.

## Core Principles

The theory revolves around **Wardrop's First Principle of Equilibrium**:
> "The journey times in all routes actually used are equal and less than those which would be experienced by a single vehicle on any unused route."

This is simply the application of **Nash Equilibrium** to a continuous flow of traffic.

## Key Mathematical Concept: Link Cost Functions

The delay on any road segment is modeled using a **Link Performance Function**. The most common is the **BPR (Bureau of Public Roads)** function:
$$t(x) = t_0 \left[ 1 + \alpha \left( \frac{x}{C} \right)^\beta \right]$$
Where:
- $t(0)$ is the free-flow travel time.
- $x$ is the current traffic flow.
- $C$ is the capacity of the road.
- $\alpha, \beta$ are parameters (typically 0.15 and 4).

## System Optimum vs. User Equilibrium

- **User Equilibrium (UE)**: Every driver is selfish. Reached naturally.
- **System Optimum (SO)**: A central controller decides the paths to minimize **Total Travel Time**.
- **The Gap**: The difference between these two is the **Price of Anarchy**.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
