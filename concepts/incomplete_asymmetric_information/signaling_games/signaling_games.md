# Signaling Games

- **Prerequisites**: **Bayesian Games**, **Asymmetric Information**
- **Related Notes**: **Cheap Talk** | **Screening Games** | **Job Market Signaling**
- **Interview priority**: High
- **Tagged Companies**: Google, Meta, Goldman Sachs
- **Last updated**: 24-12-2025

---

## Overview

A **Signaling Game** is a type of dynamic Bayesian game where one player (the **Sender**) has private information that the other player (the **Receiver**) lacks. To bridge this information gap, the Sender takes an action—a **Signal**—to communicate their "type" to the Receiver.

The Receiver then observes the signal, updates their beliefs about the Sender's type using Bayesian probability, and chooses an action. The critical challenge is whether the signal is **credible**. In game theory, credibility usually requires the signal to be **costly** to send.

## Formal Definition

**Definition**: A dynamic game of asymmetric information where:
1.  **Nature** chooses a type $t$ for the Sender.
2.  **Sender** observes $t$ and chooses a signal $m$.
3.  **Receiver** observes $m$ (but not $t$) and chooses an action $a$.

### Equilibrium Types
Signaling games typically have three types of **Perfect Bayesian Equilibria (PBE)**:
- **Pooling Equilibrium**: All types of Senders choose the same signal. The Receiver learns nothing.
- **Separating Equilibrium**: Different types choose different signals. The Receiver perfectly identifies the Sender's type.
- **Semi-Separating (Hybrid)**: Some types randomize, leading to partial information revelation.

## Core Intuition: The Cost of Faking

If a signal is free, everyone will send the "best" signal, making it useless. For a signal to work in a **Separating Equilibrium**, it must be more expensive for a "Low Quality" type to send than for a "High Quality" type.

Think of it this way: 
*   **Education**: A college degree is a signal of intelligence. Even if the degree doesn't teach job skills, the fact that a "High Ability" student finds it easier to graduate than a "Low Ability" student makes the degree a credible signal.
*   **Warranties**: Only a company that knows its cars are good will offer a 10-year warranty. A "Lemon" manufacturer would go bankrupt offering the same signal.

## Classic Example

### The Spence Job Market Model
- **Types**: High-ability ($H$) and Low-ability ($L$).
- **Signal**: Years of education ($e$).
- **Cost**: $c(H, e) < c(L, e)$.
- **Employer's Action**: Offer a high wage $W_H$ for $H$ and low wage $W_L$ for $L$.

In a **Separating Equilibrium**, the $H$-type gets just enough education that the $L$-type finds it too expensive to mimic, even for the higher wage.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
