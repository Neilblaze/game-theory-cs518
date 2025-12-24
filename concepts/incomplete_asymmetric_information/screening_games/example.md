## Worked Example: Pricing Software for Two Types of Users

### Problem Statement

A startup is selling a new AI productivity tool. There are two types of users:
- **Casual Users**: Value the tool at **$50/year**.
- **Power Users**: Value the tool at **$200/year**.
- The power users' valuation depends on having "Advanced API Access." Casual users don't care about the API.
- The company knows 50% are Casual and 50% are Power, but they can't tell them apart at sign-up.

How should the company set its pricing to **screen** the users and maximize revenue?

### Solution

**Option 1: Flat Pricing**
- Price = $50: Everyone buys. Revenue = $50 * 1.0 = **$50/user**.
- Price = $200: Only Power users buy. Revenue = $200 * 0.5 = **$100/user**.
- Optimal Flat Price is $200.

**Option 2: Screening (Tiered Pricing)**
The company notices that Power users *really* need the API. They offer two tiers:
1.  **Basic Tier**: No API. Price = $P_B$.
2.  **Pro Tier**: Includes API. Price = $P_P$.

To be effective, the plans must satisfy:
- **Individual Rationality (Casual)**: $50 - P_B \geq 0 \implies \mathbf{P_B = 50}$. 
- **Incentive Compatibility (Power)**: The Power user must prefer the Pro plan over the Basic plan.
    - Utility from Pro: $200 - P_P$.
    - Utility from Basic: $50 - P_B$ (Wait, no. The Power user values the tool at 200, but the Basic tool is only worth 50 to *everyone*? Let's assume the tool without the API is worth $50 to everyone, and the API adds $150 in value ONLY to power users).
    - Utility from Basic (Power User): $50 - 50 = 0$.
    - Utility from Pro: $200 - P_P$.
    - So $200 - P_P \geq 0 \implies \mathbf{P_P = 200}$.

**Result**: Revenue = $50(0.5) + 200(0.5) = **$125/user**.
This is $25 better than the best flat price!

### Answer

The company should offer a **$50 Basic Plan** and a **$200 Pro Plan**. This "screens" the users perfectly. The casuals choose Basic because they find $200 too expensive. The Power users choose Pro because, although they could get the Basic features for $50, the extra $150 they pay for Pro is exactly equal to the extra value they get, so they are happy (or indifferent) to upgrade.

---

## Connections

### Related to
- **Second-Degree Price Discrimination**: The economic term for screening.
- **Consumer Surplus**: The "Pro" user in this example is left with 0 surplus; a smarter screener might give them a tiny discount (e.g., $199) to ensure they pick the Pro plan.

---

## Applications

### Industry Context

**Stripe / Payment Processors**
Real-world problem: Stripe doesn't know which businesses will process $1k or $10M.
How game theory applies: They use a screening menu. 
- **Standard**: 2.9% + 30c. No monthly fee. (Attractive to small businesses).
- **Custom**: 1.5% fee + $500/mo fee. (Small businesses would lose money; only big businesses self-select into this because the fixed fee is worth the lower percentage).

**Streaming Services (Netflix/Disney+)**
Real-world problem: Some people have 4K TVs and 5 kids; some have phones and live alone.
How game theory applies: Netflix screens by **Resolution and Simultaneous Screens**.
- **Basic**: 720p, 1 screen.
- **Premium**: 4K, 4 screens.
Netflix doesn't need to ask "How many people are in your house?" The "Premium" price screens the high-demand users automatically.

---

## Interview Relevance

### Question Types

**Product Management / Monetization Interviews**
*   "We are launching a new feature. Should it be free, part of the existing bundle, or a new add-on?"
*   *Game Theory Angle*: Discuss **Screening**. If the feature is highly valued by a small segment but ignored by others (like the API in our example), making it an **Add-on** (or a higher tier) is best. If everyone values it equally, **Bundling** might be better to increase the overall price floor. Explain that your goal is to minimize "Value Leakage" (giving Power users too much for too little).
