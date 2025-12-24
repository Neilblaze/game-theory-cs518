# Backward Induction

- **Prerequisites**: **Sequential Games**, **Extensive Form**
- **Related Notes**: **Subgame Perfection** | **Finite Games** | **The Centipede Game**
- **Interview priority**: High (Core Skill)
- **Tagged Companies**: Jane Street, Susquehanna, Akuna Capital, Optiver
- **Last updated**: 24-12-2025

---

## Overview

**Backward Induction** is the fundamental algorithm for solving sequential games of complete information. It operates on the principle of **Rational Anticipation**: to figure out what you should do now, you must first figure out what everyone else will do after you.

## The Algorithm

1.  **Go to the end**: Find the final decision nodes (the ones just before the payoffs).
2.  **Optimize for the last player**: For each node, find the action that gives that player the highest payoff. Prune the other branches.
3.  **Step back**: Treat the optimized nodes as the new "leaves" of the tree.
4.  **Repeat**: Continue moving toward the start of the game until you determine the first player's move.

## When it Works (and When it Doesn't)

*   **Works on**: Finite games with perfect information (e.g., Tic-Tac-Toe, Chess).
*   **Fails on**: 
    - **Infinite Games**: There is no "end" to start from.
    - **Imperfect Information**: If you don't know which node you are at, you can't uniquely optimize the next move.
    - **Irrationality**: If the other player is a "Chaos Agent," backward induction will give you a "perfect" plan that fails in the real world.

## The Subgame Perfect Equilibrium (SPE)

Backward induction produces the **SPE**. A strategy profile is an SPE if it is a Nash Equilibrium in every single subgame. This rules out **Non-Credible Threats**.

## Classic Example: The Centipede Game

Imagine a pot of money. 
- You can "Take" (get 80%, other gets 20%) or "Pass" (the pot grows).
- If you pass, your opponent faces the same choice.
- **Backward Induction Result**: At the very last turn, the player will definitely "Take." Knowing this, the second-to-last player takes even earlier.
- **Final Result**: The first player takes immediately on Turn 1, even though they could both have made millions by cooperating. This highlights the gap between "Game Theoretic Rationality" and "Evolutionary Cooperation."

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
