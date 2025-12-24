# Trigger Strategies

- **Prerequisites**: **Repeated Games**, **Credible Threats**
- **Related Notes**: **Grim Trigger** | **Tit-for-Tat** | **Punishment**
- **Interview priority**: High
- **Tagged Companies**: Companies with high-stakes trading or competitive strategy.
- **Last updated**: 24-12-2025

---

## Overview

A **Trigger Strategy** is a type of strategy for repeated games where a player initially cooperates but "switches" to an aggressive or punitive action if the other player violates a norm. The betrayal "triggers" a response.

Trigger strategies are the primary way cooperation is enforced in decentralized systems. They transform a single-stage gain into a long-term loss for the defector.

## Core Types of Trigger Strategies

### 1. The Grim Trigger (The "Nuclear" Option)
- **Rule**: Cooperate until the other player defects **once**. Then, defect for every single round for the rest of eternity.
- **Nature**: Highly effective at deterring defection, but highly fragile. If a player makes a mistake or a line of communication is noisy, the relationship is destroyed forever.

### 2. Tit-for-Tat (The "Reciprocal" Option)
- **Rule**: Start with cooperation. In every subsequent round, do exactly what your opponent did in the *previous* round.
- **Nature**: Proved highly successful in Axelrod's tournaments. It is "Nice" (never defects first), "Retaliatory" (punishes defection), but "Forgiving" (returns to cooperation if the other does).

### 3. Tit-for-Two-Tats
- **Rule**: Only respond with a defection if the opponent has defected two times in a row.
- **Nature**: More resistant to "noise" or accidental errors, but vulnerable to being "milked" by a smart opponent who defects every other round.

## Effectiveness Conditions

For a trigger strategy to work:
1.  **Monitoring**: You must be able to see the defection quickly.
2.  **Patience**: The future punishment must be meaningful ($\delta$ must be high).
3.  **Credibility**: The punishment must be something you are actually willing to carry out.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
