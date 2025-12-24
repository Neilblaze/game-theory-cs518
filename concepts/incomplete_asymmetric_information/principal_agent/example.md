## Worked Example: Sales Commission Design

### Problem Statement

A Company Owner (**Principal**) hires a Salesperson (**Agent**).
- If the Agent works hard (**High Effort**), there is an 80% chance of a "Big Sale" ($10,000) and 20% of "No Sale" ($0).
- If the Agent slacks (**Low Effort**), there is only a 20% chance of a "Big Sale" and 80% "No Sale."
- **Effort Cost**: High Effort costs the Agent $500 in disutility. Low Effort costs $0.
- The Owner cannot see the effort, only the final sale result.

How should the Owner structure the pay ($W_{sale}$ and $W_{nosale}$) to ensure the Agent chooses **High Effort**?

### Solution

**Step 1: Low Effort Baseline**
If the Owner pays a flat salary (e.g., $1000 regardless of sale), the Agent will choose **Low Effort** because their utility is $1000 - 0 = 1000$, compared to $1000 - 500 = 500$ for High Effort. Flat salaries fail to solve the Principal-Agent problem.

**Step 2: Incentive Compatibility (IC) Constraint**
We need the Expected Utility of High Effort to be $\geq$ Expected Utility of Low Effort.
- $0.8(W_{sale}) + 0.2(W_{nosale}) - 500 \geq 0.2(W_{sale}) + 0.8(W_{nosale})$
- Subtract $0.2W_{sale}$ and $0.2W_{nosale}$ from both sides:
- $0.6(W_{sale} - W_{nosale}) \geq 500$
- $W_{sale} - W_{nosale} \geq 833.33$

### Answer

The owner must pay a **Commission** (the difference between $W_{sale}$ and $W_{nosale}$) of at least **$833.33**. 
For example, the Owner could offer:
- **Result $0**: Pay $0.
- **Result $10,000**: Pay $834.
By making the Agent "share the pain" of a failed sale, the Owner has aligned their incentives. The Agent now finds it personally more profitable to work hard than to slack.

---

## Connections

### Related to
- **Moral Hazard**: The specific type of agency problem where actions (effort) are hidden.
- **Performance-Based Pay**: The real-world application of this model.

---

## Applications

### Industry Context

**Real Estate Agents**
Real-world problem: Does your agent want to sell your house for the *highest* price, or just sell it *quickly*?
How game theory applies: This is a classic Principal-Agent problem. A 3% commission on an extra $10,000 is only $300 for the agent, which might not be worth the extra 20 hours of work. Thus, agents' incentives are often to close the deal fast, even if it's not the absolute best price for the owner.

**Software Engineering "Bug Bounties"**
Real-world problem: A manager (Principal) wants engineers (Agents) to write bug-free code.
How game theory applies: If pay is based on "number of lines written," engineers will write complex, buggy code to increase line count. To solve this, companies use "Incentive Alignment"—giving bonuses for long-term stability or on-call performance, which makes "Effort to find bugs" more valuable to the engineer.

---

## Interview Relevance

### Question Types

**Executive / Leadership / MBA Interviews**
*   "How do you motivate a team that is working remotely and you can't see what they are doing?"
*   *Game Theory Angle*: Discuss the **Principal-Agent Problem**. Acknowledge that "Micro-monitoring" (Action-based pay) is inefficient. Instead, suggest **Outcome-based Incentives**. Explain that you should define a "North Star Metric" (e.g., successful deploys or customer satisfaction) and link a portion of the team's reward to that metric, effectively making them "co-owners" of the outcome.
