## Worked Example: Strategic Voting in Plurality

### Problem Statement

Three candidates are running for office: **L (Liberal)**, **C (Centrist)**, and **K (Conservative)**.
There are 100 voters.
- **40 voters** have preferences: $L \succ C \succ K$
- **25 voters** have preferences: $C \succ L \succ K$
- **35 voters** have preferences: $K \succ C \succ L$

If everyone votes **Sincerely** (for their #1 choice) in a Plurality system, who wins?
If the **Centrist** voters are strategic, can they change the outcome?

### Solution

**Step 1: Sincere Voting Results**
- **L**: 40 votes
- **C**: 25 votes
- **K**: 35 votes
- **Winner**: **Liberal (L)** with 40% of the vote.

**Step 2: Strategic Analysis**
The Conservative (K) voters find the Liberal (L) to be their least favorite. 
The Centrist (C) voters also prefer C, but their 25 votes aren't enough to beat L or K.
The 25 voters with preference $C \succ L \succ K$ look at the poll. They see that if they vote for C, L wins. 
However, their 2nd choice is L. They are already "happy" with the outcome.

**Step 3: The Conservative Pivot**
Now look at the 35 **K-voters** ($K \succ C \succ L$).
- If they vote for K, L wins. (Utility = lowest)
- If they vote for C (Strategic Vote), C gets $35 + 25 = \mathbf{60}$ votes.
- **Winner**: **Centrist (C)**.
- **Benefit**: The K-voters prevented their worst-case scenario (L) and got their 2nd choice (C).

### Answer

In sincere voting, the Liberal wins. However, if the Conservative voters realize that they cannot win, they have a strategic incentive to "defect" to the Centrist candidate to ensure the Liberal loses. This is the **Free Rider** problem in reverse—strategic voting often leads to the elimination of third parties.

---

## Connections

### Related to
- **Gibbard-Satterthwaite Theorem**: The proof that every non-dictatorial voting system with $>2$ candidates is manipulable.
- **Median Voter Theorem**: The idea that candidates move towards the center to capture the "Centrist" voters.

---

## Applications

### Industry Context

**DAO Governance (Decentralized Autonomous Organizations)**
Real-world problem: A DAO with $100M in treasury needs to vote on a proposal. 
How game theory applies: Small token holders often have no "Shapley Power" unless they form a block. Strategic voting is common in DAOs (like Uniswap or MakerDAO), where large "Whales" wait until the last minute to see how others have voted before casting a decisive, strategic vote.

**Corporate Board Seats**
Real-world problem: A board with 5 seats. Institutional investors use **Cumulative Voting**.
How game theory applies: Investors must strategically allocate their votes. If they spread them across 5 candidates, they might lose all 5 seats. If they "Bullet Vote" all their weight on 1 candidate, they are guaranteed that 1 seat.

---

## Interview Relevance

### Question Types

**Product Management / Strategy Interviews**
*   "How would you design a voting feature for a community of a million people to decide on a new feature?"
*   *Game Theory Angle*: Discuss why **Plurality** is bad (it's divisive). Suggest **Quadratic Voting** (where users can "buy" extra votes with points, but the cost is the square of the votes) or **Ranked Choice**. Explain that these systems are more "Incentive Compatible" because they allow users to express the *intensity* of their preferences.
