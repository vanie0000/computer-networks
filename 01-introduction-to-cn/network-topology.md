# Network Topology

## What is Network Topology?

Network topology refers to the physical or logical arrangement of nodes and links in a computer network.

It determines how devices are connected and how data flows between them.

---

# 1. Bus Topology

## Structure

* A single communication cable called the **backbone cable (bus)** connects all devices.
* Each node is attached to this main cable.
* **Terminators** are placed at both ends of the cable to absorb signals and prevent reflection.

## Working

When a node transmits data, the signal travels through the entire bus. Only the intended receiver accepts the data; other devices ignore it.

## Advantages

* Easy to install.
* Requires less cable than star topology.
* Easy to extend for small networks.
* Cost-effective.

## Disadvantages

* High chance of data collisions.
* Performance degrades as the number of devices increases.
* Difficult fault diagnosis.
* Failure of the backbone cable brings down the entire network.

---

# 2. Ring Topology

## Structure

* Each device is connected to exactly two neighboring devices.
* The network forms a closed loop.

## Working (Token Passing)

* A special frame called a **token** circulates around the ring.
* Only the device possessing the token can transmit data.
* After transmission, the token is released back into the ring.

## Advantages

* Equal access to the network for all nodes.
* No collisions due to token passing.
* Predictable performance under heavy load.

## Disadvantages

* Failure of a single node or link can disrupt the entire network.
* Adding or removing devices can affect the network.
* Troubleshooting can be difficult.

---

# 3. Star Topology

## Structure

* All devices connect to a central networking device.
* Modern networks typically use a **switch** as the central device (older implementations used hubs).

## Working

Data sent by one device first reaches the central device, which then forwards it to the intended recipient.

## Advantages

* Easy to install and manage.
* Easy fault detection and isolation.
* Failure of one node does not affect other nodes.
* Scalable.

## Disadvantages

* Failure of the central device causes the entire network to fail.
* Requires more cable than bus topology.
* Higher installation cost.

---

# 4. Mesh Topology

## Structure

Every node is directly connected to every other node.

### Number of Links in a Full Mesh

For n nodes:

\frac{n(n-1)}{2}

## Advantages

* Highly reliable.
* Excellent fault tolerance.
* Easy fault diagnosis.
* Multiple paths exist between devices, reducing transmission delays caused by failures.

## Disadvantages

* Expensive due to large cable requirements.
* Complex installation and maintenance.
* Difficult to scale.

## Applications

* Military communication systems.
* Critical backbone networks.

---

# 5. Tree Topology

## Structure

* Hierarchical topology.
* Combination of star topologies connected through a backbone.
* Consists of root nodes, intermediate nodes, and leaf nodes.

## Advantages

* Easy expansion.
* Better fault isolation than bus topology.
* Failure in one subtree generally does not affect other subtrees.

## Disadvantages

* Failure of the root node or backbone can affect a major portion of the network.
* Complex cabling.
* Higher implementation cost.

---

# Comparison of Topologies

| Topology | Cost      | Reliability | Scalability | Fault Tolerance |
| -------- | --------- | ----------- | ----------- | --------------- |
| Bus      | Low       | Low         | Moderate    | Poor            |
| Ring     | Moderate  | Moderate    | Moderate    | Poor            |
| Star     | Moderate  | High        | High        | Moderate        |
| Mesh     | Very High | Very High   | Low         | Excellent       |
| Tree     | High      | High        | High        | Moderate        |

---

# Placement Focus

## Frequently Asked Questions

1. What is network topology?
2. Differentiate between bus and star topology.
3. Why are terminators used in bus topology?
4. Explain token passing in ring topology.
5. Why is mesh topology considered highly reliable?
6. What is the formula for the number of links in a full mesh network?
7. Which topology is commonly used in modern LANs?

## Must Remember

* Bus → Terminators.
* Ring → Token Passing.
* Star → Central switch.
* Mesh → Maximum reliability.
* Tree → Hierarchical structure.
