# Matching Markets

- **Prerequisites**: **Preference Ordering**, **Stability**
- **Related Notes**: **Gale-Shapley Algorithm** | **Two-Sided Markets** | **Deferred Acceptance**
- **Interview priority**: High
- **Tagged Companies**: Google, Uber, Tinder, AirBnB, Residency Match (NRMP)
- **Last updated**: 24-12-2025

---

## Overview

A **Matching Market** is a market where prices don't do all the work. Instead, participants care which *specific* person or item they are paired with, and both sides must "mutually agree" to the match. 

Unlike a stock market (where one share of Apple is like any other), in a matching market, the "item" (e.g., a job, a kidney, or a spouse) is unique and has its own preferences.

## Key Concept: Stability

The gold standard for a matching market is **Stability**. 
A matching is stable if there is no **Blocking Pair**. A blocking pair consists of a man and a woman who both prefer each other over their current assigned partners. If such a pair exists, the matching will "break" as they leave their partners to join each other.

## The Gale-Shapley Algorithm (Deferred Acceptance)

Developed by David Gale and Lloyd Shapley (Nobel Prize 2012), this algorithm always finds a stable matching in the "Stable Marriage Problem."
1.  **Proposal Phase**: Men propose to their favorite woman.
2.  **Rejection Phase**: Women look at their proposals. They "tentatively" accept the best one and reject the rest.
3.  **Repeat**: Rejected men propose to their next-favorite. Women can "trade up" if they get a better offer.
4.  **Result**: Terminate when no one is rejected.

## Important Properties

- **Always Terminates**: A stable matching is always found.
- **Strategy-Proofness**: In the Gale-Shapley algorithm, it is always a dominant strategy for the "proposing" side to be honest about their preferences. However, the "receiving" side can sometimes benefit from lying!
- **Optimalities**: The result is "Men-Optimal" if men propose, and "Women-Optimal" if women propose. You want to be on the side that does the proposing.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
