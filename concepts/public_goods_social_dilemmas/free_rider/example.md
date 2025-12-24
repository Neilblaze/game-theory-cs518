## Worked Example: Maintaining an Open Source Library

### Problem Statement

A popular JavaScript library, **FastJSON**, is used by 100 large companies.
- Every company saves **$10,000/year** by using FastJSON instead of building their own.
- FastJSON needs a full-time maintainer. The cost (salary) is **$100,000/year**.
- To fund the maintainer, companies are asked to donate $1,000/year each.

Analyze the game if each company acts selfishly.

### Solution

**Step 1: The Payoff Matrix (for two representative companies)**
Each company chooses to **Donate (D)** or **Free Ride (F)**.

| A \ B | Donate (D) | Free Ride (F) |
| :--- | :---: | :---: |
| **Donate (D)** | ($9k, $9k) | ($9k, $10k) |
| **Free Ride (F)** | ($10k, $9k) | (0, 0) |

*Wait, let's refine the numbers.*
- If B donates, FastJSON stays alive. A gets $10k value. If A also donates, A pays $1k. Payoff = 9k.
- If A Free Rides and B donates, A pays $0. Payoff = 10k.
- If **nobody** donates (and $100k isn't reached), the library dies. Payoff = 0.

**Step 2: Find the Nash Equilibrium**
- If Company B donates, Company A's best move is to **Free Ride** (10k > 9k).
- If Company A is the *only* one donating, they might pay the whole $100k themselves (Payoff = -$90k). 
- In a large group (100 companies), the probability that *my* $1,000 is the one that prevents the library from dying is extremely low.
- Most companies will choose to **Free Ride**.

### Answer

The Nash Equilibrium is a state where most companies free ride. If total donations fall below $100,000, the library is abandoned—this is the **Under-provision of Public Goods**. 

This is exactly why many open-source projects (like OpenSSL before the Heartbleed bug) are chronically underfunded despite being used by multi-billion dollar corporations.

---

## Connections

### Related to
- **Assurance Games**: If the library only gets built if **exactly** 100 people donate, it becomes a coordination game.
- **Altruism**: Factoring "Feeling good about donating" into the utility function.

---

## Applications

### Industry Context

**Standards Bodies (W3C / IEEE)**
Real-world problem: Every tech giant wants a faster WiFi standard, but nobody wants to spend their best engineers' time writing the spec for everyone else.
How game theory applies: To solve the free-rider problem, these bodies often grant **IP rights** or **Influence** to the contributors, making the "Donation" of engineering time profitable through other channels.

**Corporate "Lobbying"**
Real-world problem: 100 companies in an industry want a tax cut.
How game theory applies: Getting a tax cut is a public good for the industry. Small companies will free-ride on the lobbying efforts of the "Goliaths" (the 1 or 2 biggest companies who have enough to gain to justify paying for the whole lobbyist team themselves).

---

## Interview Relevance

### Question Types

**Backend / Product Strategy Interviews**
*   "We have a premium feature. Some 'Freemium' users are using a loophole to get it for free. Should we close it immediately?"
*   *Game Theory Angle*: Discuss the **Cost vs Benefit** of the Free Rider. If the "Free Riding" doesn't cost your infrastructure much (Non-Rivalrous), you might tolerate it to build **Network Effects**. But if free riders degrade the experience for paying users (Rivalrous), you must close the loophole to prevent a tragedy of the commons/collapse of the revenue model.
