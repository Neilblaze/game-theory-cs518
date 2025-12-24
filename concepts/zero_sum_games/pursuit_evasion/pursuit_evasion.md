# Pursuit-Evasion Games

- **Prerequisites**: `Zero-Sum Games`, `Dynamic Games`
- **Related Notes**: `Search Games` | `Differential Games` | `Princess and Monster`
- **Interview priority**: Medium (Robotics/Defense roles)
- **Tagged Companies**: Boston Dynamics, Skydio, Anduril
- **Last updated**: 24-12-2025

---

## Overview

A **Pursuit-Evasion Game** involves two groups of agents: the **Pursuers** (who want to capture or get close to the evaders) and the **Evaders** (who want to avoid capture or keep the distance maximized).

This is a zero-sum game played in a geometric space (continuous or a graph). It is the mathematical foundation for missile guidance, predator-prey dynamics, and autonomous drone navigation.

## Key Concepts

### 1. Capture Condition
The game ends when the distance between a pursuer and an evader is less than some value $r$ (the "Capture Radius").

### 2. Information State
- **Perfect Information**: Both players see each other's position and velocity.
- **Imperfect Information**: The pursuer might only have a noisy sensor (like radar) or only see the evader occasionally.

### 3. The Princess and the Monster
A classic version in a dark room (no information). The "Monster" (Pursuer) must choose a path to search the room, while the "Princess" (Evader) chooses a path to stay hidden. Both randomize their paths to avoid being predictable.

## The Solution: Differential Games

Since positions change continuously over time, these games are solved using **Differential Equations** (specifically the **Hamilton-Jacobi-Isaacs (HJI) Equation**). The solution is a "Value Function" that tells each player the optimal control (steering/speed) for every possible position.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
