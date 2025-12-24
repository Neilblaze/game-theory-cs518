# Colonel Blotto Game

- **Prerequisites**: `Zero-Sum Games`, `Mixed Strategy Equilibrium`
- **Related Notes**: `Resource Allocation` | `Matrix Games`
- **Interview priority**: High (Strategic/Management roles)
- **Tagged Companies**: McKinsey, BCG, Palantir, US Military
- **Last updated**: 24-12-2025

---

## Overview

The **Colonel Blotto Game** is a classic model of strategic resource allocation. Two players (Colonels) must distribute their limited forces (soldiers) across several "battlefields."

The key insight is that **you don't have to win every battlefield to win the war.** You just need to win a majority. This creates a deep tactical game where knowing *where* your opponent will focus is more important than having a larger army.

## The Rules

1.  Each player has $N$ units.
2.  There are $K$ battlefields ($K=3$ is the classic).
3.  Players simultaneously allocate $x_i$ units to each battlefield such that $\sum x_i = N$.
4.  A battlefield is won by the player who allocated more units to it.
5.  The winner of the game is the one who wins the most battlefields.

## Core Paradox: The Weak Can Beat the Strong

If Colonel A has 10 units and Colonel B has 10 units across 3 battlefields:
- A chooses (4, 3, 3).
- B chooses (0, 5, 5).
- **Result**: B wins the 2nd and 3rd battlefields (5 > 3) and wins the game 2-1.

Even if Colonel A had **12 units** to B's 10:
- A chooses (4, 4, 4) - The "Fair" distribution.
- B chooses (0, 5, 5).
- **Result**: B still wins 2-1! This is the core of **Asymmetric Warfare**.

## The Solution: Pure Chaos

There is **no Pure Strategy Nash Equilibrium**. 
- If I know you are spreading your troops thin (4, 4, 4), I will overload two battlefields (0, 6, 6).
- If I know you are abandoning a battlefield (0, 10, 0), I will put 1 unit there and win it for free.

The optimal strategy is a **Complex Mixed Strategy**—randomizing your allocations in a way that makes your focus points unpredictable.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
