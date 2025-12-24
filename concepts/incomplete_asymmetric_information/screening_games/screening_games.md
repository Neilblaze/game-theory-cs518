# Screening Games

- **Prerequisites**: **Signaling Games**, **Asymmetric Information**
- **Related Notes**: **Adverse Selection** | **Incentive Compatibility** | **Second-Degree Price Discrimination**
- **Interview priority**: High
- **Tagged Companies**: Amazon, Uber, Netflix, Stripe
- **Last updated**: 24-12-2025

---

## Overview

In a **Screening Game**, the **uninformed** player (the **Screener**) takes the initiative. To overcome a lack of information about the other player's type, the Screener offers a **menu of choices** (contracts, plans, or products) designed such that different types of informed players will self-select into the option intended for them.

While signaling is the "Strong" player proving themselves, screening is the "Smart" player forcing the others to reveal themselves.

## Formal Definition

**Definition**: A strategic interaction where the uninformed player proposes a set of options, and the informed player chooses one.

### The Mechanism
1.  **Screener** (e.g., Insurance Co) offers a set of contracts $\{C_1, C_2, \ldots\}$.
2.  **Informed Player** (e.g., Driver) observes their own type $t$ and chooses the contract $C_i$ that maximizes their utility.
3.  The Screener designs the contracts so that they satisfy:
    - **Individual Rationality (IR)**: Every type gets at least their "backup" (outside option) utility.
    - **Incentive Compatibility (IC)**: Type $t$ prefers contract $C_t$ over any other $C_j$.

## Core Intuition: Self-Selection

The Screener can't read minds, so they use **price and quality** (or deductibles and premiums) as "filters."
- **Low Risk** people prefer low premiums but are okay with high deductibles.
- **High Risk** people are willing to pay high premiums to avoid high deductibles.
By offering both, the insurance company lets the drivers "segment themselves."

## Classic Examples

### 1. Airline Pricing
Airlines offer "Economy" and "Business" class. 
- Business travelers have a high "value of time" and "low price sensitivity."
- Leisure travelers have a low "value of time" and "high price sensitivity."
Airlines "screen" by adding restrictions (e.g., "Saturday night stay" or "No refunds") that leisurely travelers don't mind but business travelers hate.

### 2. Software SaaS Plans
- **Basic Plan**: limited features, low price.
- **Enterprise Plan**: all features + support, high price.
The company doesn't know who is a "big company" and who is a "startup," but the startup **can't afford** the Enterprise price, and the big company **needs** the Enterprise features.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
