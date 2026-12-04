# Enhanced Interior Gateway Routing Protocol (EIGRP) — Redundant Enterprise Network

## 📘 Lab overview

This Cisco Packet Tracer lab implements traditional IPv4 Enhanced Interior Gateway Routing Protocol (EIGRP) across a redundant enterprise network consisting of five interconnected sites. Each site has a local area network (LAN) with a router, a switch, a PC and a laptop. Six point-to-point serial wide area network (WAN) links interconnect the routers.

The lab builds on static routing, RIPv2 and single-area OSPF by introducing EIGRP's composite metric, neighbour relationships and loop-free route selection. Its redundant design provides alternative paths between sites without requiring manually configured routes to remote networks.

| Lab parameter | Description |
| --- | --- |
| Simulation environment | Cisco Packet Tracer |
| Routing protocol | Traditional EIGRP for IPv4 |
| EIGRP autonomous system (AS) | 10 |
| Topology | Five routers, five LANs and six serial WAN links |
| End devices | Five PCs and five laptops |
| Addressing | Private IPv4 networks with variable-length subnet masks (VLSM) |
| Routing approach | Dynamic routing without static routes, redistribution or default route propagation |

## Lab objectives

- Build and address a redundant multi-router enterprise network.
- Calculate subnet masks, wildcard masks and usable IPv4 addresses.
- Configure serial interfaces and DCE clocking.
- Implement traditional EIGRP with a common AS number and unique router IDs.
- Advertise directly connected networks using explicit wildcard masks.
- Understand EIGRP neighbour discovery, DUAL, composite metrics and alternative paths.
- Use Cisco IOS verification commands to inspect routing information and test end-to-end connectivity.

## 🌐 Hardware and network topology

### Hardware inventory

| Device | Model or type | Quantity |
| --- | --- | ---: |
| Router | Cisco 1941 | 5 |
| Switch | Cisco 2960 | 5 |
| Desktop computer | PC-PT | 5 |
| Laptop | Laptop-PT | 5 |
| Serial interface module | HWIC-2T | 10 |
| Serial cable | DCE/DTE connection | 6 |
| Copper straight-through cable | Router-to-switch Ethernet | 5 |
| Copper straight-through cable | PC-to-switch Ethernet | 5 |

Each laptop is an additional host on its site's existing LAN. Its exact switch port and connection medium are not specified in the addressing record.

Each Cisco 1941 router is equipped with two HWIC-2T modules, installed in slots 0 and 1. The routers must be powered off in Packet Tracer before installing the modules. This hardware arrangement provides four serial interfaces per router:

```text
Serial0/0/0
Serial0/0/1
Serial0/1/0
Serial0/1/1
```

Only the serial interfaces required by the topology are used.

### Logical topology

```mermaid
flowchart TB
    R1["R1 · Headquarters"]
    R2["R2 · Data centre"]
    R3["R3 · Operations"]
    R4["R4 · Finance"]
    R5["R5 · Warehouse"]
    R1 ---|"W1 · 10.44.8.0/30"| R2
    R1 ---|"W2 · 10.44.8.4/30"| R3
    R2 ---|"W3 · 10.44.8.8/30"| R4
    R3 ---|"W4 · 10.44.8.12/30"| R4
    R2 ---|"W5 · 10.44.8.16/30"| R5
    R3 ---|"W6 · 10.44.8.20/30"| R5
    R1 ---|"LAN A"| SW1["SW1 · 2960"]
    R2 ---|"LAN B"| SW2["SW2 · 2960"]
    R3 ---|"LAN C"| SW3["SW3 · 2960"]
    R4 ---|"LAN D"| SW4["SW4 · 2960"]
    R5 ---|"LAN E"| SW5["SW5 · 2960"]
    SW1 --- PC1[PC1]
    SW1 --- L1[Laptop 1]
    SW2 --- PC2[PC2]
    SW2 --- L2[Laptop 2]
    SW3 --- PC3[PC3]
    SW3 --- L3[Laptop 3]
    SW4 --- PC4[PC4]
    SW4 --- L4[Laptop 4]
    SW5 --- PC5[PC5]
    SW5 --- L5[Laptop 5]
    classDef router fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef sw fill:#dcfce7,stroke:#16a34a,color:#14532d;
    class R1,R2,R3,R4,R5 router;
    class SW1,SW2,SW3,SW4,SW5 sw;
```

