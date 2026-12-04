# Single-Area OSPF Dynamic Routing

## 📘 Lab Overview

This lab demonstrates the implementation of Open Shortest Path First version 2 (OSPFv2) in a redundant enterprise network using Cisco Packet Tracer and Cisco IOS. The network consists of a headquarters and four branch offices, each with its own local area network (LAN), interconnected by six point-to-point serial wide area network (WAN) links.

All participating router interfaces belong to OSPF area 0. Routers dynamically exchange link-state information and calculate the lowest-cost paths to remote networks without relying on static routes or default route propagation.

### Objectives

- Design and configure a redundant five-router IPv4 network.
- Apply Variable Length Subnet Masking (VLSM) and calculate wildcard masks.
- Configure Ethernet interfaces, serial interfaces, DCE clocking and end-device addressing.
- Implement single-area OSPFv2 and establish neighbour adjacencies.
- Interpret dynamically learnt routes, administrative distance and cumulative path cost.
- Understand convergence, alternative paths and equal-cost multipath routing (ECMP).

## 🌐 Network Topology

```mermaid
flowchart TD
    subgraph A0["OSPF Area 0"]
        R1["R1 — Headquarters"]
        R2["R2 — Branch B"]
        R3["R3 — Branch C"]
        R4["R4 — Branch D"]
        R5["R5 — Branch E"]
        R1 ---|"WAN 1: 10.0.0.0/30"| R2
        R1 ---|"WAN 2: 10.0.0.4/30"| R3
        R2 ---|"WAN 3: 10.0.0.8/30"| R3
        R2 ---|"WAN 4: 10.0.0.12/30"| R4
        R3 ---|"WAN 5: 172.16.20.0/30"| R5
        R4 ---|"WAN 6: 10.0.0.16/30"| R5
        R1 ---|"192.168.100.128/25"| SW1[SW1] --- PCA[PC-A]
        R2 ---|"172.16.32.0/20"| SW2[SW2] --- PCB[PC-B]
        R3 ---|"192.168.100.64/27"| SW3[SW3] --- PCC[PC-C]
        R4 ---|"192.168.15.192/26"| SW4[SW4] --- PCD[PC-D]
        R5 ---|"192.168.100.0/28"| SW5[SW5] --- PCE[PC-E]
    end
```

R1 represents the headquarters. R2 and R3 each have three WAN connections, whilst R4 and R5 provide additional paths between branches. Each router serves a separate LAN through its Gigabit Ethernet interface.

### Required Devices

| Device | Model or type | Quantity | Purpose |
|---|---|---:|---|
| Router | Cisco 1941 | 5 | IPv4 routing and OSPF |
| Switch | Cisco 2960 | 5 | Local Ethernet connectivity |
| Serial module | HWIC-2T | 10 | Serial WAN interfaces |
| End device | PC-PT | 5 | End-to-end communication |
| Ethernet cable | Copper straight-through | 10 | LAN connections |
| Serial cable | DCE/DTE | 6 | WAN connections |

Each router is equipped with **two HWIC-2T modules**, providing four serial interfaces per router.

| Module slot | Available serial interfaces |
|---|---|
| Slot 0 | `Serial0/0/0`, `Serial0/0/1` |
| Slot 1 | `Serial0/1/0`, `Serial0/1/1` |

R1, R4 and R5 use two serial interfaces each. R2 and R3 use three each.

### LAN Connections

All LAN connections use copper straight-through cables.

| LAN | Router port | Switch uplink | Switch access port | PC port |
|---|---|---|---|---|
| A | R1 G0/0 | SW1 G0/1 | SW1 F0/1 | PC-A F0 |
| B | R2 G0/0 | SW2 G0/1 | SW2 F0/1 | PC-B F0 |
| C | R3 G0/0 | SW3 G0/1 | SW3 F0/1 | PC-C F0 |
| D | R4 G0/0 | SW4 G0/1 | SW4 F0/1 | PC-D F0 |
| E | R5 G0/0 | SW5 G0/1 | SW5 F0/1 | PC-E F0 |

### WAN Connections

| WAN | Network/prefix | DCE interface | DTE interface |
|---|---|---|---|
| WAN 1 | `10.0.0.0/30` | R1 S0/0/0 | R2 S0/0/0 |
| WAN 2 | `10.0.0.4/30` | R1 S0/0/1 | R3 S0/0/0 |
| WAN 3 | `10.0.0.8/30` | R2 S0/0/1 | R3 S0/0/1 |
| WAN 4 | `10.0.0.12/30` | R2 S0/1/0 | R4 S0/0/0 |
| WAN 5 | `172.16.20.0/30` | R3 S0/1/0 | R5 S0/0/0 |
| WAN 6 | `10.0.0.16/30` | R4 S0/0/1 | R5 S0/0/1 |

