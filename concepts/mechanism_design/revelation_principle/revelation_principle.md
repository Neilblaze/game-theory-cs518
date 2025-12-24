# Revelation Principle

- **Prerequisites**: **Mechanism Design**, **Incentive Compatibility**
- **Related Notes**: **Direct Mechanisms** | **Bayesian Nash Equilibrium**
- **Interview priority**: Medium (Theory)
- **Tagged Companies**: Microsoft Research, Google DeepMind
- **Last updated**: 24-12-2025

---

## Overview

The **Revelation Principle** is one of the most powerful and counter-intuitive results in mechanism design. It states that for any complex mechanism (no matter how many rounds of bidding, bluffing, or negotiation it involves), there exists an equivalent **Direct Revelation Mechanism** where all players simply report their true types, and truth-telling is an equilibrium.

This principle is a "Search Shortcut" for designers. Instead of looking for the "best possible complicated game," they only need to look at the set of **Truthful/Incentive Compatible** games.

## Core Definition

**Principle**: If a certain outcome can be achieved in equilibrium of *any* mechanism, it can also be achieved by a direct mechanism where players are asked to report their types honestly.

## Why it Works

Imagine a "Black Box" mechanism:
1.  A player has a true type $T$.
2.  The player has a complex strategy $S(T)$ for the game (e.g., "Wait 3 rounds then bid 50% of value").
3.  The game produces an outcome $O$.

The **Direct Mechanism** simply "internalizes" the strategy:
1.  The player reports $T$ to the designer.
2.  The designer (acting as an automated agent) calculates $S(T)$ and plays the complex game *on behalf* of the player.
3.  The designer delivers outcome $O$.

Since the designer is perfectly mirrors the player's optimal strategy, the player has no incentive to lie about $T$.

## Strategic Implications

*   **Design Simplicity**: We don't need to worry about the "psychology" of bluffing if we can design a system where bluffing is mathematically unnecessary.
*   **Proof of Limits**: If we can't achieve an outcome with a simple truthful mechanism, the Revelation Principle tells us it is **impossible** to achieve with any complex mechanism.

## Limitations

While theoretically sound, the Revelation Principle has practical hurdles:
- **Complexity**: The "Internalized" strategy might be too hard for the designer to compute.
- **Privacy**: Players might not want to reveal their true $T$ even if it's the "best" strategy, due to concerns about their information being used in future games.
- **Trust**: Players must trust the designer to actually execute $S(T)$ faithfully.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