The WAN arrangement offers multiple paths between sites. For example, R1 can reach R4 through R2 or R3. If one WAN link fails, the physical topology still provides an alternative path; whether that path is immediately usable as an EIGRP feasible successor depends on its metric and the feasibility condition.

### LAN connections

The following table records the planned wired router-to-switch and PC-to-switch connections. The laptops belong to the same respective LANs.

| LAN | Site | Router interface | Switch uplink | PC connection |
| --- | --- | --- | --- | --- |
| A | Headquarters | R1 G0/0 | SW1 G0/1 | SW1 Fa0/1 ↔ PC1 Fa0 |
| B | Data centre | R2 G0/0 | SW2 G0/1 | SW2 Fa0/1 ↔ PC2 Fa0 |
| C | Operations | R3 G0/0 | SW3 G0/1 | SW3 Fa0/1 ↔ PC3 Fa0 |
| D | Finance | R4 G0/0 | SW4 G0/1 | SW4 Fa0/1 ↔ PC4 Fa0 |
| E | Warehouse | R5 G0/0 | SW5 G0/1 | SW5 Fa0/1 ↔ PC5 Fa0 |

### WAN connections and DCE/DTE assignments

| Link | Network | DCE interface | DTE interface |
| --- | --- | --- | --- |
| WAN 1 | `10.44.8.0/30` | R1 S0/0/0 | R2 S0/0/0 |
| WAN 2 | `10.44.8.4/30` | R1 S0/0/1 | R3 S0/0/0 |
| WAN 3 | `10.44.8.8/30` | R2 S0/0/1 | R4 S0/0/0 |
| WAN 4 | `10.44.8.12/30` | R3 S0/0/1 | R4 S0/0/1 |
| WAN 5 | `10.44.8.16/30` | R2 S0/1/0 | R5 S0/0/0 |
| WAN 6 | `10.44.8.20/30` | R3 S0/1/0 | R5 S0/0/1 |

The lab's serial clock rate is `64000` bits per second on each DCE interface. The DTE endpoint receives clocking from the DCE endpoint. This clock rate is distinct from the configured interface bandwidth used by EIGRP's metric.

## IPv4 addressing and subnetting

The addressing plan uses eleven distinct private IPv4 subnets. LANs have different prefix lengths to practise VLSM, while the serial point-to-point links use `/30` networks with exactly two usable host addresses.

### Network masks and wildcard masks

A subnet mask determines the network and host portions of an IPv4 address. A wildcard mask is its bitwise inverse and is used in this lab's EIGRP `network` statements. A wildcard bit of `0` must match; a bit of `1` may vary.

For example, a `/25` mask of `255.255.255.128` corresponds to the wildcard mask `0.0.0.127`.

| Network | Network/prefix | Subnet mask | Wildcard mask |
| --- | --- | --- | --- |
| LAN A | `192.168.40.128/25` | `255.255.255.128` | `0.0.0.127` |
| LAN B | `172.20.48.0/20` | `255.255.240.0` | `0.0.15.255` |
| LAN C | `192.168.40.64/27` | `255.255.255.224` | `0.0.0.31` |
| LAN D | `192.168.41.192/26` | `255.255.255.192` | `0.0.0.63` |
| LAN E | `10.55.6.16/28` | `255.255.255.240` | `0.0.0.15` |
| WAN 1 | `10.44.8.0/30` | `255.255.255.252` | `0.0.0.3` |
| WAN 2 | `10.44.8.4/30` | `255.255.255.252` | `0.0.0.3` |
| WAN 3 | `10.44.8.8/30` | `255.255.255.252` | `0.0.0.3` |
| WAN 4 | `10.44.8.12/30` | `255.255.255.252` | `0.0.0.3` |
| WAN 5 | `10.44.8.16/30` | `255.255.255.252` | `0.0.0.3` |
| WAN 6 | `10.44.8.20/30` | `255.255.255.252` | `0.0.0.3` |

