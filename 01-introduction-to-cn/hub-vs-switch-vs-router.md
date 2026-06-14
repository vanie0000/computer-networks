# 3. Hub, Switch, and Router

## Hub

A hub is a basic networking device that broadcasts incoming data to all connected devices.

Working:

* Receives data.
* Sends it to every connected device.

Characteristics:

* Operates at the Physical Layer (Layer 1).
* Does not maintain addressing information.
* Causes unnecessary traffic.

Advantages:

* Simple.
* Inexpensive.

Disadvantages:

* High collision domain.
* Low efficiency.

---

## Switch

A switch forwards data only to the intended device.

Working:

* Learns MAC addresses.
* Maintains a MAC address table.
* Sends frames only to the correct port.

Characteristics:

* Operates at the Data Link Layer (Layer 2).
* Reduces collisions.
* Improves bandwidth utilization.

Advantages:

* Better performance than hubs.
* Increased security compared to hubs.

Disadvantages:

* More expensive than hubs.

---

## Router

A router connects different networks together.

Working:

* Uses IP addresses.
* Maintains routing tables.
* Determines the best path for forwarding packets.

Characteristics:

* Operates at the Network Layer (Layer 3).
* Separates broadcast domains.
* Can perform filtering and NAT.

Advantages:

* Efficient routing.
* Improved security.
* Inter-network communication.

Disadvantages:

* Higher cost and complexity.

---

## Comparison

| Feature           | Hub       | Switch               | Router   |
| ----------------- | --------- | -------------------- | -------- |
| OSI Layer         | Layer 1   | Layer 2              | Layer 3  |
| Address Used      | None      | MAC                  | IP       |
| Forwarding Method | Broadcast | Selective forwarding | Routing  |
| Collision Domain  | Shared    | Separate per port    | Separate |
| Broadcast Domain  | One       | One                  | Multiple |

---

## Placement Focus

### Frequently Asked Questions

1. Differentiate between hub, switch, and router.
2. Which device uses MAC addresses?
3. Which device uses IP addresses?
4. At which OSI layer does a switch operate?
5. Why are switches preferred over hubs?

### Must Remember

* Hub → Layer 1
* Switch → Layer 2
* Router → Layer 3
