# Dynamic Routing with RIPv2

## 📖 Lab Overview

This Cisco Packet Tracer lab demonstrates how Routing Information Protocol Version 2 (RIPv2) enables routers to learn remote IPv4 networks automatically. Four branch offices are interconnected in a ring topology, with a separate LAN at each office and redundant serial WAN connections.

Unlike static routing, RIPv2 exchanges routing information between neighbouring routers and selects paths using hop count. The implementation uses different subnet sizes and disables automatic summarisation to preserve the original network prefixes.

## Lab Objectives

- Configure IPv4 addressing across four LANs and four point-to-point WAN links.
- Identify classful major network addresses for Cisco IOS RIP network statements.
- Implement RIPv2 on four routers without static or default routes.
- Disable automatic summarisation to support classless routing and VLSM.
- Verify dynamically learnt routes, hop-count metrics and equal-cost paths.
- Confirm end-to-end connectivity between branch offices.

## 🌐 Network Topology

```mermaid
flowchart TB
    subgraph TOP[ ]
        direction LR
        PCA[PC-A] --- SW1[SW1] --- R1((R1))
        R1 ---|WAN 1: 10.20.0.8/30| R2((R2))
        R2 --- SW2[SW2] --- PCB[PC-B]
    end
    subgraph BOTTOM[ ]
        direction LR
        PCD[PC-D] --- SW4[SW4] --- R4((R4))
        R4 ---|WAN 3: 172.20.5.4/30| R3((R3))
        R3 --- SW3[SW3] --- PCC[PC-C]
    end
    R1 ---|WAN 4: 10.20.0.36/30| R4
    R2 ---|WAN 2: 10.20.0.20/30| R3
```

Each router connects to a local switch and PC through Ethernet and to two neighbouring routers through serial interfaces. The ring provides alternative paths between branch offices.

### Required Devices

| Device | Model | Quantity |
|---|---|---:|
| Router | Cisco 1941 | 4 |
| Switch | Cisco Catalyst 2960-24TT | 4 |
| Serial module | HWIC-2T | 4 |
| End device | PC-PT | 4 |
| Copper straight-through cable | Ethernet | 8 |
| Serial DCE/DTE cable | Point-to-point WAN | 4 |

## IP Addressing

### Network and Subnet Plan

| Network | Network address | Prefix | Subnet mask | Usable host range | Broadcast | Usable hosts |
|---|---|---|---|---|---|---:|
| LAN A | 192.168.60.64 | /26 | 255.255.255.192 | 192.168.60.65–192.168.60.126 | 192.168.60.127 | 62 |
| LAN B | 172.20.40.128 | /25 | 255.255.255.128 | 172.20.40.129–172.20.40.254 | 172.20.40.255 | 126 |
| LAN C | 192.168.60.192 | /27 | 255.255.255.224 | 192.168.60.193–192.168.60.222 | 192.168.60.223 | 30 |
| LAN D | 192.168.90.160 | /28 | 255.255.255.240 | 192.168.90.161–192.168.90.174 | 192.168.90.175 | 14 |
| WAN 1 | 10.20.0.8 | /30 | 255.255.255.252 | 10.20.0.9–10.20.0.10 | 10.20.0.11 | 2 |
| WAN 2 | 10.20.0.20 | /30 | 255.255.255.252 | 10.20.0.21–10.20.0.22 | 10.20.0.23 | 2 |
| WAN 3 | 172.20.5.4 | /30 | 255.255.255.252 | 172.20.5.5–172.20.5.6 | 172.20.5.7 | 2 |
| WAN 4 | 10.20.0.36 | /30 | 255.255.255.252 | 10.20.0.37–10.20.0.38 | 10.20.0.39 | 2 |

### Router Interfaces

| Router | Interface | Network | IPv4 address | Prefix |
|---|---|---|---|---|
| R1 | G0/0 | LAN A | 192.168.60.65 | /26 |
| R1 | S0/0/0 | WAN 1 | 10.20.0.9 | /30 |
| R1 | S0/0/1 | WAN 4 | 10.20.0.37 | /30 |
| R2 | G0/0 | LAN B | 172.20.40.129 | /25 |
| R2 | S0/0/0 | WAN 1 | 10.20.0.10 | /30 |
| R2 | S0/0/1 | WAN 2 | 10.20.0.21 | /30 |
| R3 | G0/0 | LAN C | 192.168.60.193 | /27 |
| R3 | S0/0/0 | WAN 2 | 10.20.0.22 | /30 |
| R3 | S0/0/1 | WAN 3 | 172.20.5.5 | /30 |
| R4 | G0/0 | LAN D | 192.168.90.161 | /28 |
| R4 | S0/0/0 | WAN 3 | 172.20.5.6 | /30 |
| R4 | S0/0/1 | WAN 4 | 10.20.0.38 | /30 |

