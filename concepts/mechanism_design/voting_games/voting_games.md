# Voting Games

- **Prerequisites**: **Social Choice Theory**, **Nash Equilibrium**
- **Related Notes**: **Strategic Voting** | **Arrow's Impossibility Theorem** | **Borda Count**
- **Interview priority**: Medium
- **Tagged Companies**: Companies with DAOs or Board Governance
- **Last updated**: 24-12-2025

---

## Overview

A **Voting Game** is a strategic interaction where multiple players (voters) submit a vote (preference) to a central rule (the voting system) which then outputs a collective winner. 

Unlike sincere voting (where you just vote for your favorite), many voting systems are subject to **Strategic Voting**, where a player votes for someone other than their favorite to prevent an even worse outcome.

## Key Voting Systems

1.  **Plurality (First-Past-The-Post)**: Each voter picks one candidate. The one with the most votes wins.
    - *Strategic Effect*: Leads to "Duverger's Law" (a two-party system) because people are afraid to "waste" their vote on a third party.
2.  **Borda Count**: Voters rank candidates. Top gets $n$ points, next $n-1$, etc. Points are summed.
    - *Strategic Effect*: Vulnerable to "cloning"—adding many similar candidates can boost total points.
3.  **Condorcet Method**: Every candidate is compared head-to-head with every other candidate. If one person beats everyone else individually, they are the **Condorcet Winner**.
4.  **Instant Runoff (Ranked Choice)**: Voters rank candidates. If no one has a majority, the person with the fewest votes is eliminated, and their votes are redistributed to their next choice.

## Core Intuition: Strategic Dilemmas

In any voting system, you face the question: **"Does my vote help my favorite win, or does it help my second-favorite beat my least-favorite?"**

## Power Indices

Not all votes are equal. In bodies like the US Senate or a corporate board:
- **Shapley-Shubik Index**: Measures how often a voter is the "pivotal" player in a coalition that turns a losing vote into a winning one.
- **Banzhaf Power Index**: Measures how many "winning coalitions" a player can leave to turn it into a "losing coalition."

These indices prove that a player with 40% of the shares might have **0% power** if two other players have 31% each.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
