
# Private IP vs Public IP

## What is an IP Address?
An IP address is a unique logical address assigned to a device for communication over an IP network.

## Public IP Address
A public IP address is globally routable and is used to communicate over the internet.

Features:
- Assigned by an ISP or cloud provider.
- Globally reachable, subject to firewall rules.
- Used by websites and internet-facing servers.
- Must be globally unique.

## Private IP Address
A private IP address is used inside local networks.

Private IPv4 ranges:

| Class | Private IP Range |
|---|---|
| Class A | 10.0.0.0 – 10.255.255.255 |
| Class B | 172.16.0.0 – 172.31.255.255 |
| Class C | 192.168.0.0 – 192.168.255.255 |

Features:
- Used in LAN networks.
- Not directly routable over the public internet.
- Can be reused in different private networks.
- Usually accesses the internet through NAT.

## Differences

| Public IP | Private IP |
|---|---|
| Globally routable | Locally routable |
| Internet communication | Internal communication |
| Globally unique | Can be reused |
| Assigned by ISP/provider | Assigned manually or through DHCP |

## Commands

Linux:
```bash
ip addr