### End Devices

| Device | Interface | IPv4 address | Subnet mask | Default gateway |
|---|---|---|---|---|
| PC-A | FastEthernet0 | 192.168.60.66 | 255.255.255.192 | 192.168.60.65 |
| PC-B | FastEthernet0 | 172.20.40.130 | 255.255.255.128 | 172.20.40.129 |
| PC-C | FastEthernet0 | 192.168.60.194 | 255.255.255.224 | 192.168.60.193 |
| PC-D | FastEthernet0 | 192.168.90.162 | 255.255.255.240 | 192.168.90.161 |

## ⚙️ Network Configuration

Each LAN uses a switch to connect its PC to the router's GigabitEthernet0/0 interface. The switches operate as Layer 2 devices and do not require additional configuration for this lab.

The serial connections use the following interface assignments:

| WAN | DCE interface | DTE interface |
|---|---|---|
| WAN 1 | R1 S0/0/0 | R2 S0/0/0 |
| WAN 2 | R2 S0/0/1 | R3 S0/0/0 |
| WAN 3 | R3 S0/0/1 | R4 S0/0/0 |
| WAN 4 | R4 S0/0/1 | R1 S0/0/1 |

The following interface configuration commands are reconstructed from the lab's addressing and cabling plan, rather than presented as verbatim CLI exports.

### R1

```cisco
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.60.65 255.255.255.192
 no shutdown
exit
interface Serial0/0/0
 ip address 10.20.0.9 255.255.255.252
 clock rate 64000
 no shutdown
exit
interface Serial0/0/1
 ip address 10.20.0.37 255.255.255.252
 no shutdown
exit
end
```

### R2

```cisco
configure terminal
interface GigabitEthernet0/0
 ip address 172.20.40.129 255.255.255.128
 no shutdown
exit
interface Serial0/0/0
 ip address 10.20.0.10 255.255.255.252
 no shutdown
exit
interface Serial0/0/1
 ip address 10.20.0.21 255.255.255.252
 clock rate 64000
 no shutdown
exit
end
```

### R3

```cisco
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.60.193 255.255.255.224
 no shutdown
exit
interface Serial0/0/0
 ip address 10.20.0.22 255.255.255.252
 no shutdown
exit
interface Serial0/0/1
 ip address 172.20.5.5 255.255.255.252
 clock rate 64000
 no shutdown
exit
end
```

### R4

```cisco
configure terminal
interface GigabitEthernet0/0
 ip address 192.168.90.161 255.255.255.240
 no shutdown
exit
interface Serial0/0/0
 ip address 172.20.5.6 255.255.255.252
 no shutdown
exit
interface Serial0/0/1
 ip address 10.20.0.38 255.255.255.252
 clock rate 64000
 no shutdown
exit
end
```

The `clock rate 64000` command provides clocking on the DCE side of each serial link. PC addressing is configured through **Desktop → IP Configuration** in Packet Tracer.

## RIPv2 Routing Configuration

RIPv2 is a classless distance-vector Interior Gateway Protocol (IGP). It uses hop count as its metric, with a maximum reachable metric of 15 and a metric of 16 representing an unreachable destination. Its default Cisco administrative distance is 120, and periodic updates are sent every 30 seconds.

### Classful Network Identification

Although RIPv2 advertises classless subnet prefixes, the Cisco IOS `network` command selects interfaces using classful major network addresses. Only one statement is needed for multiple interfaces belonging to the same major network.

| Router | Classful major networks | Network statements |
|---|---|---:|
| R1 | 192.168.60.0, 10.0.0.0 | 2 |
| R2 | 172.20.0.0, 10.0.0.0 | 2 |
| R3 | 192.168.60.0, 10.0.0.0, 172.20.0.0 | 3 |
| R4 | 192.168.90.0, 172.20.0.0, 10.0.0.0 | 3 |

The following blocks present the implemented routing configurations in a clean, reproducible format using full Cisco IOS command names.

### R1

```cisco
configure terminal
router rip
 version 2
 network 192.168.60.0
 network 10.0.0.0
 no auto-summary
end
copy running-config startup-config
```

### R2

