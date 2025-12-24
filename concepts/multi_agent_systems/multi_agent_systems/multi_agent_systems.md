# Multi-Agent Systems (MAS)

- **Prerequisites**: **Nash Equilibrium**, **Reinforcement Learning**
- **Related Notes**: **MARL** | **Emergent Behavior** | **Coordination**
- **Interview priority**: High (Robotics/Autonomous Systems)
- **Tagged Companies**: Tesla, Waymo, Amazon Robotics, Meta
- **Last updated**: 24-12-2025

---

## Overview

A **Multi-Agent System (MAS)** consists of multiple autonomous "agents" (software bots, robots, vehicles) that interact in a shared environment. 

In a single-agent system, the environment is usually fixed. In a MAS, the environment is **Non-Stationary** because other agents are learning and changing their behavior simultaneously. This makes MAS a living, breathing application of game theory.

## Core Concepts

### 1. Multi-Agent Reinforcement Learning (MARL)
Agents learn through trial and error, but their reward depends on the actions of others.
- **Independent Learning**: Each agent ignores others and treats them as part of the "noise." (Often fails to converge).
- **Joint Learning**: Agents take the actions of others into account (Computationally expensive).
- **Centralized Training, Decentralized Execution (CTDE)**: The current industry standard. Agents learn with a "global view" but act based only on their local sensors.

### 2. Emergent Behavior
Complex, high-level patterns that arise from simple local rules.
- **Example**: "Flocking." If every drone follows the rule "Stay 2 meters from my neighbor and move at their speed," the whole group will spontaneously move like a giant organism.

### 3. Coordination and Communication
- **Ad-hoc Coordination**: Cooperating with agents you've never met before without a pre-set protocol.
- **Emergent Communication**: Agents learn their own "Language" (e.g., specific light flashes or radio pings) to signal intent.

### 4. Multi-Agent Pathfinding (MAPF)
The specific problem of moving $N$ agents from $N$ starts to $N$ goals without them crashing into each other. Vital for warehouse automation (Amazon).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
