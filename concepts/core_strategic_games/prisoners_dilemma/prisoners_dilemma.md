# Prisoner's Dilemma

- **Prerequisites**: `Game Basics`, `Dominant Strategies`
- **Related Notes**: `Iterated Prisoner's Dilemma` | `Nash Equilibrium` | `Social Dilemmas`
- **Interview priority**: Must-know
- **Tagged Companies**: Google, Meta, Amazon, Goldman Sachs
- **Last updated**: 24-12-2025

---

## Overview

The **Prisoner's Dilemma** is the most famous thought experiment in game theory. It demonstrates a counterintuitive reality: two rational individuals might not cooperate, even if it appears in their best collective interest to do so. It illustrates the fundamental conflict between **individual rationality** and **collective optimality**.

In its simplest form, it shows how self-interested behavior leads to a Pareto-inferior outcome for everyone involved.

## Formal Definition

**Definition**: A symmetric two-player game where each player has two strategies: *Cooperate* ($C$) and *Defect* ($D$). The payoff structure satisfies the following conditions:

1.  **$T > R > P > S$**
    *   $T$ (Temptation): Payoff for defecting while the other cooperates.
    *   $R$ (Reward): Payoff for mutual cooperation.
    *   $P$ (Punishment): Payoff for mutual defection.
    *   $S$ (Sucker's payoff): Payoff for cooperating while the other defects.

### Mathematical Formulation

For a game $G$, we define:

$$G = (\{P_1, P_2\}, \{S_1, S_2\}, \{u_1, u_2\})$$

Where:
- $N = \{P_1, P_2\}$
- $S_i = \{C, D\}$ for $i \in \{1, 2\}$
- $u_i(D, C) = T$
- $u_i(C, C) = R$
- $u_i(D, D) = P$
- $u_i(C, D) = S$

In the standard version, $2R > T + S$ is also often assumed to ensure that mutual cooperation is strictly better than alternating between $(C, D)$ and $(D, C)$ in repeated play.

## Core Intuition

The core intuition is that **defection is a strictly dominant strategy**. No matter what the other player does, you are individually better off defecting.

Think of it this way: 
*   If your partner stays silent, you go free by betraying them (0 years vs. 1 year).
*   If your partner betrays you, you get a shorter sentence by also betraying them (2 years vs. 3 years).

Because both players reason this way, they both defect and receive a worse outcome than if they had both remained silent.

## Classic Example

### Setup

Two suspects are arrested for a crime and interrogated separately. The police lack enough evidence to convict them on the principal charge but can convict them on a lesser charge.

### Players and Strategies

**Players**: Prisoner 1 and Prisoner 2.

**Available Strategies**:
- **Cooperate ($C$)**: Stay silent.
- **Defect ($D$)**: Testify against the partner.

### Payoff Structure (Years in Prison - Lower is Better)

|           | Cooperate (Silent) | Defect (Testify) |
|-----------|------------|------------|
| **Cooperate (Silent)** | (-1, -1)     | (-3, 0)     |
| **Defect (Testify)** | (0, -3)     | (-2, -2)     |

*Payoffs are (Prisoner 1, Prisoner 2). We use negative numbers to represent years lost.*

### Analysis

First, consider Prisoner 1's perspective:
- If Prisoner 2 plays **Cooperate**, P1 gets 0 by playing **Defect** (Go Free), or -1 by playing **Cooperate** (1 Year). **Defect is better.**
- If Prisoner 2 plays **Defect**, P1 gets -2 by playing **Defect** (2 Years), or -3 by playing **Cooperate** (3 Years). **Defect is better.**

Since **Defect** is better regardless of P2's choice, it is P1's **dominant strategy**. The same logic applies to Prisoner 2.

### Solution

**Result**: Both players choose **Defect**.

**Nash Equilibrium**: $(Defect, Defect)$ with payoffs $(-2, -2)$.

**Why this makes sense**: Even though $(-1, -1)$ is "better" for both (Pareto optimal), neither can trust the other to cooperate, and the incentive to "cheat" (get 0) or "defend" (avoid -3) drives them to the equilibrium of mutual betrayal.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