### Address ranges and host capacity

The usable ranges below exclude network and broadcast addresses. Each LAN requires three host addresses for the router, PC and laptop; each WAN requires two. No additional switch management address is included in this requirement.

| Network | First usable IP | Last usable IP | Broadcast | Usable hosts | Required hosts |
| --- | --- | --- | --- | ---: | ---: |
| LAN A | `192.168.40.129` | `192.168.40.254` | `192.168.40.255` | 126 | 3 |
| LAN B | `172.20.48.1` | `172.20.63.254` | `172.20.63.255` | 4,094 | 3 |
| LAN C | `192.168.40.65` | `192.168.40.94` | `192.168.40.95` | 30 | 3 |
| LAN D | `192.168.41.193` | `192.168.41.254` | `192.168.41.255` | 62 | 3 |
| LAN E | `10.55.6.17` | `10.55.6.30` | `10.55.6.31` | 14 | 3 |
| WAN 1 | `10.44.8.1` | `10.44.8.2` | `10.44.8.3` | 2 | 2 |
| WAN 2 | `10.44.8.5` | `10.44.8.6` | `10.44.8.7` | 2 | 2 |
| WAN 3 | `10.44.8.9` | `10.44.8.10` | `10.44.8.11` | 2 | 2 |
| WAN 4 | `10.44.8.13` | `10.44.8.14` | `10.44.8.15` | 2 | 2 |
| WAN 5 | `10.44.8.17` | `10.44.8.18` | `10.44.8.19` | 2 | 2 |
| WAN 6 | `10.44.8.21` | `10.44.8.22` | `10.44.8.23` | 2 | 2 |

### End-device addressing

The implementation uses the second usable address of each LAN for its PC and the third usable address for its laptop. The following addresses are derived from that confirmed convention.

| LAN | PC | PC IPv4 address | Laptop | Laptop IPv4 address | Subnet mask |
| --- | --- | --- | --- | --- | --- |
| A | PC1 | `192.168.40.130` | Laptop 1 | `192.168.40.131` | `255.255.255.128` |
| B | PC2 | `172.20.48.2` | Laptop 2 | `172.20.48.3` | `255.255.240.0` |
| C | PC3 | `192.168.40.66` | Laptop 3 | `192.168.40.67` | `255.255.255.224` |
| D | PC4 | `192.168.41.194` | Laptop 4 | `192.168.41.195` | `255.255.255.192` |
| E | PC5 | `10.55.6.18` | Laptop 5 | `10.55.6.19` | `255.255.255.240` |

Both end devices on each LAN use the IPv4 address of their local router's LAN interface as their default gateway. The exact router interface addresses and gateway values were assigned independently in Packet Tracer and are not recorded in the supplied CLI output, so they are not presented as confirmed values here.

## Network configuration

### Router interfaces

Before enabling EIGRP, each router's participating interfaces are configured with their assigned IPv4 addresses and subnet masks, then enabled. The LAN interface connects to the local switch, and the serial interfaces connect to neighbouring routers.

The following is the interface configuration pattern, rather than a verbatim device configuration export:

```cisco
configure terminal
interface <interface-name>
 ip address <assigned-ipv4-address> <subnet-mask>
 no shutdown
exit
```

On the serial DCE endpoint, the additional command is:

```cisco
clock rate 64000
```

| Command | Purpose |
| --- | --- |
| `interface` | Selects the physical router interface. |
| `ip address` | Assigns the interface's IPv4 address and subnet mask. |
| `clock rate 64000` | Sets serial clocking on the DCE side of the link. |
| `no shutdown` | Administratively enables the interface. |

