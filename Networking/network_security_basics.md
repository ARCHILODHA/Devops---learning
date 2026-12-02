# Network Security Basics

## What is Network Security?

Network security refers to policies, technologies, and practices used to protect computer networks from unauthorized access, misuse, attacks, and data theft.

## Main Objectives

### 1. Confidentiality
Ensures that information is accessible only to authorized users.

### 2. Integrity
Ensures that data is not modified without authorization.

### 3. Availability
Ensures that network services and resources remain accessible when required.

These three principles are known as the CIA Triad.

## Common Network Security Threats

### 1. DoS Attack
A Denial of Service attack attempts to make a service unavailable by overwhelming it with traffic or requests.

### 2. DDoS Attack
A Distributed Denial of Service attack uses multiple systems to target a service.

### 3. Man-in-the-Middle Attack
An attacker intercepts communication between two parties.

### 4. Packet Sniffing
Capturing and analyzing network packets.

### 5. IP Spoofing
Creating packets with a forged source IP address.

### 6. DNS Spoofing
Providing false DNS information to redirect users.

## Network Security Tools

| Tool | Purpose |
|---|---|
| Wireshark | Packet analysis |
| Nmap | Network scanning |
| UFW | Firewall management |
| Snort | Intrusion detection |
| OpenVPN | VPN connectivity |
| Suricata | Network threat detection |

## Basic Security Commands

Check firewall status:
```bash
sudo ufw status
