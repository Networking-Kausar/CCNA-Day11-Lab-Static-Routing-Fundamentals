# CCNA-Day11-Lab-Static-Routing-Fundamentals

## Overview

This lab introduces Static Routing, one of the most important routing concepts in networking.

Until now, most labs focused on switching technologies such as VLANs, Trunking, STP, EtherChannel, and DHCP. In this lab, we begin learning how routers communicate with other routers to reach remote networks.

Static routes are manually configured routes that tell a router where to send traffic destined for remote networks.

This lab forms the foundation for:

- Static Routing
- Default Routes
- Floating Static Routes
- OSPF
- Enterprise WAN Connectivity

---

## Objectives

After completing this lab, you will be able to:

- Understand why routing is needed
- Configure router interfaces
- Configure static routes
- Read routing tables
- Verify routing operation
- Test end-to-end connectivity
- Troubleshoot routing issues

---

## Network Topology

```text
PC1 ---- SW1 ---- R1 ===== R2 ---- SW2 ---- PC2
```

---

## Devices Used

- 2 Cisco Routers
- 2 Cisco Switches
- 2 PCs
- Copper Straight-Through Cables

---

## Physical Connections

| Device | Interface | Connected To |
|----------|----------|----------|
| PC1 | Fa0 | SW1 Fa0/1 |
| SW1 | Fa0/24 | R1 G0/0 |
| R1 | G0/1 | R2 G0/1 |
| R2 | G0/0 | SW2 Fa0/24 |
| SW2 | Fa0/1 | PC2 Fa0 |

---

## IP Addressing Plan

### LAN 1

| Device | IP Address |
|----------|----------|
| PC1 | 192.168.1.10 |
| R1 G0/0 | 192.168.1.1 |

Subnet Mask:

```text
255.255.255.0
```

---

### Router-to-Router Link

| Device | IP Address |
|----------|----------|
| R1 G0/1 | 10.10.10.1 |
| R2 G0/1 | 10.10.10.2 |

Subnet Mask:

```text
255.255.255.252
```

---

### LAN 2

| Device | IP Address |
|----------|----------|
| R2 G0/0 | 192.168.2.1 |
| PC2 | 192.168.2.10 |

Subnet Mask:

```text
255.255.255.0
```

---

## Step 1: Configure R1

```bash
enable
configure terminal

interface g0/0
ip address 192.168.1.1 255.255.255.0
no shutdown

interface g0/1
ip address 10.10.10.1 255.255.255.252
no shutdown
```

Verify:

```bash
show ip interface brief
```

---

## Step 2: Configure R2

```bash
enable
configure terminal

interface g0/0
ip address 192.168.2.1 255.255.255.0
no shutdown

interface g0/1
ip address 10.10.10.2 255.255.255.252
no shutdown
```

Verify:

```bash
show ip interface brief
```

---

## Step 3: Configure PC Addressing

### PC1

```text
IP Address: 192.168.1.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.1.1
```

### PC2

```text
IP Address: 192.168.2.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.2.1
```

---

## Test Connectivity Before Static Routes

From PC1:

```bash
ping 192.168.2.10
```

Expected Result:

```text
Failed
```

Reason:

R1 only knows:

```text
192.168.1.0/24
10.10.10.0/30
```

R1 does not know how to reach:

```text
192.168.2.0/24
```

---

## Understanding Routing Tables

Every router maintains a routing table.

When a packet arrives:

```text
Destination Address
        ↓
Check Routing Table
        ↓
Find Best Route
        ↓
Forward Packet
```

If no route exists:

```text
Packet Dropped
```

---

## View Routing Table

On R1:

```bash
show ip route
```

Expected:

```text
C 192.168.1.0/24
C 10.10.10.0/30
```

C means:

```text
Connected Route
```

---

## Step 4: Configure Static Route on R1

Tell R1 how to reach LAN 2.

```bash
ip route 192.168.2.0 255.255.255.0 10.10.10.2
```

Meaning:

```text
To reach 192.168.2.0/24

Send packets to:

10.10.10.2
```

---

## Step 5: Configure Static Route on R2

Tell R2 how to reach LAN 1.

```bash
ip route 192.168.1.0 255.255.255.0 10.10.10.1
```

Meaning:

```text
To reach 192.168.1.0/24

Send packets to:

10.10.10.1
```

---

## Verify Static Routes

On R1:

```bash
show ip route
```

Expected:

```text
S 192.168.2.0/24
```

On R2:

```bash
show ip route
```

Expected:

```text
S 192.168.1.0/24
```

S means:

```text
Static Route
```

---

## Test End-to-End Connectivity

From PC1:

```bash
ping 192.168.2.10
```

Expected Result:

```text
Success
```

---

## Packet Flow

### Request

```text
PC1
 ↓
R1
 ↓
Static Route
 ↓
R2
 ↓
PC2
```

### Reply

```text
PC2
 ↓
R2
 ↓
Static Route
 ↓
R1
 ↓
PC1
```

---

## Verification Commands

### View Routing Table

```bash
show ip route
```

### View Interfaces

```bash
show ip interface brief
```

### Verify Neighbor Reachability

```bash
ping 10.10.10.2
```

### Verify End-to-End Connectivity

```bash
ping 192.168.2.10
```

---

## Troubleshooting Scenario 1

### Wrong Next-Hop Address

Incorrect:

```bash
ip route 192.168.2.0 255.255.255.0 10.10.10.99
```

Result:

- Route fails
- Ping fails

Solution:

```bash
ip route 192.168.2.0 255.255.255.0 10.10.10.2
```

---

## Troubleshooting Scenario 2

### Router Interface Shutdown

```bash
interface g0/1
shutdown
```

Result:

- Routers cannot communicate

Solution:

```bash
no shutdown
```

---

## Troubleshooting Scenario 3

### Wrong Default Gateway on PC

Incorrect:

```text
192.168.1.254
```

Correct:

```text
192.168.1.1
```

Result:

- PC cannot reach remote networks

---

## Troubleshooting Scenario 4

### Missing Route on One Router

Configure static route only on R1.

Do not configure static route on R2.

Result:

```text
Request reaches destination

Reply never returns
```

This demonstrates the importance of two-way routing.

---

## Mini Challenge

Build the topology without looking at the guide.

### Addressing

#### LAN 1

```text
172.16.1.0/24
```

#### Router Link

```text
10.1.1.0/30
```

#### LAN 2

```text
172.16.2.0/24
```

### Tasks

1. Configure all router interfaces
2. Configure PC addressing
3. Configure static routes
4. Verify connectivity
5. Draw packet flow

---

## Skills Learned

- Directly Connected Networks
- Routing Table Fundamentals
- Static Routing
- Next-Hop Configuration
- Route Verification
- End-to-End Connectivity Testing
- Routing Troubleshooting

---

## Conclusion

This lab introduced static routing and demonstrated how routers learn about remote networks. Static routes allow network administrators to manually define paths between networks and form the foundation for more advanced routing technologies.

---

## Next Lab

### Day 12 – Default Route and Gateway of Last Resort

Topics:

- Default Routes
- Gateway of Last Resort
- Route Selection Process
- Internet-Style Routing
- Route Verification
- Troubleshooting Default Routes

---

## Author

Muhammad Kausar

CCNA Enterprise Networking Lab Series
