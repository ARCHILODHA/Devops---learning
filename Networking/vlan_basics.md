
# VLAN Basics

## What is VLAN?

VLAN stands for Virtual Local Area Network.

It is a logical network created within a physical network.

VLANs allow administrators to divide a single physical switch network into multiple isolated broadcast domains.

## Why Use VLAN?

- Improves network security.
- Reduces unnecessary broadcast traffic.
- Separates departments.
- Simplifies network management.
- Improves network organization.

## Example

Consider an organization with three departments:

| Department | VLAN ID |
|---|---|
| HR | 10 |
| IT | 20 |
| Finance | 30 |

Even if all departments use the same physical switch infrastructure, VLANs logically separate their traffic.

## Types of VLAN

### 1. Default VLAN
The VLAN assigned to switch ports by default.

### 2. Data VLAN
Carries regular user data traffic.

### 3. Management VLAN
Used to manage network devices.

### 4. Voice VLAN
Used for IP telephone traffic.

### 5. Native VLAN
Carries untagged traffic on an IEEE 802.1Q trunk.

## VLAN Port Types

### Access Port
- Carries traffic for one VLAN.
- Commonly connects end-user devices.

### Trunk Port
- Carries traffic for multiple VLANs.
- Commonly connects switches.

## VLAN Tagging

IEEE 802.1Q is used to identify VLAN information in Ethernet frames.

## Key Points
- VLAN creates logical network segmentation.
- VLANs reduce broadcast domains.
- Communication between different VLANs generally requires Layer 3 routing.
