
# Default Gateway

## What is a Default Gateway?

A default gateway is a networking device, usually a router, that forwards traffic from a local network to other networks.

It acts as an entry and exit point for communication outside the local network.

## Example

Suppose:

Computer IP: 192.168.1.10
Default Gateway: 192.168.1.1

When the computer wants to access a website outside its local network, it sends the packet to the default gateway.

The router then forwards the packet toward its destination.

## Working

1. A device generates a packet.
2. It checks whether the destination belongs to its local network.
3. If the destination is outside the local network, the packet is sent to the default gateway.
4. The router checks its routing table.
5. The packet is forwarded toward the destination.

## Check Default Gateway

Linux:
```bash
ip route