### Switches and end devices

The switches provide Layer 2 connectivity within each LAN. The PC and laptop are configured with their respective IPv4 addresses, the LAN subnet mask and the local router as the default gateway. Devices within the same LAN can communicate directly through the switch; communication with remote LANs requires routing through the local gateway.

No additional routing protocol is needed on the switches or end devices.

## ⚙️ Understanding EIGRP

### What makes EIGRP different?

EIGRP is an advanced distance-vector interior gateway protocol. It discovers neighbours and learns destination information from them rather than constructing a complete link-state map like OSPF.

| Feature | RIPv2 | OSPFv2 | EIGRP |
| --- | --- | --- | --- |
| Route-selection algorithm | Bellman–Ford | Dijkstra's SPF | DUAL |
| Default metric | Hop count | Cumulative interface cost | Minimum bandwidth and cumulative delay |
| Default administrative distance | 120 | 110 | 90 (internal routes) |
| Routing information exchange | Periodic and triggered updates | Link-state advertisements | Partial, bounded and triggered updates after initial exchange |
| Equal-cost load balancing | Supported | Supported | Supported |
| Unequal-cost load balancing | Not supported | Not supported | Supported using variance, subject to feasibility |

Administrative distance expresses the local router's preference between routing sources for the same destination prefix. The metric ranks paths within a routing protocol. These are distinct concepts.

### Neighbour relationships

EIGRP uses Hello packets to discover and maintain neighbouring routers. In this lab, IPv4 addressing, AS numbers and K-values must be compatible, and the appropriate interfaces must be operational and participating in EIGRP.

After the initial exchange, updates are partial (relevant changes only), bounded (sent where needed) and triggered (generated in response to changes). Hello packets continue to maintain neighbour relationships.

### Composite metric

Traditional EIGRP uses the lowest configured interface bandwidth along a path and the sum of its configured interface delays by default:

```text
Metric = 256 × [(10,000,000 / minimum bandwidth in kbps)
                + cumulative delay in tens of microseconds]
```

IOS uses integer arithmetic for the classic metric. Lower metrics are preferred. Bandwidth is a bottleneck value, not the sum of all link bandwidths. Delay is cumulative. With the default K-values (`K1 = 1`, `K3 = 1`, all other classic K-values zero), load and reliability do not contribute to the calculation. The configured bandwidth and delay are not real-time throughput or latency measurements.

### DUAL and loop-free paths

The Diffusing Update Algorithm (DUAL) selects loop-free paths and adapts to changes in network reachability.

| Term | Meaning |
| --- | --- |
| Successor | The selected best next hop towards a destination. |
| Feasible successor | An alternative next hop that satisfies the feasibility condition. |
| Reported Distance (RD) | The metric a neighbour reports to a destination. |
| Computed Distance (CD) | The current total metric through a particular neighbour. |
| Feasible Distance (FD) | The lowest recorded distance since the destination last transitioned from Active to Passive. |

The feasibility condition is:

```text
Neighbour's Reported Distance < Local Feasible Distance
```

If a suitable feasible successor exists when the current successor fails, EIGRP can select a loop-free alternative without a distributed route computation. Otherwise, DUAL may use queries and replies to determine a new route. A redundant network does not necessarily have a feasible successor for every destination.

A **Passive (P)** destination is in a stable state. An **Active (A)** destination is undergoing a distributed route computation. These states are not the same as an administratively passive interface.

### EIGRP tables

| Table | Role | Verification command |
| --- | --- | --- |
| Neighbour table | Stores information about directly connected EIGRP neighbours. | `show ip eigrp neighbors` |
| Topology table | Stores EIGRP destination and path information used by DUAL. | `show ip eigrp topology` |
| Routing table | Contains selected routes used to determine packet forwarding. | `show ip route` |

Unlike the OSPF Link-State Database, the EIGRP topology table does not represent a complete shared map of the area's links.