```cisco
configure terminal
router rip
 version 2
 network 172.20.0.0
 network 10.0.0.0
 no auto-summary
end
copy running-config startup-config
```

### R3

```cisco
configure terminal
router rip
 version 2
 network 192.168.60.0
 network 10.0.0.0
 network 172.20.0.0
 no auto-summary
end
copy running-config startup-config
```

### R4

```cisco
configure terminal
router rip
 version 2
 network 192.168.90.0
 network 172.20.0.0
 network 10.0.0.0
 no auto-summary
end
copy running-config startup-config
```

### Command Reference

| Command | Purpose |
|---|---|
| `router rip` | Enables the RIP routing process. |
| `version 2` | Selects RIPv2 for routing updates. |
| `network <major-network>` | Enables RIP on interfaces matching the classful major network. |
| `no auto-summary` | Preserves individual subnet prefixes when updates cross classful network boundaries. |
| `copy running-config startup-config` | Saves the current configuration. |

## ✅ Verification and Results

### Interface and Protocol Verification

The following commands were used to inspect the implementation:

```cisco
show ip interface brief
show ip protocols
show ip route rip
```

All 12 configured router interfaces were reported as `up/up`. R1's protocol output confirmed RIP version 2 for sending and receiving updates, three participating interfaces, disabled automatic summarisation, a default administrative distance of 120 and a maximum of four equal-cost paths.

### Dynamically Learnt Routes

After convergence, each router contained five distinct RIP destination prefixes, corresponding to the five networks not directly connected to that router.

| Router | Distinct RIP destination prefixes |
|---|---:|
| R1 | 5 |
| R2 | 5 |
| R3 | 5 |
| R4 | 5 |

The following is an excerpt of the actual converged routing table captured on R1:

```text
R1#show ip route rip

     10.0.0.0/8 is variably subnetted, 5 subnets, 2 masks
R       10.20.0.20/30 [120/1] via 10.20.0.10, 00:00:06, Serial0/0/0
     172.20.0.0/16 is variably subnetted, 2 subnets, 2 masks
R       172.20.5.4/30 [120/1] via 10.20.0.38, 00:00:11, Serial0/0/1
R       172.20.40.128/25 [120/1] via 10.20.0.10, 00:00:06, Serial0/0/0
     192.168.60.0/24 is variably subnetted, 3 subnets, 3 masks
R       192.168.60.192/27 [120/2] via 10.20.0.10, 00:00:06, Serial0/0/0
                          [120/2] via 10.20.0.38, 00:00:11, Serial0/0/1
     192.168.90.0/28 is subnetted, 1 subnets
R       192.168.90.160 [120/1] via 10.20.0.38, 00:00:11, Serial0/0/1
```

The `R` code identifies routes learnt through RIP. In `[120/2]`, `120` is the administrative distance and `2` is the hop-count metric.

### Equal-Cost Multipath Routing (ECMP)

R1 learnt two paths towards LAN C (`192.168.60.192/27`), both with a metric of two hops:

| Path | Next hop | Exit interface | Hop count |
|---|---|---|---:|
| R1 → R2 → R3 | 10.20.0.10 | S0/0/0 | 2 |
| R1 → R4 → R3 | 10.20.0.38 | S0/0/1 | 2 |

Both paths were present in the routing table, demonstrating that RIPv2 can install multiple equally preferred routes towards the same destination.

### End-to-End Connectivity

The following representative PC connectivity tests were confirmed successful in Packet Tracer:

| Source | Destination | Destination IP | Result |
|---|---|---|---|
| PC-A | PC-B | 172.20.40.130 | Successful |
| PC-A | PC-C | 192.168.60.194 | Successful |
| PC-A | PC-D | 192.168.90.162 | Successful |

Commands executed from the PC-A command prompt:

```cmd
ping 172.20.40.130
ping 192.168.60.194
ping 192.168.90.162
tracert 192.168.60.194
```

The final connectivity and traceroute checks were confirmed successful. The final raw ping and traceroute outputs were not retained here; the results above reflect the reported practical checks.

## Conclusion

This lab demonstrates the successful implementation of RIPv2 across a four-router ring topology. Each router automatically learnt five remote network prefixes, preserving the original subnet masks without manually configured static routes. The routing table also demonstrated equal-cost multipath routing, and representative end-to-end connectivity tests confirmed communication across all four branch LANs.

The implementation provides practical experience in dynamic routing, classful network identification, classless route advertisements, routing table interpretation and network verification using Cisco Packet Tracer.
