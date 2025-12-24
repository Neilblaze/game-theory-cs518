# Dynamic Games

- **Prerequisites**: **Sequential Games**, **Nash Equilibrium**
- **Related Notes**: **Stochastic Games** | **Repeated Games** | **State Space**
- **Interview priority**: High (ML/Robotics context)
- **Tagged Companies**: Google DeepMind, Tesla, OpenAI, Citadel
- **Last updated**: 24-12-2025

---

## Overview

A **Dynamic Game** is any game that unfolds over time. While sequential games focus on a single sequence of moves, "Dynamic Games" usually refers to more complex systems where:
1.  **State Matters**: The actions taken today change the "environment" (state) for tomorrow.
2.  **Long Horizons**: The game might go on forever or for a very large number of steps.
3.  **Path Dependence**: Current options are limited by previous choices.

## Types of Dynamic Games

1.  **Multi-Stage Games**: Players act, then see the results, then act again. Each stage is like a new mini-game.
2.  **Stochastic Games**: The environment changes randomly based on actions (e.g., a robot navigating a room where the floor might be slippery).
3.  **Differential Games**: Games where the state changes continuously (e.g., two drones in a dogfight described by physics equations).

## Core Concepts

### 1. Markov Property
Many dynamic games are **Markovian**. This means that to decide your next move, you only need to know the **current state**, not the entire history of how you got there. This simplifies things immensely for AI training (**MARL**).

### 2. Time-Consistency
A strategy is time-consistent if, when tomorrow comes, you still want to follow the plan you made today. In dynamic games, players often struggle with **Time-Inconsistency** (e.g., a "New Year's Resolution" where your Friday-Self disagrees with your Monday-Self).

### 3. Feedback Strategy
In dynamic games, a strategy is a "Policy"—a rule that tells you what to do for *any* possible state you might find yourself in.

## Solving Dynamic Games

- **Backward Induction**: Used for finite games.
- **Bellman Equation**: Used for infinite or very long games. It breaks the value of a strategy into "Today's Payoff" + "Discounted Future Payoff."
- **Reinforcement Learning**: How computers "learn" dynamic games by playing them millions of times and updating their policies.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