## EIGRP configuration

All five routers use traditional IPv4 EIGRP in AS 10. The AS number must match across neighbouring routers in this routing domain, whereas the router ID identifies each individual router. No OSPF-style area identifier is required.

| Router | Configured design AS | Router ID in the configuration plan |
| --- | ---: | --- |
| R1 | 10 | `1.1.1.1` |
| R2 | 10 | `2.2.2.2` |
| R3 | 10 | `3.3.3.3` |
| R4 | 10 | `4.4.4.4` |
| R5 | 10 | `5.5.5.5` |

The command blocks below reconstruct the intended per-router EIGRP configuration from the verified subnetting plan, the R1 CLI record and the independently completed implementation. They are not verbatim running-configuration exports.

| Command | Purpose |
| --- | --- |
| `router eigrp 10` | Starts or enters the traditional EIGRP process for AS 10. |
| `eigrp router-id` | Assigns an explicit router ID. |
| `network <network> <wildcard>` | Selects local interfaces whose addresses match the specified network and wildcard mask. |
| `no auto-summary` | Disables automatic classful summarisation on IOS versions where applicable. |
| `copy running-config startup-config` | Saves the current configuration to startup configuration. |

The `network` command does not manually add routes to remote destinations. Instead, it enables EIGRP on matching local interfaces and makes the corresponding connected networks available for advertisement.

### R1 — Headquarters

```cisco
enable
configure terminal
router eigrp 10
 eigrp router-id 1.1.1.1
 network 192.168.40.128 0.0.0.127
 network 10.44.8.0 0.0.0.3
 network 10.44.8.4 0.0.0.3
 no auto-summary
end
copy running-config startup-config
```

### R2 — Data centre

```cisco
enable
configure terminal
router eigrp 10
 eigrp router-id 2.2.2.2
 network 172.20.48.0 0.0.15.255
 network 10.44.8.0 0.0.0.3
 network 10.44.8.8 0.0.0.3
 network 10.44.8.16 0.0.0.3
 no auto-summary
end
copy running-config startup-config
```

### R3 — Operations

```cisco
enable
configure terminal
router eigrp 10
 eigrp router-id 3.3.3.3
 network 192.168.40.64 0.0.0.31
 network 10.44.8.4 0.0.0.3
 network 10.44.8.12 0.0.0.3
 network 10.44.8.20 0.0.0.3
 no auto-summary
end
copy running-config startup-config
```

### R4 — Finance

```cisco
enable
configure terminal
router eigrp 10
 eigrp router-id 4.4.4.4
 network 192.168.41.192 0.0.0.63
 network 10.44.8.8 0.0.0.3
 network 10.44.8.12 0.0.0.3
 no auto-summary
end
copy running-config startup-config
```

### R5 — Warehouse

```cisco
enable
configure terminal
router eigrp 10
 eigrp router-id 5.5.5.5
 network 10.55.6.16 0.0.0.15
 network 10.44.8.16 0.0.0.3
 network 10.44.8.20 0.0.0.3
 no auto-summary
end
copy running-config startup-config
```

## 🔍 Verification and results

Interface addressing and the EIGRP implementation were reported complete by the lab operator. The supplied R1 CLI output directly records entry into EIGRP AS 10, assignment of router ID `1.1.1.1`, the two WAN network statements, disabling automatic summarisation and a successful startup-configuration save (`[OK]`).

The following commands describe the verification procedure for the implemented topology. No neighbour-table, topology-table, routing-table or ping output was supplied, so the expected observations below are not presented as measured results.

### 1. Interface and routing process verification

```cisco
show ip interface brief
show ip protocols
show ip eigrp interfaces
```

Participating router interfaces should have the assigned IPv4 addresses and an `up/up` status. `show ip protocols` identifies the configured routing protocol, AS number, metric settings and network statements. An interface can be operational without an assigned IPv4 address, so both fields are important.

