# Enterprise Network Design and Routing Protocol Comparison

**Cisco Packet Tracer | Static Routing | RIP v2 | OSPF | IPv4**

## Project Overview

Designed and simulated a three-router enterprise network connecting three independent LANs using Cisco Packet Tracer. Implemented and compared three routing approaches — Static Routing, RIP version 2 and OSPF — to understand route configuration, route learning, routing-table behaviour and network recovery during link failures.

The project demonstrates how enterprise networks establish communication between different LANs and how dynamic routing protocols help maintain connectivity when network links fail.

## Network Topology

The simulated enterprise network consists of three interconnected departments:

| Department | Router | Switch | Network Address |
|---|---|---|---|
| Head Office | HQ-Router (R1) | HQ-Switch (S1) | `192.168.10.0/24` |
| Finance Branch | FIN-Router (R2) | FIN-Switch (S2) | `192.168.20.0/24` |
| IT Branch | IT-Router (R3) | IT-Switch (S3) | `192.168.30.0/24` |

Each LAN contains two end devices. The three routers are interconnected through point-to-point links, forming a triangular topology with multiple possible paths between networks.

### Topology Overview

![Enterprise Network Topology](assests/EnterpriseNetwork_Topology.jpeg)

*Illustrative network architecture. The Packet Tracer implementation is the source of truth for device connections and configurations.*

## IP Addressing Scheme

### LAN Interfaces

| Router | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | G0/0 | `192.168.10.1` | `255.255.255.0` |
| R2 | G0/1 | `192.168.20.1` | `255.255.255.0` |
| R3 | G0/2 | `192.168.30.1` | `255.255.255.0` |

### Router-to-Router Links

| Connection | First Router Interface / IP | Second Router Interface / IP | Network |
|---|---|---|---|
| R1 ↔ R2 | R1 G0/1 – `10.0.12.1` | R2 G0/0 – `10.0.12.2` | `10.0.12.0/30` |
| R1 ↔ R3 | R1 G0/2 – `10.0.13.1` | R3 G0/0 – `10.0.13.2` | `10.0.13.0/30` |
| R2 ↔ R3 | R2 G0/2 – `10.0.23.1` | R3 G0/1 – `10.0.23.2` | `10.0.23.0/30` |

### End Device Addressing

| Device | IP Address | Default Gateway |
|---|---|---|
| PC1 | `192.168.10.10` | `192.168.10.1` |
| PC2 | `192.168.10.11` | `192.168.10.1` |
| PC3 | `192.168.20.10` | `192.168.20.1` |
| PC4 | `192.168.20.11` | `192.168.20.1` |
| PC5 | `192.168.30.10` | `192.168.30.1` |
| PC6 | `192.168.30.11` | `192.168.30.1` |

## Routing Implementations

### 1. Static Routing

Configured static routes on all three routers to enable communication between the remote LANs.

**Configuration example (R1):**

```bash
ip route 192.168.20.0 255.255.255.0 10.0.12.2
ip route 192.168.30.0 255.255.255.0 10.0.13.2
```

**Observations:**

- Routes were manually configured using next-hop IP addresses.
- Verified remote network reachability through routing tables and ping tests.
- Simulated a link failure by shutting down an interface.
- Observed that communication failed because no backup static route had been configured.

### 2. RIP Version 2

Removed static routes and configured RIP v2 to enable dynamic route exchange between routers.

**Configuration example (R1):**

```bash
router rip
version 2
no auto-summary
network 10.0.0.0
network 192.168.10.0
```

**Observations:**

- Enabled dynamic route advertisement between routers.
- Used RIP v2 with classless routing support.
- Verified learned routes using the `R` route code.
- Simulated a router-link failure.
- Observed RIP selecting an alternative path through R3 after route convergence.
- Verified that end-to-end communication was restored through the alternate route.

### 3. OSPF

Replaced RIP with OSPF and configured all three routers in Area 0.

**Configuration example (R1):**

```bash
router ospf 1
network 192.168.10.0 0.0.0.255 area 0
network 10.0.12.0 0.0.0.3 area 0
network 10.0.13.0 0.0.0.3 area 0
```

**Observations:**

- Configured OSPF using process ID 1 and Area 0.
- Established OSPF neighbor adjacencies between connected routers.
- Verified neighbor states using `show ip ospf neighbor`.
- Examined dynamically learned routes using the `O` route code.
- Tested link failure and alternative-path recovery.
- Verified network connectivity after route convergence.

## Routing Protocol Comparison

| Feature | Static Routing | RIP v2 | OSPF |
|---|---|---|---|
| Routing type | Manual | Distance Vector | Link State |
| Route configuration | Administrator configured | Dynamically learned | Dynamically learned |
| Metric | No dynamic metric | Hop Count | Cost |
| Default Administrative Distance | 1 | 120 | 110 |
| Network recovery | Requires configured backup route | Route convergence | Route recalculation |
| Route table code | S | R | O |

## Verification and Troubleshooting

Used Cisco IOS commands to inspect interfaces, routing information, protocol configuration and neighbor relationships.

| Command | Purpose |
|---|---|
| `show ip interface brief` | Check interface status and IP addresses |
| `show ip route` | Inspect the routing table |
| `show ip protocols` | Verify active routing protocols |
| `show ip ospf neighbor` | Check OSPF neighbor relationships |
| `ping <destination-ip>` | Test end-to-end connectivity |
| `shutdown` | Simulate an interface/link failure |
| `no shutdown` | Restore an interface |

## Key Concepts Demonstrated

- Enterprise network topology design
- IPv4 addressing and subnetting (`/24` and `/30`)
- Router and switch connectivity
- Static route configuration
- Dynamic routing using RIP v2 and OSPF
- Routing-table interpretation
- OSPF neighbor adjacency and Area 0
- RIP hop-count-based path selection
- Network redundancy and alternate-path selection
- Routing convergence and troubleshooting
- End-to-end connectivity verification using ICMP

## Tools and Technologies

- **Cisco Packet Tracer** – Network design and simulation
- **Cisco IOS CLI** – Router configuration and troubleshooting
- **IPv4** – Network addressing
- **Static Routing, RIP v2 and OSPF** – Routing implementations

## Project Outcomes

Successfully implemented three routing approaches on the same enterprise network topology and compared their routing behaviour.

The project provided practical experience in configuring routers, interpreting routing tables, verifying protocol operation, troubleshooting connectivity issues and understanding how dynamic routing protocols respond to network-link failures.

## Repository Structure

```text
Enterprise-Network-Routing/
│
├── assets/
│   └── enterprise-network-topology.png
│
├── Static-Routing/
│   └── Enterprise_Network_Static_Routing.pkt
│
├── RIP-v2/
│   └── Enterprise_Network_RIP_v2.pkt
│
├── OSPF/
│   └── Enterprise_Network_OSPF.pkt
│
└── README.md
```
