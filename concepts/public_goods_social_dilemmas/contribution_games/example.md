## Worked Example: A Lab Experiment with 4 Players

### Problem Statement

Four players (**1, 2, 3, 4**) are given **$20 each**.
- Any money put into the "Redistribution Pot" is **doubled**.
- The pot is then split 4 ways.

1.  What is the total money if everyone contributes $20?
2.  What is the total money if everyone contributes $0?
3.  Why is $(0,0,0,0)$ the Nash Equilibrium?

### Solution

**Step 1: The Socially Optimal Case**
- Everyone contributes $20. Total in Pot = $80.
- Pot is doubled = $160.
- Pot is split 4 ways = **$40 each**.
- **Total wealth**: $160. Every player doubled their money.

**Step 2: The Selfish Case**
- Everyone contributes $0. Total in Pot = $0.
- Everyone keeps their $20.
- **Total wealth**: $80.

**Step 3: The "Sucker" Case (Why nobody contributes)**
- Suppose Player 1 contributes $20, but Players 2, 3, and 4 contribute $0.
- Total in Pot = $20.
- Pot is doubled = $40.
- Pot is split 4 ways = **$10 each**.
- **Player 1 Final**: $10 (They lost half their money).
- **Player 2, 3, 4 Final**: $20 (kept) + $10 (from pot) = **$30**.
- **The Result**: The free-rider made 3x more than the contributor. In the next round, Player 1 will switch to $0 to avoid being the "sucker."

### Answer

This is why $(0,0,0,0)$ is the Nash Equilibrium. In any state where people are contributing, a single individual can increase their own payoff by reducing their contribution to zero, effectively capturing the benefit of the others' generosity without paying the cost.

---

## Connections

### Related to
- **Altruistic Punishment**: The mechanism often used to break this equilibrium in the real world.
- **Public Goods**: This game is the primary way we measure public good dynamics in a lab.

---

## Applications

### Industry Context

**Crowdfunding Platforms (Kickstarter / GoFundMe)**
Real-world problem: Getting people to donate to a project that doesn't benefit them personally.
How game theory applies: Kickstarter uses a **Threshold Contribution Game**. $0 is only distributed if the goal is met. This removes the "Sucker" risk (Step 3 above), making it safer for the first few people to contribute.

**Team Bonuses**
Real-world problem: A company offers a bonus to the whole team if a project is finished early.
How game theory applies: This is a contribution game where "Effort" is the currency. If one person works 80 hours a week and the others work 40, they all get the same bonus. To prevent free-riding, teams often use "Peer Reviews" (Altruistic Punishment) to ensure everyone contributes their fair share of effort.

---

## Interview Relevance

### Question Types

**Social / Behavioral Data Science Interviews**
*   "You see that contributions to our community forum have dropped by 50%. How do you diagnose and fix this?"
*   *Game Theory Angle*: Check if the **Free-Rider** reward has become too high. Are people getting all the info without contributing? Fix it by adding **Social Recognition** (Badges) or making some info "Contribution-Gated" (Selective Incentives), turning the contribution game into a more stable equilibrium.
