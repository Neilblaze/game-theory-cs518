# Credible Threats

- **Prerequisites**: **Sequential Games**, **Subgame Perfection**
- **Related Notes**: **Commitment Games** | **Backward Induction** | **Nash Equilibrium**
- **Interview priority**: High
- **Tagged Companies**: Google, Meta, Goldman Sachs, Jane Street
- **Last updated**: 24-12-2025

---

## Overview

A **Threat** is a statement that a player will take a specific negative action if another player behaves in a certain way. However, in game theory, a threat is essentially "cheap talk" unless it is **Credible**.

A threat is credible if and only if it is in the player's interest to carry it out when the time comes. If carrying out the threat would hurt the person making the threat more than just letting the "offense" slide, the threat is **Non-Credible**.

## The Subgame Perfect Standard

In a sequential game, we use **Subgame Perfection** to filter out non-credible threats.
- If a Nash Equilibrium depends on a move that would never be played because it's irrational at that specific node, it is not subgame perfect.
- **Example**: "If you steal my $10, I will blow up my own house!"
- **Analysis**: If the theft happens, blowing up the house is a loss of $100,000. It doesn't get the $10 back. Therefore, the threat is non-credible.

## How to Make a Threat Credible

To make a threat "work," you must prove that you **must** follow through. This is achieved via **Commitment**:
1.  **Contractual Penalties**: "If I don't sue you for infringement, I have to pay my investors $1M." Now, suing becomes the rational choice.
2.  **Reputational Stakes**: If you have a reputation for being "Crazy" or "Stubborn," people might believe you will carry out a self-destructive threat because the cost to your "Ego/Reputation" is even higher.
3.  **Automatic Execution**: A "Dead Man's Switch." If you take a choice out of your own hands, the threat becomes a law of physics.

## Key Examples

### 1. Nuclear Deterrence (Mutually Assured Destruction)
The threat: "If you launch one nuke, I launch everything."
The credibility problem: If the US is hit by a nuke, launching back won't save US lives—it just ends the world. Is it rational to retaliate? If not, the threat isn't credible... unless the retaliation is **automated**.

### 2. Price Wars
The threat: "If a discounter enters my town, I will lower my prices to below cost until they go bankrupt."
The credibility: Credible only if the incumbent has a massive "War Chest" and the long-term value of the monopoly outweighs the short-term loss of the price war.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
