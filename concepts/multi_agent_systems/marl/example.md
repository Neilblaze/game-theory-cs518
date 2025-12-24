## Worked Example: Training a 2-Player Tag Game

### Problem Statement

You are training two AI agents, **Runner** and **Chaser**, in a 2D grid.
- **Chaser** gets +1 if it touches the Runner.
- **Runner** gets -1 if it is touched.
- This is a continuous **Zero-Sum Game**.

Initially, both agents move randomly. 
Describe the "Cycles of Learning" that occur during MARL training.

### Solution

**Phase 1: The Chaser Learns**
The Chaser discovers that moving toward the "Randomly moving" Runner leads to rewards. The Chaser develops a "Direct Chase" strategy.

**Phase 2: The Runner Adapts**
Now that the Chaser is aggressive, the Runner's "Random" strategy leads to a -1 payoff every time. The Runner discovers that moving *away* from the Chaser's current position increases survival time. The Runner develops an "Evasion" strategy.

**Phase 3: The Chaser Predicts**
The "Direct Chase" no longer works because the Runner moves away. The Chaser now learns to **Intercept**—moving toward where the Runner *will be* in 2 seconds.

**Phase 4: The Cycle (Non-Stationarity)**
The Runner then has to learn to "Juke" (change direction suddenly). This cycle continues. If the learning rate is too high, the agents might "Forget" how to handle old strategies, leading to **Learning Oscillations**.

### Answer

This is the core of MARL. The agents act as each other's "Curriculum." To ensure they reach a stable **Nash Equilibrium** (where the Chaser intercepts optimally and the Runner jukes optimally), we often use **Replay Buffers** containing strategies from many different phases of training, preventing the agents from specializing too much on only the *current* version of their opponent.

---

## Connections

### Related to
- **Zero-Sum Games**: The fundamental mathematical structure of this example.
- **Minimax Theorem**: The goal state of the training process.

---

## Applications

### Industry Context

**Warehouse Robotics (Amazon Robotics)**
Real-world problem: Hundreds of robots moving pallets in a warehouse without crashing.
How game theory applies: This is a cooperative MARL problem. The robots must learn to "Yield" to each other at intersections. If they are selfish, they reach a deadlock (Nash Equilibrium with 0 throughput). Through MARL, they learn a "Traffic Protocol" that maximizes the group payoff (Social Welfare).

**Autonomous Traffic (Waymo)**
Real-world problem: A self-driving car merging onto a busy highway.
How game theory applies: The car must predict how the human drivers (other agents) will respond to its merge. It uses a MARL-based model to simulate: "If I speed up, will the car in the lane slow down for me (Cooperate) or speed up to block me (Defect)?"

---

## Interview Relevance

### Question Types

**Machine Learning Engineer Interviews**
*   "What is the difference between single-agent RL and multi-agent RL?"
*   *Solution*: Focus on **Non-Stationarity**. In single-agent, the transition probability $P(s' | s, a)$ is fixed. In multi-agent, $P(s' | s, a_1, a_2 \ldots)$ is fixed, but from the perspective of Agent 1, the environment moves because $a_2$ is changing. Discuss how algorithms like **MAPPO** or **MADDPG** address this by using centralized critics.
