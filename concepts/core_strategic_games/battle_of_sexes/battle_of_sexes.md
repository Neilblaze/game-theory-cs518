# Battle of the Sexes

- **Prerequisites**: `Coordination Games`, `Nash Equilibrium`
- **Related Notes**: `Game of Chicken` | `Mixed Strategies`
- **Interview priority**: Important
- **Tagged Companies**: Meta, Google, Amazon
- **Last updated**: 24-12-2025

---

## Overview

The **Battle of the Sexes** (often called Bach or Stravinsky in modern literature) is a classic coordination game that incorporates a fundamental element of **conflict**. Unlike pure coordination where players are indifferent about which equilibrium they reach, in Battle of the Sexes, players have different preferences over the multiple equilibria.

It models situations where two parties want to work together but disagree on the specific standards, protocols, or plans.

## Formal Definition

**Definition**: A two-player coordination game with two pure-strategy Nash Equilibria, where each player prefers a different equilibrium.

### Mathematical Formulation

Payoff matrix for Player 1 (Rows) and Player 2 (Columns):

|           | Choice A | Choice B |
|-----------|------------|------------|
| **Choice A** | (a, b)     | (0, 0)     |
| **Choice B** | (0, 0)     | (b, a)     |

Where $a > b > 0$.
*   Player 1 prefers the equilibrium $(A, A)$ where they get $a$.
*   Player 2 prefers the equilibrium $(B, B)$ where they get $a$.
*   Both prefer coordinating ($b$) over failing to coordinate (0).

## Core Intuition

This game is about **compromise vs. persistence**. 
*   If both are stubborn and choose their preferred option, they get 0.
*   If one yields, they both benefit, but the one who yielded gets less.

Think of it as two tech companies agreeing on a single charging port standard. One already has the factory for USB-C, the other for Lightning. Both want a single standard (to save costs), but each wants it to be *their* standard.

## Classic Example

### Setup
A couple wants to go out. One prefers a **Boxing Match**, the other prefers the **Opera**. They would both rather go together to their less-preferred event than go alone to their favorite one.

### Players and Strategies
- **Players**: Person 1, Person 2.
- **Strategies**: {Boxing, Opera}

### Payoff Structure
(Person 1, Person 2) - *Assuming P1 prefers Boxing*

|           | Boxing | Opera |
|-----------|------------|------------|
| **Boxing** | (3, 2)     | (0, 0)     |
| **Opera**  | (0, 0)     | (2, 3)     |

### Solution
There are two pure-strategy Nash Equilibria:
1.  **(Boxing, Boxing)**: P1 gets 3, P2 gets 2.
2.  **(Opera, Opera)**: P1 gets 2, P2 gets 3.

There is also a mixed-strategy equilibrium where they frequently fail to meet.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