The DCE endpoint supplies clocking for each serial link. The lab uses a clock rate of 64,000 bits per second at the designated DCE endpoints.

## 🧮 IP Addressing and Subnetting

The addressing scheme consists of eleven non-overlapping private IPv4 subnets. Each LAN requires at least two host addresses for this implementation (one router interface and one PC), whilst each WAN requires two addresses, one per endpoint. The larger LAN prefixes provide additional addressing capacity.

### Subnetting Method

For a CIDR prefix of length `n`:

- Host bits = `32 − n`.
- Total addresses = `2^(32 − n)`.
- Usable addresses = `2^(32 − n) − 2` for the conventional subnets used here.
- The network address is the first address of the subnet; the broadcast address is the last.
- The usable range extends from the network address plus one to the broadcast address minus one.
- The wildcard mask is calculated by subtracting each subnet mask octet from 255.

For example, LAN B (`172.16.32.0/20`) has 12 host bits, a subnet mask of `255.255.240.0` and 4,094 usable addresses. Its wildcard mask is calculated as follows:

```text
  255.255.255.255
- 255.255.240.0
-----------------
    0.  0. 15.255
```

### Subnet Masks and Capacity

| Network | Network address/CIDR | Subnet mask | Required hosts (minimum) | Usable addresses | Wildcard mask |
|---|---|---|---:|---:|---|
| LAN A | `192.168.100.128/25` | `255.255.255.128` | 2 | 126 | `0.0.0.127` |
| LAN B | `172.16.32.0/20` | `255.255.240.0` | 2 | 4,094 | `0.0.15.255` |
| LAN C | `192.168.100.64/27` | `255.255.255.224` | 2 | 30 | `0.0.0.31` |
| LAN D | `192.168.15.192/26` | `255.255.255.192` | 2 | 62 | `0.0.0.63` |
| LAN E | `192.168.100.0/28` | `255.255.255.240` | 2 | 14 | `0.0.0.15` |
| WAN 1 | `10.0.0.0/30` | `255.255.255.252` | 2 | 2 | `0.0.0.3` |
| WAN 2 | `10.0.0.4/30` | `255.255.255.252` | 2 | 2 | `0.0.0.3` |
| WAN 3 | `10.0.0.8/30` | `255.255.255.252` | 2 | 2 | `0.0.0.3` |
| WAN 4 | `10.0.0.12/30` | `255.255.255.252` | 2 | 2 | `0.0.0.3` |
| WAN 5 | `172.16.20.0/30` | `255.255.255.252` | 2 | 2 | `0.0.0.3` |
| WAN 6 | `10.0.0.16/30` | `255.255.255.252` | 2 | 2 | `0.0.0.3` |

### Network Boundaries and Usable Host Ranges

| Network | Network address | First usable IP | Last usable IP | Broadcast address |
|---|---|---|---|---|
| LAN A | `192.168.100.128` | `192.168.100.129` | `192.168.100.254` | `192.168.100.255` |
| LAN B | `172.16.32.0` | `172.16.32.1` | `172.16.47.254` | `172.16.47.255` |
| LAN C | `192.168.100.64` | `192.168.100.65` | `192.168.100.94` | `192.168.100.95` |
| LAN D | `192.168.15.192` | `192.168.15.193` | `192.168.15.254` | `192.168.15.255` |
| LAN E | `192.168.100.0` | `192.168.100.1` | `192.168.100.14` | `192.168.100.15` |
| WAN 1 | `10.0.0.0` | `10.0.0.1` | `10.0.0.2` | `10.0.0.3` |
| WAN 2 | `10.0.0.4` | `10.0.0.5` | `10.0.0.6` | `10.0.0.7` |
| WAN 3 | `10.0.0.8` | `10.0.0.9` | `10.0.0.10` | `10.0.0.11` |
| WAN 4 | `10.0.0.12` | `10.0.0.13` | `10.0.0.14` | `10.0.0.15` |
| WAN 5 | `172.16.20.0` | `172.16.20.1` | `172.16.20.2` | `172.16.20.3` |
| WAN 6 | `10.0.0.16` | `10.0.0.17` | `10.0.0.18` | `10.0.0.19` |

### Router Interface Addressing

Every participating interface is mapped to its subnet below. Individual addresses are included where recorded or uniquely determined by the point-to-point subnet.

| Router | G0/0 LAN | S0/0/0 WAN | S0/0/1 WAN | S0/1/0 WAN |
|---|---|---|---|---|
| R1 | LAN A | WAN 1 | WAN 2 | — |
| R2 | LAN B | WAN 1 | WAN 3 | WAN 4 |
| R3 | LAN C | WAN 2 | WAN 3 | WAN 5 |
| R4 | LAN D | WAN 4 | WAN 6 | — |
| R5 | LAN E | WAN 5 | WAN 6 | — |