### 2. EIGRP neighbour verification

```cisco
show ip eigrp neighbors
```

Expected neighbours derived from the WAN topology:

| Router | Expected neighbouring routers | Expected count |
| --- | --- | ---: |
| R1 | R2, R3 | 2 |
| R2 | R1, R4, R5 | 3 |
| R3 | R1, R4, R5 | 3 |
| R4 | R2, R3 | 2 |
| R5 | R2, R3 | 2 |

Neighbour relationships indicate that the routers can exchange EIGRP information on their shared WAN networks.

### 3. Topology and routing tables

```cisco
show ip eigrp topology
show ip route
show ip route eigrp
```

The topology table identifies destinations, successor counts and feasible distances. A next-hop metric pair is displayed as `(Computed Distance / Reported Distance)`. The current computed distance through a neighbour is not necessarily identical to the recorded feasible distance.

Internal EIGRP routes are identified by `D` in the routing table. The following is an illustrative format, not captured CLI output:

```text
D <destination-prefix> [90/<composite-metric>] via <next-hop-address>
```

- `D` identifies an internal EIGRP route.
- `90` is its default administrative distance.
- The second number is the composite metric.
- The next-hop address identifies the neighbouring router selected to reach that destination.

Remote LAN prefixes should be learnt dynamically, whilst each router's own attached networks remain directly connected routes (`C`). With equal interface metric settings, the symmetric WAN design can provide equal-cost paths. Actual installed paths depend on the router's interface settings and learnt metrics.

### 4. End-to-end connectivity

From PC1, the following tests use the confirmed end-device addressing convention:

```text
ping 192.168.40.131
ping 172.20.48.2
ping 192.168.40.66
ping 192.168.41.194
ping 10.55.6.18
tracert 10.55.6.19
```

| Destination | Purpose |
| --- | --- |
| Laptop 1 | Confirm same-LAN communication. |
| PC2 | Confirm connectivity to the data centre. |
| PC3 | Confirm connectivity to operations. |
| PC4 | Confirm connectivity to finance. |
| PC5 | Confirm connectivity to the warehouse. |
| Laptop 5 | Inspect the path to a remote end device. |

The first ping can require ARP resolution. Subsequent pings and traceroute results help distinguish local LAN connectivity from end-to-end routing. On Cisco IOS routers, use `traceroute` rather than the PC command `tracert`.

### 5. Redundancy and path selection

The design provides alternative WAN paths, such as R1 → R2 → R4 and R1 → R3 → R4. If one path becomes unavailable, EIGRP is designed to recalculate reachability and use a suitable remaining route after convergence. Equal-cost load balancing may occur when the calculated metrics match; unequal-cost load balancing is an EIGRP capability but was not configured in this lab.

## Key takeaways

- Traditional EIGRP neighbours must use the same AS number and compatible K-values.
- Explicit wildcard masks allow precise selection of participating interfaces.
- Disabling automatic summarisation preserves the intended subnet-level advertisements where classful summarisation would otherwise occur.
- EIGRP selects paths using a composite metric rather than hop count alone.
- DUAL uses the feasibility condition to identify loop-free alternative paths.
- Router interface configuration, local LAN connectivity and dynamic routing are separate elements of a functioning network.
- Neighbour, topology and routing tables provide complementary views of the routing process.

## Conclusion

This lab combines private IPv4 addressing, VLSM, serial WAN connections and traditional EIGRP in a five-router redundant enterprise topology. It demonstrates the configuration workflow for dynamic route learning and introduces the mechanisms that enable EIGRP to select routes and adapt to changes. Adding a PC and laptop to each LAN also illustrates that the number of end devices does not require additional routing statements when they share an existing subnet.

The lab follows the traditional EIGRP configuration approach from the Week 15 course material (*OSPF & EIGRP*, pages 15–25), using a new private addressing plan and consistent wildcard masks. The explanations of DUAL and the composite metric provide additional context for interpreting Cisco IOS routing information.
