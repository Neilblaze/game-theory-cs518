# Cheap Talk

- **Prerequisites**: **Signaling Games**, **Bayesian Games**
- **Related Notes**: **Battle of the Sexes** | **Strategic Communication**
- **Interview priority**: Medium
- **Tagged Companies**: Google, Amazon, Meta
- **Last updated**: 24-12-2025

---

## Overview

**Cheap Talk** is a form of communication between players where messages have no direct cost and are non-binding. Unlike signaling, where the message is "backed" by a cost (like education costs), in cheap talk, "talk is free." 

Despite being "worthless" in a strictly mathematical sense (it doesn't change payoffs directly), cheap talk can be incredibly powerful in games with **multiple equilibria** or **partially aligned interests**, as it helps players coordinate or reveal information that leads to a win-win.

## Formal Definition

**Definition**: Communication that is:
1.  **Costless**: It does not cost anything to send the message.
2.  **Non-binding**: Players can still choose any action regardless of what they said.
3.  **Unverifiable**: A third party cannot prove if the message was "true."

## Core Intuition: When to Listen

Think of a stranger giving you directions.
- **Scenario A**: You both want to reach the airport. Their talk is "cheap," but you should listen because your interests are perfectly aligned.
- **Scenario B**: They want your wallet. Their talk is "cheap" and deceptive. You should ignore it.

In game theory, cheap talk is informative only if the players' preferences are **sufficiently similar**. If they are in pure conflict (Zero-Sum), cheap talk will be ignored (Babbling Equilibrium).

## The Babbling Equilibrium

A common result in cheap talk games is the **Babbling Equilibrium**:
- The Sender sends a random message that contains no information.
- The Receiver ignores the message completely.
- This is a Nash Equilibrium for *any* cheap talk game, though more informative equilibria might also exist.

## Classic Example

### Coordination (Battle of the Sexes)
Two friends want to hang out but forgot where.
- **Player 1**: "I'm heading to the coffee shop!" (Cheap talk).
- Since they both want to be together, Player 2 has every reason to believe this message and go there. The talk is "cheap," but it solves the coordination problem.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