| Router | Interface | IPv4 address/prefix |
|---|---|---|
| R1 | G0/0 | `192.168.100.129/25` |
| R1 | S0/0/0 | `10.0.0.1/30` |
| R1 | S0/0/1 | `10.0.0.6/30` |
| R2 | S0/0/0 | `10.0.0.2/30`* |
| R3 | S0/0/0 | `10.0.0.5/30`* |

\* The R2 and R3 peer addresses are uniquely determined by R1's recorded addresses and the respective /30 subnets. For the other interfaces, the subnet allocation and usable host ranges define the addressing requirements without specifying individual assignments.

### PC Addressing

Each PC uses the second usable address of its LAN. Its default gateway is the local router's G0/0 address.

| PC | Interface | IPv4 address | Subnet mask | Default gateway |
|---|---|---|---|---|
| PC-A | F0 | `192.168.100.130` | `255.255.255.128` | `192.168.100.129` |
| PC-B | F0 | `172.16.32.2` | `255.255.240.0` | R2 G0/0 address |
| PC-C | F0 | `192.168.100.66` | `255.255.255.224` | R3 G0/0 address |
| PC-D | F0 | `192.168.15.194` | `255.255.255.192` | R4 G0/0 address |
| PC-E | F0 | `192.168.100.2` | `255.255.255.240` | R5 G0/0 address |

## ⚙️ Network Configuration

The following commands are reconstructed Cisco IOS configuration instructions, rather than verbatim running-configuration exports.

### 1. Router Interface Configuration

The general configuration pattern is:

```cisco
enable
configure terminal
interface <interface-name>
 ip address <host-address> <subnet-mask>
 no shutdown
exit
end
```

The `ip address` command assigns an IPv4 address and subnet mask, whilst `no shutdown` enables the interface administratively. Each /30 WAN uses a different usable address at each endpoint. Each LAN router uses a usable address distinct from its PC.

#### R1 — Interface Configuration

```cisco
enable
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.100.129 255.255.255.128
 no shutdown
exit
interface Serial0/0/0
 ip address 10.0.0.1 255.255.255.252
 clock rate 64000
 no shutdown
exit
interface Serial0/0/1
 ip address 10.0.0.6 255.255.255.252
 clock rate 64000
 no shutdown
exit
end
```

R2–R5 use the same interface configuration pattern with their respective subnet masks and interface allocations from the addressing tables. The `clock rate 64000` command is applied only to the designated DCE interfaces.

### 2. Switch and PC Configuration

Each Cisco 2960 switch provides Layer 2 connectivity between its PC and local router. No additional switching features are required for these independent LANs.

PC IPv4 addresses, subnet masks and default gateways are configured through **Desktop > IP Configuration** in Packet Tracer, using the PC addressing table.

## OSPF Configuration

OSPF is a link-state interior gateway protocol. It discovers neighbours through Hello packets, exchanges link-state advertisements (LSAs) and maintains a Link-State Database (LSDB). Each router independently runs Dijkstra's Shortest Path First (SPF) algorithm to calculate the lowest-cost paths.

The implementation uses OSPFv2 with process ID 1, a unique router ID per router and area 0 throughout.

| Router | Process ID | Router ID | Area | Participating interfaces |
|---|---:|---|---:|---:|
| R1 | 1 | `1.1.1.1` | 0 | 3 |
| R2 | 1 | `2.2.2.2` | 0 | 4 |
| R3 | 1 | `3.3.3.3` | 0 | 4 |
| R4 | 1 | `4.4.4.4` | 0 | 3 |
| R5 | 1 | `5.5.5.5` | 0 | 3 |

### R1 — Headquarters

```cisco
enable
configure terminal
router ospf 1
 router-id 1.1.1.1
 network 192.168.100.128 0.0.0.127 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.4 0.0.0.3 area 0
end
```

### R2 — Branch B

```cisco
enable
configure terminal
router ospf 1
 router-id 2.2.2.2
 network 172.16.32.0 0.0.15.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
 network 10.0.0.12 0.0.0.3 area 0
end
```

### R3 — Branch C

```cisco
enable
configure terminal
router ospf 1
 router-id 3.3.3.3
 network 192.168.100.64 0.0.0.31 area 0
 network 10.0.0.4 0.0.0.3 area 0
 network 10.0.0.8 0.0.0.3 area 0
 network 172.16.20.0 0.0.0.3 area 0
end
```

### R4 — Branch D

```cisco
enable
configure terminal
router ospf 1
 router-id 4.4.4.4
 network 192.168.15.192 0.0.0.63 area 0
 network 10.0.0.12 0.0.0.3 area 0
 network 10.0.0.16 0.0.0.3 area 0
end
```

### R5 — Branch E

