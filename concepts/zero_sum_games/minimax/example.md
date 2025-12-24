## Worked Example: Minimax in a Zero-Sum Game Tree

### Problem Statement

In a two-player board game, the current state has the following game tree (showing Player 1's payoffs at the leaves). Player 1 (MAX) wants to maximize the result, and Player 2 (MIN) wants to minimize it.

- **Root Node (MAX)**
    - **Branch A (MIN)**
        - Leaf 1: **10**
        - Leaf 2: **5**
    - **Branch B (MIN)**
        - Leaf 3: **7**
        - Leaf 4: **20**

What is the Minimax value of the root node?

### Solution

**Step 1: Evaluate the MIN nodes (Player 2's turn)**
Player 2 looks at the leaves and picks the smallest value.
- **Node A**: $min(10, 5) = \mathbf{5}$.
- **Node B**: $min(7, 20) = \mathbf{7}$.

**Step 2: Evaluate the MAX node (Player 1's turn)**
Player 1 looks at the values passed up by Player 2 and picks the largest.
- **Root**: $max(5, 7) = \mathbf{7}$.

### Answer

The **Value of the Game** at this state is **7**.
- Player 1 should choose **Branch B**.
- Player 2 will then choose **Leaf 3**.
Even though Branch B has the highest potential payoff (20 at Leaf 4), Player 1 knows that a rational Player 2 will never let them reach it. Therefore, 7 is the "Safe" value.

---

## Connections

### Related to
- **Backward Induction**: The process of solving a tree from bottom to top.
- **Alpha-Beta Pruning**: A technique to skip evaluating branches that cannot affect the final minimax result.

---

## Applications

### Industry Context

**Chess Engines (Stockfish)**
Real-world problem: Evaluating millions of board positions.
How game theory applies: Stockfish uses a deep Minimax search. It assumes both players will play perfectly. It assigns a "Centipawn" score to leaves and uses Minimax to find the best move. Because the tree is too large to solve completely, it uses a "Heuristic" value at a certain depth.

**High-Frequency Trading (Adversarial Order Flow)**
Real-world problem: You want to buy 10,000 shares without the price moving against you.
How game theory applies: There are "Predatory Algorithms" watching the tape. If they see your order, they will "MIN" your profit by driving up the price. You must use a "MAX" strategy (like a hidden iceberg order) to minimize the impact they can have on your execution.

---

## Interview Relevance

### Question Types

**Software Engineering Interviews (Algorithms)**
*   "Implement a function to find the winner of a game represented by a tree."
*   *Solution*: This is a recursive **Minimax** implementation. 
```python
def minimax(node, is_max):
    if node.is_leaf(): return node.value
    if is_max:
        return max(minimax(child, False) for child in node.children)
    else:
        return min(minimax(child, True) for child in node.children)
```
*   *Follow-up*: "How can you make it faster?"
*   *Answer*: Alpha-Beta pruning!
