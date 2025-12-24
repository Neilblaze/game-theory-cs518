## Worked Example: Solving a 2x2 Zero-Sum Matrix Game

### Problem Statement

Consider a zero-sum game with the following payoff matrix for **Player 1** (The Row Player). Player 2 (The Column Player) wants to minimize these values.

| | C1 | C2 |
| :--- | :---: | :---: |
| **R1** | 4 | -2 |
| **R2** | -1 | 3 |

Does this game have a **Saddle Point**? If not, what is the **Mixed Strategy Equilibrium** and the **Value of the Game**?

### Solution

**Step 1: Check for a Saddle Point (Pure Strategy equilibrium)**
- Row Minima: $min(4, -2) = \mathbf{-2}$, $min(-1, 3) = \mathbf{-1}$.
- Max of Row Minima (**Maximin**): $\mathbf{-1}$.
- Column Maxima: $max(4, -1) = \mathbf{4}$, $max(-2, 3) = \mathbf{3}$.
- Min of Column Maxima (**Minimax**): $\mathbf{3}$.

Since Maximin (-1) $\neq$ Minimax (3), there is **no Saddle Point**. We must look for a Mixed Strategy.

**Step 2: Player 1's Mixed Strategy ($p, 1-p$)**
Player 1 chooses $p$ such that Player 2 is indifferent between C1 and C2.
- Expected payoff if P2 plays C1: $4p - 1(1-p)$
- Expected payoff if P2 plays C2: $-2p + 3(1-p)$

Set them equal:
$4p - 1 + p = -2p + 3 - 3p$
$5p - 1 = -5p + 3$
$10p = 4 \implies \mathbf{p = 0.4}$.

**Step 3: Player 2's Mixed Strategy ($q, 1-q$)**
Player 2 chooses $q$ such that Player 1 is indifferent between R1 and R2.
- Expected payoff if P1 plays R1: $4q - 2(1-q)$
- Expected payoff if P1 plays R2: $-1q + 3(1-q)$

Set them equal:
$4q - 2 + 2q = -q + 3 - 3q$
$6q - 2 = -4q + 3$
$10q = 5 \implies \mathbf{q = 0.5}$.

**Step 4: Calculate the Value of the Game ($V$)**
Plug $p=0.4$ into either equation from Step 2:
$V = 5(0.4) - 1 = 2 - 1 = \mathbf{1}$.

### Answer

- **Player 1 Strategy**: Play R1 40% of the time, R2 60% of the time.
- **Player 2 Strategy**: Play C1 50% of the time, C2 50% of the time.
- **Value of the Game**: **1**. 
This means Player 1 has a slight advantage. On average, they will win 1 unit per round if both play optimally.

---

## Connections

### Related to
- **Minimax Theorem**: The guarantee that such an equilibrium exists.
- **Mixed Strategy**: Necessary because the game has no "pure" stable point.

---

## Applications

### Industry Context

**Sports Betting (Oddsmaking)**
Real-world problem: Setting a line for a football game.
How game theory applies: The bookie wants to set the line (The "Value") such that they are indifferent to which side wins (The "Mixed Strategy" of the public). If too much money is on one side, they shift the line to reach a new zero-sum equilibrium where their risk is zero.

**Cybersecurity (Attacker vs. Defender)**
Real-world problem: An attacker chooses which port to scan; a defender chooses which port to monitor.
How game theory applies: This is a zero-sum game. If the defender always monitors Port 80, the attacker will scan Port 443. The defender's optimal strategy is to randomize their monitoring according to the "Value" (risk) of each port.

---

## Interview Relevance

### Question Types

**Quant / Trading Interviews**
*   "I have a game where I pay you the difference between our dice rolls. Is this zero-sum? What's your strategy?"
*   *Answer*: Yes, it's a zero-sum (constant-sum) game. The strategy is to play the **Expected Value**. If the dice are fair, the value is 0. If you can "load" your dice (cheat/signal), you are changing the payoffs and must find the new minimax strategy.