```cisco
enable
configure terminal
router ospf 1
 router-id 5.5.5.5
 network 192.168.100.0 0.0.0.15 area 0
 network 172.16.20.0 0.0.0.3 area 0
 network 10.0.0.16 0.0.0.3 area 0
end
```

### Important OSPF Commands

| Command | Purpose |
|---|---|
| `router ospf 1` | Enables the local OSPF process. Process IDs do not need to match between routers. |
| `router-id` | Assigns a unique 32-bit OSPF router identifier. |
| `network` | Selects local interfaces using an IPv4 address and wildcard mask. |
| `area 0` | Assigns matching interfaces to the backbone area. |

In a wildcard mask, a binary zero means the corresponding bit must match, whilst a binary one means it can vary. OSPF network statements select local interfaces; they are not manually configured routes to remote destinations.

## ✅ Verification and Results

The lab was successfully configured and OSPF routing was confirmed to operate correctly. Successful dynamic routing demonstrates that OSPF neighbour adjacencies were established and routing information was exchanged.

### Recorded Interface and Protocol Verification

The following commands were used on R1:

```cisco
show ip interface brief
show ip protocols
show ip ospf interface brief
```

The recorded interface information confirms that all three participating R1 interfaces were operational and assigned to area 0:

| Interface | IPv4 address/prefix | Status/protocol | Area | OSPF cost | OSPF state |
|---|---|---|---:|---:|---|
| G0/0 | `192.168.100.129/25` | up/up | 0 | 1 | DR |
| S0/0/0 | `10.0.0.1/30` | up/up | 0 | 64 | POINT |
| S0/0/1 | `10.0.0.6/30` | up/up | 0 | 64 | POINT |

`DR` identifies the designated router role on the Ethernet segment. `POINT` identifies a point-to-point OSPF interface.

The recorded `show ip protocols` information confirmed:

| Parameter | Recorded value |
|---|---|
| Routing protocol | OSPF |
| Process ID | 1 |
| Router ID | `1.1.1.1` |
| Number of areas | 1 |
| Administrative distance | 110 |
| Maximum equal-cost paths | 4 |

### OSPF Verification Reference

The following commands provide complementary views of OSPF operation and IP connectivity:

| Command | Purpose |
|---|---|
| `show ip ospf` | Displays OSPF process and area information. |
| `show ip ospf neighbor` | Displays neighbours and adjacency states. |
| `show ip ospf database` | Displays the Link-State Database. |
| `show ip ospf interface` | Displays interface-level OSPF parameters and costs. |
| `show ip route` | Displays the IP routing table. |
| `show ip route ospf` | Displays OSPF routes. |
| `ping <destination-ip>` | Tests IP reachability. |
| `traceroute <destination-ip>` | Displays the routed path towards a destination. |

A fully established adjacency on a point-to-point serial link normally appears in the `FULL` state. The topology defines the following neighbour relationships, independently of any captured CLI output:

| Router | Design neighbours |
|---|---|
| R1 | R2, R3 |
| R2 | R1, R3, R4 |
| R3 | R1, R2, R5 |
| R4 | R2, R5 |
| R5 | R3, R4 |

### Interpreting OSPF Routes and Costs

An intra-area OSPF route is identified by the code `O` in the Cisco IOS routing table. Its general format is:

```text
O <destination-prefix> [110/<cost>] via <next-hop-address>
```

The first value in brackets is the administrative distance; the second is the cumulative OSPF path cost.

Cisco IOS normally calculates interface cost as the reference bandwidth (100 Mbps by default) divided by the configured interface bandwidth, expressed as an integer with a minimum cost of 1. The serial clock rate does not automatically determine the OSPF cost.

The recorded R1 costs illustrate this behaviour: Gigabit Ethernet has a cost of 1, whilst both participating serial interfaces have a cost of 64.

The topology also supports ECMP. R2 has two possible two-link paths towards R5, through R3 or R4. If all serial costs are 64 and the destination LAN interface cost is 1, both paths towards LAN E have a cumulative cost of `64 + 64 + 1 = 129`. This is a calculated topology example rather than a captured routing-table result.

## 🎓 Key Takeaways

- OSPF builds a synchronised area topology using link-state information.
- The neighbour table, LSDB and routing table serve distinct purposes.
- Wildcard masks allow precise selection of participating interfaces.
- Process IDs are locally significant, router IDs must be unique, and neighbouring interfaces must agree on the area ID.
- OSPF selects paths according to cumulative cost rather than hop count.
- Redundant links support alternative paths and equal-cost multipath forwarding.
- Cisco IOS verification commands provide insight into interface participation, adjacencies and routing decisions.

## Conclusion

This lab demonstrates a successful single-area OSPFv2 implementation using five Cisco routers, five LANs and six serial WAN connections. By combining VLSM, point-to-point serial connectivity, wildcard-based configuration and protocol verification, the exercise establishes a practical foundation in scalable and resilient IPv4 dynamic routing.
