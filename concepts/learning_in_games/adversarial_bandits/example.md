## Worked Example: Adversarial Ad Selection

### Problem Statement

You run an ad platform with **3 ad slots** (Arms 1, 2, 3).
An adversary (a competitor) can see which slot you choose each day and sets the click-through rate (CTR) to minimize your total clicks over 10 days.

**Day 1**: You pick Slot 1. Adversary sets CTR = [0.1, 0.9, 0.9]. You get 0.1 clicks.

What should you do on Day 2?

### Solution

**Step 1: The Naive Approach (Greedy)**
"Slot 1 was bad. I'll switch to Slot 2."
- Day 2: You pick Slot 2. Adversary sees this and sets CTR = [0.9, 0.1, 0.9]. You get 0.1 clicks again.
- **Problem**: The adversary is always one step ahead.

**Step 2: The Exp3 Approach**
Initialize weights: $w_1 = w_2 = w_3 = 1$.

**Day 1**:
- Sample proportionally: $p_1 = p_2 = p_3 = 1/3$.
- Pick Slot 1 (by random chance). Get reward 0.1.
- Update weight: $w_1 = 1 \cdot \exp(\eta \cdot 0.1 / (1/3))$ (where $\eta \approx 0.1$).

**Day 2**:
- Slot 1 now has slightly lower probability.
- You sample from the updated distribution, which spreads your choices across all 3 slots.
- The adversary cannot predict which slot you'll pick because you're randomizing.

**Step 3: Long-Term Result**
Over 10 days, Exp3 ensures that your average regret per day shrinks. Even though the adversary is trying to hurt you, you'll perform almost as well as the best fixed slot in hindsight.

### Answer

By using **Exp3**, you achieve a regret of $O(\sqrt{T \log K}) = O(\sqrt{10 \cdot 3}) \approx 5.5$ total clicks lost compared to the best slot. A greedy algorithm would lose much more because it's predictable.

---

## Connections

### Related to
- **Minimax**: Exp3 is essentially playing a minimax strategy in a repeated game.
- **No-Regret Learning**: Exp3 is a no-regret algorithm.

---

## Applications

### Industry Context

**Online Advertising (Google Ads)**
Real-world problem: Showing ads to users who might be bots or adversarial clickers.
How game theory applies: If you always show the "Best performing" ad, bots can learn to avoid clicking it (to waste your budget on bad ads). By using an adversarial bandit algorithm, you randomize your ad selection, making it impossible for bots to game the system.

**Cybersecurity (Intrusion Detection)**
Real-world problem: Choosing which network ports to monitor.
How game theory applies: An attacker sees which ports you monitor and attacks the unmonitored ones. This is an adversarial bandit game. You must use Exp3 to randomize your monitoring strategy, ensuring the attacker cannot find a safe "blind spot."

---

## Interview Relevance

### Question Types

**Machine Learning Engineering Interviews**
*   "How would you design an A/B testing system if you suspect some users are trying to manipulate the results?"
*   *Game Theory Angle*: Identify this as an **Adversarial Bandit** problem. Mention that standard A/B testing (UCB) assumes honest users. If users are adversarial, you need **Exp3** to ensure your test results are robust to manipulation.
