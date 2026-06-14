# 1. What is a Computer Network?

## Definition

A computer network is a collection of interconnected devices that communicate with each other to exchange data and share resources using wired or wireless communication channels.

Examples of devices:

* Computers
* Smartphones
* Servers
* Printers
* Routers
* IoT devices

---

## How do computers communicate?

Humans communicate using words transmitted through a medium such as air.

Similarly, computers communicate by sending data through a communication medium such as:

* Ethernet cables
* Optical fiber
* Radio waves (Wi-Fi)

Every message contains information about:

* **Sender**
* **Receiver**
* **Actual data being transmitted**

---

## Network Interface Card (NIC)

A NIC is a hardware component that enables a device to connect to a network.

Functions:

* Provides access to the communication medium.
* Converts data into signals suitable for transmission.
* Stores the device's MAC address.

Examples:

* Ethernet card
* Wireless adapter

---

## MAC Address

MAC (Media Access Control) address is a unique identifier assigned to a NIC.

Characteristics:

* Physical (hardware) address.
* Used for communication within a local network.
* Typically represented in hexadecimal format.

Example:

```
00:1A:2B:3C:4D:5E
```

### MAC Address Size

* 48 bits (6 bytes)
* First 24 bits → Manufacturer Identifier (OUI)
* Last 24 bits → Device Identifier

---

## Collision Avoidance

When multiple devices attempt to transmit simultaneously, data collisions may occur.

Collision avoidance techniques help reduce this problem by coordinating transmissions.

Example:

* Wi-Fi uses CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance).

---

## Placement Focus

### Frequently Asked Questions

1. What is a computer network?
2. What is the purpose of a NIC?
3. What is a MAC address?
4. What is the size of a MAC address?
5. Differentiate between MAC address and IP address.
6. What is collision avoidance?

### Must Remember

* NIC contains the MAC address.
* MAC address = 48 bits.
* MAC addresses operate at the Data Link Layer.
