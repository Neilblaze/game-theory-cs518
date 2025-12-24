# Network Formation Games

- **Prerequisites**: **Nash Equilibrium**, **Graph Theory**
- **Related Notes**: **Price of Anarchy** | **Small World Networks** | **Centrality**
- **Interview priority**: High (Social Networks / Infra / Crypto)
- **Tagged Companies**: Meta (Facebook), LinkedIn, Akamai, Ethereum (P2P layer)
- **Last updated**: 24-12-2025

---

## Overview

A **Network Formation Game** is a game where rational agents decide which connections (links) to form with other agents. Forming a link is usually **costly** (time, money, or effort), but being part of a network is **beneficial** (access to information, resources, or faster connectivity).

This models how the Internet was built, how social groups form, and how "Peer-to-Peer" (P2P) networks organize themselves.

## The Trade-off: Cost vs. Distance

The most standard model (The **Global Connectivity Game**) features:
- **Players**: Nodes in a graph.
- **Goal**: Minimize the sum of **Link Costs** and **Distance Costs**.
- **Distance Cost**: The shortest path distance to all other players in the resulting network.

$$Cost_i = (\text{Number of links player } i \text{ paid for}) \times \alpha + \sum_{j \neq i} Dist(i, j)$$

Where $\alpha$ is the cost of building one link.

## Key Theoretical Results

### 1. The Stability of the Star Network
For a wide range of costs $\alpha$, the **Star Network** (everyone connected to one central hub) is a Nash Equilibrium. 
- The hub pays for many links but has a distance of 1 to everyone.
- The "leaves" pay for one link and get a distance of 1 to the hub and 2 to everyone else.

### 2. Efficiency vs. Stability
The network that is best for society (The **Social Optimum**) is often a Star or a Complete Graph. However, selfish players might form a highly inefficient "Line" network or leave some components disconnected.

### 3. The Price of Anarchy in Networks
The PoA can be very high in network formation. If link costs are high, selfish players might refuse to build redundant links, making the network extremely fragile (if one node fails, the network splits).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
