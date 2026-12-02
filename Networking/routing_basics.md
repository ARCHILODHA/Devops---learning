
# Routing Basics

## What is Routing?

Routing is the process of selecting a path for data packets to travel from a source network to a destination network.

Routers perform routing using routing tables.

## How Routing Works

1. A router receives a packet.
2. It examines the destination IP address.
3. It checks its routing table.
4. It selects the best matching route.
5. It forwards the packet to the next hop.

## Routing Table

A routing table contains information about available network paths.

Important fields:

| Field | Description |
|---|---|
| Destination | Destination network |
| Gateway | Next-hop router |
| Interface | Network interface |
| Metric | Route preference value |

## Types of Routing

### 1. Static Routing
Routes are manually configured by network administrators.

Advantages:
- Simple for small networks.
- Predictable routing.
- No routing protocol overhead.

### 2. Dynamic Routing
Routers automatically exchange routing information using routing protocols.

Examples:
- OSPF
- BGP
- RIP
- EIGRP

## Check Routing Table

Linux:
```bash
ip route
