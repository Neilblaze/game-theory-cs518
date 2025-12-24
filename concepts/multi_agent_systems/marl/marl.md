# Multi-Agent Reinforcement Learning (MARL)

- **Prerequisites**: `Reinforcement Learning`, `Markov Games`, `Nash Equilibrium`
- **Related Notes**: `Learning in Games` | `Self-Play` | `CFR`
- **Interview priority**: High (AI/Robotics roles)
- **Tagged Companies**: DeepMind, OpenAI, Tesla (Autopilot), Waymo
- **Last updated**: 24-12-2025

---

## Overview

**Multi-Agent Reinforcement Learning (MARL)** is the intersection of Reinforcement Learning and Game Theory. In standard RL, an agent learns to solve a static environment (like a maze). In MARL, the environment contains other adaptive agents. 

This creates a "Moving Target" problem: as Agent A learns, Agent B's environment changes, forcing Agent B to adapt, which in turn changes Agent A's environment again.

## Key Challenges

1.  **Non-Stationarity**: Standard RL assumptions (Markov property) break down because the reward for an action depends on the ever-changing strategies of others.
2.  **Scalability**: The state-action space grows exponentially with the number of agents (The Curse of Dimensionality).
3.  **Credit Assignment**: In a team game (e.g., Dota 2), if the team wins, how do you know which of the 5 players actually contributed to the win?

## Core MARL Frameworks

### 1. Centralized Training, Decentralized Execution (CTDE)
Agents are trained using a shared "Global Critic" that sees everything, but when they actually play, they only have access to their own local observations. This is the current standard for complex MARL tasks.

### 2. Independent Learners (IQL)
Every agent treats everyone else as part of the "noise" in the environment. It is simple but often fails to converge to an equilibrium because it ignores the strategic nature of the other agents.

### 3. Self-Play
An agent learns by playing against past versions of itself. This was the key to **AlphaGo** and **AlphaStar**. By beating "past self," the agent is forced to constantly find and fix its own weaknesses, eventually reaching a Nash Equilibrium level of play.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
